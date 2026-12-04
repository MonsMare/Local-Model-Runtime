# Local Runtime Manager（LRM）v0.1.0 正式设计规范

- 文档版本：1.1.0（2026-12-04）
- 产品目标版本：v0.1.0
- 状态：设计基线冻结；关键技术验证待执行
- 适用环境：Windows 11 / Intel Core Ultra X7-358H / Arc B390 / 31.52 GiB 物理容量基线
- 决策依据：总体架构、Web Console 设计及 DR-01～DR-13 已通过用户审查。

## 1. 目标及边界

LRM 是轻量本地推理管理层，不是推理引擎。复用 llama.cpp Vulkan，提供单脚本启动、模型按需加载、固定 OpenAI 兼容接口、运行配置修改及受控重载、实时资源曲线、真实加载进度、生命周期按钮与日志。支持多模型注册、单模型驻留、单活动请求。默认目标上下文 128K（131072 tokens），最大目标 256K（262144 tokens），不代表硬件已验证；192K（196608）为中间档。优先 GPU 主干计算、尽量减少量化损失、保留必要工作软件，实际内存安全余量目标 3 GiB。Intel GPU 上限由用户设置为最高 27 GB；它不是独立物理内存，也不是 LRM 设置或保证可用的预算。

不纳入：多模型并发、云模型管理、自动下载模型、自动寻优、引擎源码修改、独立数据库、容器化、复杂前端框架、多模态推理。MTP 默认关闭，能力验证后可手动启用。不得通过静默降精度、缩上下文或关闭其他软件满足资源要求。

## 2. 架构及技术栈

两个核心进程：LRM 管理器（Python + FastAPI，单 worker）与按需启动的 llama-server.exe（Vulkan）。Web 前端采用 HTML/CSS/JS；HTTPX 流式代理；psutil + Windows PDH/Win32 采集；Windows Job Object 进程树管理；JSON 配置与资源档案；有界滚动日志；SSE 单通道；PowerShell 统一入口。Python 版本以依赖在本机可安装的稳定版本为准，独立 venv，锁定依赖和引擎版本。管理器自身工作集目标 <=100 MiB（待验证，不含浏览器或推理进程）。

| 模块 | 责任 | 禁止事项 |
|---|---|---|
| LRM-01 Engine Adapter | 能力探测、命令构造、原生接口和日志解析 | 不写模型计算内核 |
| LRM-02 Lifecycle | 状态机、操作串行化、进程树所有权 | 不按进程名称批量杀进程 |
| LRM-03 Registry | 模型、量化变体、文件路径与能力元数据 | 不自动下载或删除权重 |
| LRM-04 Configuration | Draft/Active/LKG、校验、持久化 | 不将未验证配置标为成功 |
| LRM-05 Monitor | 有来源的资源采样、历史及峰值 | 不重复加总 RAM 与 GPU |
| LRM-06 Governor | 准入、告警、压力门控、资源档案 | 不擅自结束用户软件或任务 |
| LRM-07 Gateway | 单请求、参数默认值、流式代理 | 不重写工具调用及模型输出 |
| LRM-08 Web Console | 交互与可视化 | 不直接操作推理进程 |

## 3. 决策记录

DR-01 轻量 Adapter；DR-02 统一生命周期及进程树回收；DR-03 分域及三态配置；DR-04 多口径资源监控；DR-05 实测资源档案及分级保护；DR-06 薄 Gateway 与单并发；DR-07 REST 管理接口与互斥；DR-08 单 SSE 通道。全部通过。DR-09 三种驻留模式；DR-10 默认按需、空闲600秒自动释放；DR-11 优先验证原生 Sleep/Wake、保留进程级卸载；DR-12 驻留锁定；DR-13 合法请求触发加载。新增五项亦已通过。下文为统一规范；新增实现细节作为建议默认值，可在不破坏冻结契约的前提下校正。

## 4. IC-01 引擎适配

接口：probe() -> EngineCapabilities；validate(spec, config) -> ValidationReport；start(spec, config) -> WorkerHandle；stop(handle) -> ReleaseReport；health(handle) -> HealthReport；metrics(handle) -> EngineMetrics；capabilities() -> EngineCapabilities。Adapter 创建参数列表而非拼接 shell 命令，不接收浏览器传来的任意命令行。Lifecycle 是进程所有者，Adapter 不自行决定重启。

probe 记录引擎绝对路径、build/version、设备及 --help 支持项；实际能力按模型、变体、后端和版本确认，状态 supported / unsupported / unverified。CLI 有选项并不等于特定模型算子支持。读取 /health、/props、/metrics、/slots（若版本支持）；日志解析与版本绑定，缺失字段为 null。GPU 设备按实测标识明确选择；禁止静默 CPU 回退或引擎自动缩减目标上下文，检测到不符则失败或标记不符合 GPU 目标。

## 5. IC-02 生命周期

OFFLINE -> CHECKING -> LOADING -> READY -> DRAINING -> UNLOADING -> OFFLINE；失败进入 FAILED，清理后允许再次加载。READY 的 busy 是独立请求活动状态。模型重载是串行的 drain、卸载、重新准入、加载过程；任何时候不得并存两套模型。初步配置检查在卸载前进行，实际内存准入在旧实例完全退出后进行。失败后保留 LKG，提供手动恢复，不自动无限重试。

WorkerHandle 包含 operation_id、instance_id、PID、创建时间、可执行文件、内部端口、配置修订号、Job handle（仅进程内）。Job Object 设置 KILL_ON_JOB_CLOSE；采用启动挂起并加入 Job 后恢复，或等效无竞态方案；加入失败不得留下未受管进程。管理器单实例锁；检测外部端口占用不得杀死陌生进程。管理进程正常退出时先停止 worker；异常退出由 Job 回收。PID 不能单独作为身份凭据。

READY 需进程存活、健康接口就绪、实际配置与目标一致。生成测试属于技术验收，不应每次健康轮询都执行。停止时先关闭新请求准入，等待活动请求结束；超时提示用户继续等待或显式强制取消，不默认破坏活动任务。建议 drain 超时提示 60s、健康轮询 1s、启动超时初值 600s（可调，长时间加载应显示阶段）。停止后验证 Job 内进程退出、内部端口释放；GPU 指标下降为辅助证据，无法观测时标记 unverified；不强清 OS 文件缓存。FAILED 可带 cleanup_pending，未清理前不得启动下一实例。

## 6. IC-03 配置规范

registry 中每一项含 model_id、display_name、variants[]（variant_id、GGUF 首分片及必要分片/辅助文件、来源、版本或文件指纹）、capability metadata。配置 schema_version=1.0；配置修订号 revision 用于并发修改检测。Draft 是编辑配置；Active 只描述当前实际生效配置；LKG 是最近通过健康及配置一致性验证的配置，不等同于长上下文性能已验收。无运行实例时 Active 为 null。配置文件原子替换，失败保留旧文件；未知字段/类型、非法数值、路径缺失明确报错。配置日志禁止打印令牌。

```json
{
  "schema_version": "1.0",
  "model_id": "qwen4-35b-a3b",
  "variant_id": "UD-IQ3_XXS",
  "runtime": {
    "backend": "vulkan", "gpu_offload": "all", "context_size": 131072,
    "parallel_slots": 1, "kv_cache": {"key_type": "q8_0", "value_type": "q8_0"},
    "engram": {"mode": "ssd_lazy"}, "flash_attention": true,
    "batch_size": 512, "ubatch_size": 256, "prompt_cache_mib": 0,
    "context_checkpoints": 2, "context_shift": false, "mtp": {"enabled": false}
  },
  "generation": {"temperature": 0.6, "reasoning_effort": "high"},
  "resource_policy": {"min_available_ram_gib": 3, "critical_available_ram_gib": 1.5, "sample_interval_ms": 1000},
  "residency_policy": {"mode": "on_demand", "idle_timeout_seconds": 600, "release_on_critical_pressure": true, "pinned": false}
}
```

27 GB GPU 上限作为用户声明的显示/预算元数据，保留原单位，不混为 27 GiB。Runtime 参数重载生效；Generation 默认值仅对新请求即时生效，调用者明确提供的合法参数优先；资源策略在合法范围内即时生效。未知的 reasoning_effort 或模板能力不得静默映射。每次 load/reload 固定目标配置修订号；操作中继续编辑 Draft 不影响该操作。默认按需模式启动管理器但不预加载模型；请求触发时选择已保存的 LKG 或首次预置配置，经资源准入后加载。常驻模式启动时加载；手动模式等待用户操作。LKG 失败时保留管理器 OFFLINE/FAILED，不循环重试。

## 7. IC-04 资源观测

ResourceSample = {timestamp, instance_id, system, gpu, worker, manager, engine, inference, storage}。每个观测值携带单位、source、scope、quality(measured/reported/estimated/unavailable)，缺失用 null。内部容量用 bytes，显示 GiB/MiB，速率以 bytes/s 或 tokens/s；时间 UTC ISO8601。默认每秒采样，内存环形缓冲区最多 1800 个样本；展示 1/5/30 分钟及本次运行峰值。

- system：total/available physical、commit used/limit、pages input/read rate。整机可用内存是核心安全指标。
- gpu：adapter identity、worker PID 相关 shared/dedicated GPU memory、GPU engine utilization；预算仅在有正确进程范围来源时展示。DXGI 管理器自身进程预算不能冒充 worker 预算。PDH 计数器缺失、语言差异、重复实例需处理；不对不同口径直接求和。
- worker/manager：工作集、private bytes、CPU；分别显示，进程树采集按真实身份。
- engine：模型/缓存/计算缓冲区报告值，保留设备及分配口径，非真实独占物理量。
- inference：prefill/decode tokens/s、TTFT、tokens、上下文使用率、活动请求；TTFT 定义为请求被接收至首个实际生成内容/推理 token，排除空 SSE 心跳。
- storage：整机磁盘读取率（如可用）与进程 I/O 分开，不将 mmap 文件读取一概解释为页面文件换页。

记录加载前基线、加载后空闲值、加载和 prefill 峰值、最低可用内存。整机加载前后增量只作近似运行成本；工作软件变化可能干扰，不与 GPU 数字相加。所有无法获得的实时指标显示 N/A，估算值另标记。

## 8. IC-05 资源治理

AdmissionReport = {decision: allow|reject|unverified, available_bytes, estimated_peak_increment_bytes, reserve_bytes, evidence, reasons[]}。无旧 worker 时可用内存 >= 预测启动增量峰值 + 安全余量，预测应考虑长 prompt 峰值；资源档案按模型/变体/文件指纹、引擎 build、GPU 驱动、上下文、KV 类型、batch、MTP 等配置指纹索引，过期或硬件改变后不直接复用。档案无实测时采用明确假设的保守估算；估算不足或不确定则不默认自动加载，允许用户明确发起受监控的验证（不允许突破已知安全硬约束）。不能仅凭 GGUF 文件大小或 GPU 预算判定。

NORMAL：可用 >=3 GiB；WARNING：连续 5 秒低于 3 GiB；CRITICAL：连续 5 秒低于 1.5 GiB，关闭新请求准入。建议恢复条件 >=3 GiB 连续 10 秒；采集不可用时标记 UNKNOWN，禁止新加载，不默认为健康。严重压力通知当前任务可能失败；默认不强杀活动任务、不自动降级。监测持续页面读入、磁盘压力与系统 Commit，作为辅助诊断，不能把正常 Engram 读取直接当作 pagefile 抖动。安全阈值为初始设计值，无法保证 OS 永不卡顿。

## 9. IC-06 推理 API

外部固定 http://127.0.0.1:8080/v1；内部 worker http://127.0.0.1:8081（端口可配置，默认不对外）。GET /v1/models 返回已注册且按当前策略可请求的模型（按需模式下未加载亦可发现；手动/常驻模式未加载返回空列表）；发现及健康查询不得触发加载；POST /v1/chat/completions 原样代理 OpenAI 兼容文本、tools、stream；GET /health 表示管理器健康，模型就绪另由 /manage/status 说明。模型 ID 在同模型不同量化/上下文下稳定。按需模式的合法请求可等待受控冷启动；其余模型不可用情形返回 503（MODEL_OFFLINE / MODEL_LOADING / MODEL_RELOADING / MODEL_FAILED / RESOURCE_INSUFFICIENT / LOAD_TIMEOUT），CRITICAL 返回 503 RESOURCE_PRESSURE，活动请求占用返回 429 MODEL_BUSY，模型不匹配 404 MODEL_NOT_FOUND，超上下文 400 CONTEXT_LIMIT_EXCEEDED。错误使用 OpenAI 风格 error 对象，含 message/type/code。

请求准入与活动请求计数须原子化，避免并发与 drain 竞态。请求默认值只补缺省字段。优先由原生模板与 tokenizer 进行上下文校验，必要时使用 /apply-template 与 /tokenize；不得用字符数替代精确 token 计数；若无法保证与工具/模板一致，则依赖经验证的引擎拒绝机制并转换错误，禁止静默截断。上下文含 prompt（含工具及系统指令）与生成预算，默认生成预留建议 4096 tokens，具体输出上限应明确且可改。SSE 逐块转发，不累计完整生成；客户端断开关闭上游连接，并验证 slot 释放；错误在流开始后不得伪造 HTTP 状态，保留可诊断日志。工具调用、推理字段及结束语义保持原生兼容。

## 10. IC-07 管理 API

| Method | Endpoint | 语义 |
|---|---|---|
| GET | /manage/status | 状态、instance、active revision、操作及资源压力 |
| GET | /manage/models | 注册表及能力 |
| GET / PUT | /manage/config | 查询三态 / 修改 Draft（revision 检查） |
| POST | /manage/config/validate | 配置及资源检查；不启动 |
| POST | /manage/runtime/load | 启动指定修订 |
| POST | /manage/runtime/unload | drain 后停止；显式 force 可选 |
| POST | /manage/runtime/reload | 串行卸载、准入、启动 |
| POST | /manage/runtime/restore | LKG 重新校验与恢复 |
| GET | /manage/operations/{id} | 操作结果、进度与错误 |
| GET | /manage/resources | 当前采样 |
| GET | /manage/resources/history | 有界历史 |
| GET | /manage/events | SSE |
| GET | /manage/logs | 有界分页日志 |
| POST | /manage/shutdown | 停止管理器及 worker |

长操作 HTTP 202 + operation_id，operation 状态 pending/running/succeeded/failed；互斥冲突 409，配置非法 400/422；过期 revision 409。重复点击不得产生第二实例。管理接口和推理接口绑定 loopback，限制 Host（允许本地明确地址）/Origin，禁止宽松 CORS；管理写操作须本地随机令牌或等效 CSRF 防护，不在 URL 或日志中暴露令牌。仅本机使用，不宣称隔离同一 Windows 用户下的不可信程序；原生 worker 也不得对外监听，建议内部随机 API key 并由 Gateway 注入。日志不默认记录 prompts、工具内容及请求凭据。前端日志以文本渲染，避免注入。

## 11. IC-08 事件及 Web Console

事件 envelope：schema_version、sequence（管理器本次启动单调递增）、timestamp、type、operation_id（可空）、instance_id（可空）、data。事件类型 runtime.state/progress/completed/failed、resource.sample/warning、inference.metrics、config.changed、log.append。SSE 统一通道，心跳、断线重连；快照返回对应序号，前端仅应用更新事件，发现序号缺口重取快照。慢客户端使用有界队列，允许资源采样合并，关键状态通过快照恢复；不阻塞推理。

Web 单页包含：顶部模型/API 状态及资源摘要；实时 RAM/GPU/进程曲线与峰值；生命周期启动、卸载、重载按钮与阶段进度；Draft/Active/LKG 参数编辑及生效方式提示；API 地址复制、推理参数、活动请求；滚动日志与错误。显示预检结果、失败原因、恢复按钮、资源释放结果。加载阶段按实际证据识别（检查/读权重/GPU 分配/上下文/健康），无法分辨时显示通用 loading；无真实百分比则只显示不确定进度。UI 不伪造实时值。操作中禁用冲突按钮。

## 12. 运行与目录

runtime.ps1 默认启动 manager 并打开 Web 页面，依据驻留策略决定是否预加载（默认按需，不预加载）；支持 -Action StartManager / Status / Unload / Stop。停止全部服务需验证进程与端口；重复执行幂等。采用项目内独立 venv，不修改全局 Python。建议目录：runtime.ps1、lrm/（上述逻辑模块）、web/、config/（registry/draft/LKG）、state/（资源档案）、logs/、bin/（引擎）、models/（可指向外部路径）、docs/、tests/。权重、运行日志、令牌、venv 不提交版本库。

## 13. 长上下文专项及未决验证

外部证据及缩减后的本机探查范围见 [W0-A 研究记录](research/W0-A-External-Evidence.md)，其后追加 TV-08 按需驻留验证。

Qwen4 模型卡列出 40 层混合布局，其中 10 层稀疏注意力、2 KV heads、head dim 256，以及额外 N-gram embedding、MTP；官方原生上限 1048576，不等于本机可用上限。基础 KV（不含稀疏 indexer、循环状态、对齐、缓冲及 MTP）按 FP16 每 token 20480 bytes 推算，Q8_0 按 34/64 比例：128K 1.328 GiB、192K 1.992 GiB、256K 2.656 GiB。实际分配由引擎日志测定。

| Profile | Long-128 | Long-192 | Long-256 |
|---|---:|---:|---:|
| Context | 131072 | 196608 | 262144 |
| 初始量化候选 | IQ3_XXS | IQ3_XXS | IQ3_XXS |
| KV | Q8_0/Q8_0 | Q8_0/Q8_0 | Q8_0/Q8_0 |
| GPU / Engram | 主干 GPU / SSD lazy | 同左 | 同左 |
| MTP / slots | off / 1 | 同左 | 同左 |

此前 IQ3_XXS 主干约 16.02 GiB、其他开销 3 GiB、系统 8 GiB 的假设下，128K/192K/256K 整机约 28.35/29.01/29.68 GiB，剩余 3.17/2.51/1.84 GiB。仅为旧估算，量化发行版未能重新读取，不作为正式准入；192/256K 在此假设下已经低于 3 GiB 目标。禁止默认把 256K 当作可用。以固定上下文目标为前提，先调 batch、额外 cache、checkpoint、lazy 策略，再比较 KV 精度或更小权重；从满足条件的组合中选择质量最高的，而非机械按位数排名。

| 验证 ID | 验证项目 | 通过证据 / 失败处理 |
|---|---|---|
| TV-01 | 引擎及设备 | 固定 build、driver、GGUF variant；--version/--help/--list-devices、GPU 日志、短生成；不支持则更换兼容 Vulkan build，禁止静默 CPU 代替 |
| TV-02 | Engram | 核对实际 GGUF 文件和 tensor 布局；mmap/lazy 参数；记录 GPU/host 分配、读取和生成；必要的 tensor override 按版本验证，不硬编码猜测 |
| TV-03 | 长上下文资源 | 先 8K 或 16K 短 smoke，再 128K；通过后试 192K/256K。每档实际送入接近容量的 prompt（建议 90%～95%，留输出空间），记录完整 token 数、最低可用 RAM、启动/prefill 峰值、TTFT、速度、稳定性；未通过停止上探 |
| TV-04 | 精度与缓存 | 固定真实代码/多位置检索/工具调用小样本；先比较同权重不同 KV，再比较更高精度权重，含 FP16 KV 可承载的参考；无 BF16 全模型对照则不宣称绝对量化损失 |
| TV-05 | Windows 监控 | 对照任务管理器及引擎日志，校验 PDH PID/LUID 与实例聚合、缺失值；报告统计差异；预算无法获知则 N/A |
| TV-06 | 生命周期 | start/ready、128K 重载、失败恢复、客户端取消、异常退出、卸载；进程和端口回收证据、GPU 指标辅助对照 |
| TV-07 | 生产体验 | VS Code、浏览器及必要软件真实运行；多轮增量请求、工具调用、长 prompt 响应；记录最低内存及主观交互卡顿，非仅服务启动 |

真实验收等级：unverified / smoke_pass / capacity_pass / daily_pass / failed。只有完成实负载且保留工作软件、安全余量目标并无严重持续压力，才可 daily_pass；仅启动成功不是容量通过。测试报告保留引擎/驱动/权重文件指纹、运行参数、日志摘要及结果。用户此前的速度估算不作为 SLA；如首次 128K 失败，保留管理器开发并将模型配置明确标为未验证，不降低正式目标。

## 14. 施工顺序及验收

W0 关键技术探针：TV-01/02/03/05/08 的最小证据；明确可运行组合和阻塞。W1 管理闭环：Adapter、Registry、Config、Lifecycle、Gateway，单脚本启动/卸载、SSE 转发、失败/取消。W2 Web + Monitor + Governor：管理接口、实时曲线、进度、操作按钮、内存准入及压力门控。W3 本机集成：TV-03/04/06/07，确定实际最高可用精度/上下文并更新档案。可使用轻量 mock engine 开发管理层，但 mock 通过不能代替真实 GPU 验收。

施工测试最小集：配置与修订校验、生命周期互斥和 Job 回收、Gateway 流式/取消/错误、资源阈值与缺失采样、SSE 重连、Web 端到端基本操作。避免引入通用框架、无关重构、重复全量测试。每阶段输出实际改动、关键测试结果、阻塞、下一阶段进入条件。

发布门槛分开：管理器功能可交付（上述最小测试通过）；目标 128K 日用验收（真实工作负载通过）；256K 扩展验收（单独标记）。未验证的能力不得在 README/UI 中标为已实现可用。

## 15. 按需驻留契约（DR-09～DR-13）

### 15.1 策略与界面

- manual：手动启动与完整卸载；不自动唤醒、不自动空闲释放。
- on_demand（默认）：管理器与固定 API 常驻，合法推理请求触发加载；请求结束且无活动/待准入请求后计空闲时间，默认600秒，Web 可调整；建议初始范围60～1800秒。
- persistent：启动管理器时按准入加载并保持驻留，不因空闲自动卸载。显式卸载后不得自动循环拉起；下一次显式启动或策略切换可恢复。
- pinned 是当前驻留的临时锁，保护长程任务；禁止空闲及压力触发的自动释放，但不取消资源告警、请求压力门控和显式卸载。建议不跨 manager 重启持久化锁。
- mode 为唯一自动加载/自动空闲释放语义来源，不另设可冲突的 auto_load 开关。模式与超时修改是管理策略热变更，无须重新初始化上下文；如需改变原生引擎启动参数，应延迟至下一次安全重载，明确显示实际生效状态。
- Web 显示模式、空闲释放时间、锁定状态、剩余空闲时间、冷启动与释放原因。手动启动/卸载按钮在所有模式可用。按需模式下手动卸载结束后回到待机；下一次新合法请求仍可唤醒。

### 15.2 原生 Sleep/Wake 与完整卸载

Engine Adapter 探测实际 build 的 --sleep-idle-seconds 及休眠状态可观测性。优先验证原生休眠是否释放权重/KV/计算缓冲、是否能由请求正常唤醒、监控是否误唤醒，以及唤醒前资源准入是否可保证。若不能可靠满足动态超时、驻留锁、请求互斥、压力回收和准入，则使用现有 Lifecycle + Job Object 实现空闲进程级卸载；不得同时启用两个相互竞争的空闲计时器。第一版不修改引擎源码。显式卸载及停止全部服务始终完整终止受管进程树。

状态增加 SLEEPING（仅当原生休眠可可靠观测）；OFFLINE 仍表示无受管 worker。STANDBY/IDLE 为 UI 派生状态，不另设重复生命周期状态。READY 及 SLEEPING 区分模型是否真正可立即推理；健康检查不能将休眠误判为权重已加载。释放后 KV Cache 不保证可复用，需由客户端保留会话历史。不得宣称休眠后零内存占用。

### 15.3 请求、计时与资源治理

合法请求须先验证模型 ID、请求结构及支持的参数，再触发冷启动；资源准入使用已批准的配置及实测档案，不自动应用未确认 Draft。原生唤醒同样需要准入检查；不允许直接绕过 Gateway 唤醒 worker。单活动请求不变：首个请求持有准入/加载所有权，后续竞争请求返回429 MODEL_BUSY，或观察同一加载操作后按单并发准入；不得创建第二个 worker。等待冷启动采用有限超时，显式记录客户端取消、加载失败和资源不足，禁止无界队列或无限重试；默认与启动超时协调，客户端 HTTP 超时可能更短。若唯一等待者取消，建议取消可安全取消的加载，否则完成后按正常空闲策略回收。

使用单调时钟，从最后一个请求结束（含上游确认停止）开始计时；新请求原子取消即将执行的空闲释放，或等待已经开始的卸载完成再按准入加载。监控、日志、模型列表、健康检查不刷新活动时间或唤醒模型。推理中不得自动卸载；CRITICAL 时先门控新请求，仅按需且未锁定且空闲时允许提前释放。原生休眠无法保证这些约束时使用进程级方案。连续 Agent 多轮工具调用期间可通过驻留锁保留上下文；会话租约延后。

### 15.4 监控和接口

沿用现有 REST、配置修订和 SSE，不增加独立服务。状态快照补充 residency_mode、pinned、idle_since、idle_deadline、residency_state、last_load_duration_ms、last_release_reason。策略通过现有配置接口修改；新增 POST /manage/runtime/pin（设置显式布尔值，受同样管理鉴权和互斥约束）。事件增加 runtime.sleep、runtime.wake、runtime.auto_unload、runtime.residency_changed；未启用原生休眠时不伪造 sleep/wake 事件。模型未加载时显示可用的整机/管理器指标，模型指标标记不适用；不把文件缓存残留当作泄漏。

### 15.5 TV-08 最小验证

复用 W0 真实模型 smoke：固定 build，尝试缩短空闲时间以观察休眠、前后可用 RAM/GPU/进程、监控轮询是否误唤醒、下一次请求首 token 延迟和资源准入。记录原生能力通过/失败/不可验证；不满足则选进程级卸载，不展开多套引擎对比。W1/W2 随施工验收三模式切换、超时热修改、锁定、单请求与卸载竞态、压力空闲回收、客户端取消、手动完整卸载；W3 验证长上下文 Agent 连续工作及冷启动代价。默认600秒是可调初始策略而非性能最优证明。

## 16. 外部依据（2026-12-04 查阅）

- Qwen 官方模型卡：https://huggingface.co/Qwen/Qwen4-35B-A3B
- llama.cpp server 文档（master，施工应锁定实际 build）：https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- Microsoft Job Object：https://learn.microsoft.com/en-us/windows/win32/procthread/job-objects
- Microsoft DXGI 预算：https://learn.microsoft.com/windows/win32/api/dxgi1_4/ns-dxgi1_4-dxgi_query_video_memory_info
- 候选 GGUF：https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF（本轮未成功读取，具体文件与权重体积待验证）

本规范未执行本机测试、未实施代码。本规范已同步至项目仓库。建议实现细节（超时、恢复时间、输出预留、操作查询接口、验收等级）为本轮补全，不改变已批准的十三项决策；可随真实验证修订。