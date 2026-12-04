# W0-A — External Evidence Review
日期：2026-12-04；状态：网络证据初审完成，本机验收未执行。对应 [设计基线](../LRM-v0.1.0-Design-Spec.md)。不改变 DR-01～08。

## 1. 证据等级
A：官方实现、模型卡、发行说明或 OS 接口；B：相同模型的第三方实测/报告；C：相近硬件或架构旁证；U：目标机器未验证。A/B/C 均不能自动赋予本机 capacity_pass/daily_pass。下述社区结果未独立复现。

## 2. 证据矩阵
| ID | 外部证据 | 结论与剩余风险 |
|---|---|---|
| TV-01 | A: Qwen4 PR #33626 合并于 12-03，b12969/74e7f44 提供 Windows x64 Vulkan 包；C: 同 X7-358H+B390 上 Qwen3.6 Vulkan 全卸载 30.9 decode / 758 pp512，SYCL 28.3/439（Linux） | 保持 Vulkan 首选；不做全面后端对比。确认目标 Windows 驱动及 QSA、量化算子和实际设备放置。 |
| TV-02 | A: ggml-org GGUF 明确 N-gram 表按需读盘；server 支持 mmap、lazy-mode；B: 同模型 RTX 5060 8GB+14GiB RAM 的公开测试 | 复用原生 lazy；不同发行版的 PLE/MTP 文件布局不同。观察真实 GPU/host 分配、热页及 IO；不开发 SSD 调度器。 |
| TV-03 | A: 40 层中 10 层 QSA、2 KV heads、head dim 256；C: Arc B60 上 Qwen3.6 FP16 KV 128K/256K 分别 2560/5120 MiB；B: 同模型 CUDA 128K 配置运行报告 | 128K 有外部运行旁证，但未证实满载；256K/Windows B390 未验证。QSA indexer/GDN/工作缓冲必须单独统计。 |
| TV-04 | A: ggml-org 提供 Q4/Q6/Q8 KL 数据；B: 第三方解析 GGUF 张量大小；Unsloth 模型卡仍提示 benchmark results 正在整理 | IQ3_XXS 起步，Q3_K_XL/官方 Q4_K_M 为质量候选；不沿用未经本轮复核的准确率，不以位宽直接排序。 |
| TV-05 | A: Windows VidMm/WDDM 统计覆盖 Vulkan；GPU Process Memory 有已知错误场景；DXGI budget 按进程 | psutil + PDH，采集 PID/LUID、系统可用 RAM，与任务管理器核对；缺失显示 N/A；禁止相加 GPU 与 RAM。 |
| TV-06 | A: Job Objects 原生进程树管理、KILL_ON_JOB_CLOSE | 不需再选型；生命周期及异常回收随 W1 验收。 |
| TV-07 | U: 无完全相同 Windows + 软件负载的可复现实测 | 留 W3 实际工作任务验收。 |

## 3. 量化与缓存规划
社区项目 qwen4-local-fit 声称读取 GGUF headers；其数据与 Unsloth 模型卡文件总大小相符，未独立解析。十进制 GB / 2^30 转 GiB（按 1 GB = 10^9 bytes）。UD-IQ3_XXS 主干 17.20 GB ≈16.02 GiB；UD-Q3_K_XL 19.35 GB ≈18.02 GiB；官方 Q4_K_M 21.92 GB ≈20.41 GiB；UD-Q2_K_XL 16.15 GB ≈15.04 GiB；UD-IQ2_XXS 11.87 GB ≈11.06 GiB。上述仅张量容量，不是实测 GPU/RAM 占用。IQ3_XXS 的 PLE 11.52 GB，官方 Q4_K_M 的 PLE 14.08 GB，允许 SSD lazy。

基础 Q8_0 K/V：128K=1.328 GiB，256K=2.656 GiB；另有 indexer 与 recurrent state。社区 RTX 4070 报告 32K Q8 KV 340 MiB、indexer 85 MiB、GDN 63 MiB（仅搜索摘要可见，全文未复核）；若同布局线性外推，128K indexer 约0.33 GiB、256K约0.66 GiB，GDN约0.06 GiB 固定。这个外推只是风险提示，不是引擎实际分配预测，不能认为基础 KV 等于总缓存。QSA prefill 峰值/稀疏算子效率是关键风险；过往 qwen4exp 在不同后端和多模态下有额外开销报告（不证明当前版本仍有该问题）。

按 31.52 GiB、工作软件 8 GiB、安全余量 3 GiB，模型全运行时预算约20.52 GiB。IQ3_XXS 扣除基础 KV 后，128K 留约3.17 GiB、256K 留约1.84 GiB 给所有其他开销（包括 indexer、GDN、compute、host、PLE 热页、管理器）。因此 256K 更紧张；不可用旧估算做自动准入。工作软件实际可能超过8 GiB；27 GB GPU 上限不等于新增 RAM。不同计算器的离散显卡 VRAM+RAM 逻辑不可直接套用 UMA。

同模型 CUDA 社区报告：RTX 5060 8GB + 14GiB usable RAM、b12973、UD-IQ2_XXS、32K 配置混合专家卸载 decode 43.84 t/s；128K 配置 36.02 t/s，未证明完整128K prompt 已处理。只能作为容量路线的支持，不预测 Arc B390 速度，不默认采用 CPU 专家卸载。另有 Intel B60 社区短帖，但配置不完整，不作正式选型依据。

## 4. W0-B 缩减后的本机验证（拟执行）
- P1：固定官方 Windows x64 Vulkan 构建（候选 b12969 或含修复的后续版本），记录 build/driver/device/模型来源与分片。检查实际 --help 与 --list-devices；不为每个后端重复测试。
- P2：IQ3_XXS、文本、MTP off、单 slot、mmap + lazy auto/on（按实际版本），短上下文 8K/16K，确认 GPU 权重及计算、正常生成与卸载。日志核对 PLE 是否实际 lazy，不默认强制 tensor override。
- P3：同量化 Q8 K/V 128K，先启动并短生成，再用 tokenizer 核验接近容量的真实 prompt（留输出空间）；记录 startup/prefill 峰值、最低可用 RAM、TTFT、decode、真实长距检索结果。只有128K通过且资源余量允许才试256K；192K 作为必要时的中间档，不强制全面矩阵。内存不足先限制 batch/ubatch、额外 prompt cache/checkpoints；如仍失败，人工选择更低位权重或缓存精度，不静默降级。
- P4：同时采集 psutil/Windows GPU Process Memory（Shared/Dedicated Usage）、PID/LUID、引擎日志；任务管理器对照；卸载检查端口和进程退出。TV-06/07 的完整集成测试留 W1/W3。
- 若无法在正常工作负载下满足准入条件，不强制加载，不清理用户软件，不关闭页面文件。记录阻塞；允许 W1 使用 mock engine，但不可标记真实模型可用。

只输出必要的环境清单、命令/参数、日志摘要、资源测量、结果及阻塞；不要求构建完整 benchmark 框架。128K/256K 仍是正式目标，当前均为 unverified。后续以实测确认精度最高的可行组合。W0-A 结束不等于 W0-B 通过。

## 5. 来源（2026-12-04）
- Qwen 官方模型卡：https://huggingface.co/Qwen/Qwen4-35B-A3B
- HF 发布说明：https://huggingface.co/blog/qwen4
- 上游模型 PR：https://github.com/ggml-org/llama.cpp/pull/33626
- Windows 发布包（预发布）：https://github.com/ggml-org/llama.cpp/releases/tag/b12969
- 官方 GGUF：https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF
- Unsloth 模型卡（搜索可读取，直接页面/完整量化指南访问不稳定）：https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF
- llama.cpp server 参数（master，非固定版本）：https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- B390 对比（11-05）：https://grigio.org/llama-cpp-0-9-x-vulkan-vs-sycl-benchmark-on-intel-b390-with-qwen3-35b-a3b-mtp-ud-q4_k_m/
- B60 缓存实测（12-02）：https://github.com/ggml-org/llama.cpp/discussions/33531
- 同模型社区量化/测试：https://github.com/OdeenChang/qwen4-local-fit
- 社区帖子：https://www.reddit.com/r/LocalLLM/comments/1ycg8km/i_parsed_all_21_qwen435ba3b_gguf_headers_and/
- 32K indexer 报告（仅摘要）：https://www.reddit.com/r/Qwen_AI/comments/1ycg058/im_running_qwen435ba3b_56b_total_params_w_20gb_q8/
- 既往 QSA 长上下文相关风险（异构平台）：https://github.com/ggml-org/llama.cpp/issues/30032
- Microsoft GPU 统计：https://devblogs.microsoft.com/directx/gpus-in-the-task-manager/
- 已知计数器问题：https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/gpu-process-memory-counters-report-wrong-value
- DXGI：https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_4/nf-dxgi1_4-idxgiadapter3-queryvideomemoryinfo
- Job Objects：https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects

未修改冻结设计文件；其中旧预算假设及未同步仓库的表述属于当时的历史记录，本文件补充新的证据与当前状态。未下载或执行第三方代码，未进行本机实验。


## 6. 已批准驻留策略补充（设计规范 v1.1.0，DR-09～DR-13）

新增 TV-08，复用 W0-B 的真实模型短上下文 smoke，不扩大为单独实验工程。

- 检查固定 llama.cpp build 的 --sleep-idle-seconds 参数与实际休眠、唤醒行为；引用上游 server 文档，具体兼容性仍待本机验证。
- 临时缩短空闲超时，记录 READY → 空闲 → 休眠或卸载 → 下一请求恢复时的进程、整机可用物理内存、PID 级 GPU 分配和首 token 延迟。
- 验证 health/models/metrics 等只读轮询不会自动唤醒，避免将休眠进程健康误判为模型就绪。
- 若原生能力无法满足释放效果、唤醒前资源准入、动态超时、驻留锁定及互斥控制，则 W1 采用已批准的 Lifecycle + Job Object 进程级空闲卸载；不得同时启用两个竞争计时器。
- 不强制对比所有休眠实现，不增加独立 benchmark；完整策略切换、压力回收与请求竞态随 W1/W2 验收。
- 默认按需模式下仅启动管理器，合法请求触发加载；空闲释放初始 600 秒。手动、常驻模式均可切换。此处是设计约束，不代表原生休眠已经通过本机验证。

以 [正式规范](../LRM-v0.1.0-Design-Spec.md) 为最新设计依据；上文 W0-A 的历史证据结论保持不变。
