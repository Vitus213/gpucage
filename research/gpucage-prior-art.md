# gpucage：现有工作覆盖与可证伪研究问题

## TL;DR

透明换出、地址稳定和内容恢复已有直接先例；可研究的是明确租户与预算契约在 8 GB 卡上的可实现边界，不能预先宣称独创。

## 范围、证据等级与固定版本

研究票：[gpucage：现有工作已覆盖哪些行为，还能提出什么可验证研究问题？](https://linear.app/polygala/issue/ENG-2460/gpucage现有工作已覆盖哪些行为还能提出什么可验证研究问题)。
地图：[gpucage 开题地图：8 GB 消费级 GPU 的透明多租户显存弹性管理](https://linear.app/polygala/issue/ENG-2459/gpucage-开题地图8-gb-消费级-gpu-的透明多租户显存弹性管理)。

这是开题决策证据，不是论文正文、实现方案或已经完成的实验。
检索日为 2026-12-07；下面使用当日抓取的源码修订，不把论文版本与当前实现视为同一版本。

| 对象 | 固定源码修订 | 本次主要读取边界 |
| --- | --- | --- |
| Nixie | `eebf5839a869041e8ee2f342775b4b3041ab2fd0` | 论文、CLI、分配/迁移、握手、进程退出路径 |
| nvshare | `03ef0ece37bedcb09ee1afc71389713045761753` | 论文、README、Driver hook、scheduler、重连文档 |
| GVM | 主仓库 `a7d68031d50b5b59625fbccd2ae65a700bcb9fb5` | README 与仓库内论文 |
| GVM 导入组件 | intercept `ee9adf23970bf536e945399c9c3ca0025634485b`；driver `b1b0c38b05d915da3577ad1911166fc53f18eace` | 分配 wrapper、debugfs、UVM 实体分配/驱逐/退出 |
| HAMi-core | `f0288c05339a5bbd568e534141688978a2b45c4f` | README、allocator、CUDA memory hooks、多进程账本 |
| torch_memory_saver | `f67956841b39ffc1ab3103f23a717d7fcdc36222` | README、preload 入口、pause/resume、CPU backup、错误宏 |

GVM 两个组件按主仓库 README 的真实链接单独导入并固定版本；主仓库没有因此获得一个被本次验证过的兼容版本组合。[G0]、[G1]、[G2]
XSched 只用于纠正支持表的读法，固定为 `84caebc70a01720a97834673627bc87dc4173b58`。[X1]

证据标签：**文档**是公开接口描述；**项目主张**是作者的正确性或性能结论；**源码**是读到的实现路径；**推断**是据此提出的解释；**未知**是没有被这些证据或本次实验确定的行为。
本次没有运行 GPU 程序、构建或测试；“源码存在”不等于“运行验证通过”。

## 先统一比较口径

- **逻辑分配 L**：应用持有、尚未释放的地址范围；框架缓存也可能包含在内。
- **设备驻留 R**：当前实际占用显存的物理 backing；必须区分受管数据与上下文、页表、驱动等开销。
- **主机 backing H**：被保留内容的 CPU 副本或换出数据；pageable、pinned、磁盘不是相同资源。
- **硬上限 Q**：超过时拒绝分配或驱逐自身页面；它不自动给出最低驻留保证。
- **保障 G 与突发 B**：最低可获资源与临时借用量；其对象、返还条件及失败语义仍待用户决定。

例如 A/B 各申请 2 GB、各增长到 3 GB，总和只有 6 GB。
在可用容量足够时，这只能验证突发分配，不能证明超售或换出有效。
压力组必须让实际驻留需求超过测得的可用容量 C，或使用双方基线都支持的容量约束；不能把标称 8 GB 当作 C。

## 有界比较矩阵

下表是五个对象的同一组维度；未发现某接口只记为未知，不据此证明该项目或整个领域没有此能力。

### 租户、计量与配额

| 项目 | 租户/账本边界 | 配额对象与超售 | 2 GB → 3 GB 突发的含义 |
| --- | --- | --- | --- |
| Nixie | **源码**按 PID 协调，进程内按设备统计分配量。[N2]、[N5]、[N8] | **文档/源码**设备策略形成各客户端分配上限；多应用总量可超过 VRAM。[N1]、[N2]、[N4]、[N8] | 在上限内可分配；未据此证明每租户独立 G/Q/B 或最低驻留保证。 |
| nvshare | **源码**每进程维护 `sum_allocated`；scheduler 管客户端，不是容器汇总内存账本。[V2]、[V3] | **文档**每进程可用整卡；**源码**默认实际限于总容量减 1536 MiB，单进程超售可开关。[V0]、[V2] | 不是借用他人 2 GB 保障；是自身逻辑限额内增长，驻留由 UVM 决定。 |
| GVM | **文档/源码**PID × GPU，多个同 PID VA space 关联账本；不能等同任意多进程容器。[G0]、[G4] | **论文**物理驻留上限、超限换出；**源码**`memory.limit/current/swap.current` 与实体 chunk 驱逐路径。[G3]、[G4]、[G5] | 调大驻留上限可容纳更多；借还协议、最低保障仍需另立契约。 |
| HAMi-core | **文档**容器内多进程共用共享区；本地部署按共享 cache 配置组织边界。[H0]、[H2] | **源码**共享锁内预留配额，超限返回 OOM；普通分配仍调用原 `cuMemAlloc_v2`。[H1]、[H2]、[H3] | 2 GB 硬限额不会自动变成 3 GB；配额账本不等于显存换出器。 |
| torch_memory_saver | **文档/源码**单进程 allocator 元数据，按 tag/region 分组。[T0]、[T1]、[T2] | **源码**分配可检查全局剩余量 margin；未形成跨租户 G/Q/B 账本。[T1]、[T2] | 由调用方决定何时 pause/resume，不能直接当作自动跨租户借还。 |

### 实体回收、保内容与主机压力

| 项目 | 实体显存回收 | 主机 backing 与内容 | 主机压力边界 |
| --- | --- | --- | --- |
| Nixie | **源码**D2H 完成事件后 unmap/release；恢复重新 create/map。[N3] | **论文/源码**GPU、pinned、paged、disk 层级迁移，保留原 VA 与内容。[N1]、[N3]、[N7] | **文档/源码**固定 pinned/paged 池，paged 池耗尽可退到存储；不是整机 OOM 安全证明。[N4]、[N7] |
| nvshare | **文档/源码**普通分配转 managed，UVM 驱逐释放设备驻留；并非 `free` 逻辑对象。[V0]、[V1]、[V2] | **文档/论文**使用系统 RAM 保存换出数据。[V0]、[V1] | **未知**每租户 host cap、RAM 耗尽时的准入/牺牲策略；当前分配路径返回底层 CUDA 结果。[V2] |
| GVM | **源码**降低 limit 主动驱逐；实体 chunk 分配受计量与同 PID 驱逐控制。[G4]、[G5]、[G6] | **论文**UVM 主机换出保内容；**源码**分别记录 device/swap 用量。[G3]、[G4] | **论文主张**可选 `hmem.limit`；当前 debugfs 创建表未暴露此项，不能当作已实现 host cap。[G3]、[G4] |
| HAMi-core | **源码**普通对象靠应用 free 归还；另有 unused graph backing 回收，不等于任意活对象换出。[H1]、[H3] | **源码**显式 managed 分配会计量并透传；普通 malloc 路径未被替换为 managed。[H1]、[H3] | 普通 quota enforcement 不产生完整 CPU shadow；不能由此声称支持 RAM 换出或 RAM 压力隔离。 |
| torch_memory_saver | **文档/源码**pause 真正 unmap/release，resume 同 VA 重建 backing。[T0]、[T1] | 默认丢内容；CPU backup 可复制恢复，默认 pinned，可选 mmap；当前源码还可选显式 disk backup。[T0]、[T1]、[T2]、[T3] | 保留 shadow 可占用等量 host RAM；backup 分配/复制失败走退出宏，未见自动降级为有界租户准入。[T0]、[T3]、[T4] |

这里的 GVM 源码证据只确定“检查、计量、驱逐路径存在”。
例如实体分配路径以 `current > limit` 触发驱逐，再在成功后 charge；这不能直接证明任意瞬间都满足 `R ≤ Q` 的零超调不变量。[G5]
论文声称还计入驱动内部页表、context backing；本次读到的 charge 路径不足以独立确认覆盖所有这类开销。[G3]、[G4]、[G5]

### 退出、透明性与消费卡证据

| 项目 | 进程死亡清理 | 透明性/API 边界 | 消费级 GPU 证据 |
| --- | --- | --- | --- |
| Nixie | **源码**pidfd 可读触发退出通知，daemon 回收 PID 的 SHM/host/storage 残留；未做 kill/竞态验证。[N5]、[N6] | **论文/源码**Runtime shim、kernel/graph/sync 协调、异步分配；小于 2 MiB 仍走原 malloc，不能假定全部显存均可换出。[N1]、[N2]、[N9] | **作者实验**RTX 5090 32 GB，单卡实验为主，CUDA 12.9/driver 580.95.05；不是 4060 8 GB 复现。[N1] §7 |
| nvshare | **论文/源码**连接断开回收 scheduler 请求/锁；设备与 host 数据释放仍需底层 context 生命周期，未测。[V1] §3.4、[V3] | **文档/源码**LD_PRELOAD、dlsym/cuGetProcAddress、Driver alloc/launch/graph 等；不能把 hook 子集读成完整 CUDA 兼容。[V0]、[V2] | **文档**Pascal+ 支持声明；**作者实验**P100 16 GB；Nixie 论文另在 5090 上使用 nvshare 基线，版本未与此 SHA 对齐。[V0]、[V1]、[N1] |
| GVM | **源码**VA space teardown 在最后同 PID 空间消失时移除目录与账本；完整异常释放时序未测。[G7] | **文档**无需改应用，但须替换 driver 与 libcuda intercept；sync/async wrapper 并不等价。[G0]、[G1]、[G2]、[G8] | **作者实验**A100 40 GB；driver README 还列 GCP 环境；未获得当前 8 GB 消费卡验证。[G0]、[G2]、[G3] |
| HAMi-core | **源码**atexit 标退出，等进程真正死亡后清账；超限检查可扫死槽，避免仅依赖正常退出。[H1]、[H2] | **文档/源码**应用/驱动免改，CUDA/NVML hooks；当前含 managed、array、VMM、async/pool 路径，不能只按旧 malloc hook 理解。[H0]、[H3] | **文档示例**RTX 3060 的 2 GiB 限额视图；不是超售、换出或故障实验。[H0] |
| torch_memory_saver | **文档**host shadow 可在进程退出释放；所读实现没有外部共享租户账本，不能声称已验证跨进程 death recovery。[T0]、[T1] | 公开用法要 region、pause/resume，graph 要专用包装；env/preload 可覆盖初始分配，但不自动提供外部协调与安全停顿。[T0]、[T2] | **文档**CUDA VMM 支持；本次未获得具体 8 GB 消费卡的作者实验组合，亦未运行验证。[T0] |

## 会改变开题判断的证据

### 已有直接先例，不能再作为独创点

**Nixie 是最接近的用户态先例。**
其论文已经覆盖消费 GPU、应用/驱动免改、显存真正释放、保内容迁移、地址稳定及 host RAM/pinned 容量优化。[N1]、[N2]、[N3]
其默认设备限额是 `g:0.95`；握手把设备策略下发给每个客户端，并非已展示每租户可独立配置的“2 GB 保障 + 可借额度”契约。[N4]、[N8]、[N2]
这只说明应比较的语义不同，不能据此证明研究空白。

**nvshare 已经覆盖透明 UVM 超售。**
当前源码把 Driver `cuMemAlloc` 改为 managed，并维护进程分配总量；默认上限比 README 的“整卡”说法更具体，预留 1536 MiB。[V0]、[V2]
RAM 不足并没有因为使用 managed memory 而消失；没有本次证据支持“永不 OOM”或“不会拖累其他租户”的保证。[V1]、[V2]
若 scheduler 不在，项目明说会继续以无锁模式运行并重连；因此其调度器存活不是强制隔离边界。[V4]、[V0]

**GVM 已经提出“物理驻留配额 + 保内容换出 + 隔离”的组合。**
其论文明确把设备驻留上限与 host swap 上限区分，且把设备级 reset 故障列为全局影响。[G3] §4–5
源码确认 PID 级 debugfs limit、device/swap 计量与实体驱逐；因此不能以“别的工作只有逻辑限额”为差异依据。[G4]、[G5]、[G6]
但论文的 `gmem/hmem` 命名与当前 `memory.*` 接口不一致；`hmem.limit` 是否有其他分支或未发布实现仍未知。[G3]、[G4]、[G0]

**HAMi-core 与 torch_memory_saver 分别提供相邻能力。**
前者提供共享配额计量和 API 限额；后者提供可保内容的 VMM 实体释放/恢复。[H0]、[H1]、[T0]、[T1]
把二者重写、改语言或串起来本身不构成已证实的新研究贡献。

### 需要保留的实现与主张差距

- **GVM API 语义：**同步 wrapper 有总量检查，异步 wrapper 忽略传入 stream 并直接 managed 分配；源码还标注全局分配统计非线程安全。[G8]
- **Nixie 失败边界：**迁回 GPU 的 `cuMemCreate` OOM 分支仍为未完成 fallback；不能外推为所有内存压力下可恢复。[N3]
- **torch_memory_saver 失败边界：**pause/resume 状态不符或 backup/CUDA 检查失败会退出；透明切换需要额外确定安全停顿协议。[T1]、[T3]、[T4]
- **隔离声明：**nvshare 的独立 context 与 GVM 的软件 fault containment 是项目主张；本次未注入非法访问、进程崩溃或 fatal GPU fault。[V0]、[G3] §5

这些是限定版本的审查线索，不是本次已复现的漏洞，也不能通过挑选其缺陷直接证明新系统优越。
普通应用错误与 fatal fault 的期望保证仍属地图上的用户决策；本报告不代替用户排除这些情形。

### XSched 支持表纠正

原始 HTML 中 CUDA 的 Shim、Level-1 单元格均为 `rowspan="4"`，覆盖 Ampere、Volta、Kepler、Other NVIDIA 四行。[X1]
Kepler 行的两格分别表示 Level-2 支持、Level-3 不支持，不能左移解释为 Shim/Level-1 不支持。[X1]
该表不能为“消费卡透明接入空白”提供依据；计算调度及抢占不是本地图的研究对象。

## 最多三个候选研究问题

下面都是**待检验假设**，不是获批保证或已经成立的差异化；Rust 和 agent 场景均不作为新颖性来源。
用户先确定契约，再选择一个主问题；其余可作测量维度，避免同时承诺三个系统。

### 候选一：明确保障与可撤回突发，是否比固定配额或整卡超售更有用？

**问题：**在 8 GB 单卡、受支持 API 与健康主机条件下，定义每租户保障 G、逻辑上限 Q、可撤回突发 B，能否保内容回收 B，同时满足约定的恢复期限及容量误差界？
“保障”到底指分配成功、内容可恢复还是最低驻留，必须先由用户选择，不能混用。

**已有覆盖：**Nixie 已有按需迁移，nvshare 已有整卡逻辑超售，GVM 已有驻留 limit；这里研究的是契约及其代价。[N1]、[V1]、[G3]

| 实验条件 | 必须记录 | 推翻候选价值的观察 |
| --- | --- | --- |
| A/B 各 G=2 GB，Q 可增长至 3 GB；分离总需求小于/大于 C 的两组 | 分租户 L/R/H、全局驻留、借还耗时、结果校验、失败返回 | 基线原配置已满足同一契约，且没有可重复的代价差异 |
| A 占有突发后，B 恢复需求；轮换角色与请求顺序 | 恢复期限、超调量、待回收量、恢复后的全缓冲区校验 | 保内容与有界返还无法兼容，或只靠无限等待/杀进程满足 |

**未知/前置决定：**G 的对象、是否允许硬拒绝/排队、Q 是否独立、恢复期限、允许超调的粒度与时间；若 ΣG > C，不得宣称同时驻留保障。
先做等价契约的 Nixie/GVM 配置核对，不能以 README 没写 G/Q/B 就认定基线办不到。

### 候选二：主机 backing 有界时，能否把失败约束在申请方并维持已接纳租户的数据？

**问题：**在预先限定的主机预算 Hmax 内，能否在换出前完成准入判断，使已接纳数据可恢复，并在预算不足时执行明确、可测的拒绝/等待语义？
这不是“用 RAM 换显存”本身的新问题，而是对过载边界的契约验证。

**已有覆盖：**Nixie 已有 host 分层及池耗尽落盘，torch_memory_saver 已有 pinned/mmap/显式磁盘 backing，GVM 论文也提出 host quota。[N1]、[N7]、[T0]、[T1]、[G3]

| 实验条件 | 必须记录 | 推翻候选价值的观察 |
| --- | --- | --- |
| 固定租户设备需求，递减可用 host 预算；区分池上限和真实 RSS/pinned 占用 | 每租户/全局 H、RSS/pinned、错误归属、恢复校验、存活状态 | Nixie/GVM 等基线已满足同一 host 预算和失败契约 |
| 主机分配失败发生在换出前/复制中/恢复中；单列磁盘关闭或开启 | 已提交 backing、回滚状态、数据完整性、等待上限 | 预算内仍丢失已接纳数据，或可靠性依赖未计量内存/无限磁盘 |

**未知/前置决定：**Hmax 是每租户还是全局；是否允许磁盘、额外复制/预留；等待多久算失败；OOM killer 或设备 reset 是否属于所选保证。
先解释 GVM `hmem.limit` 论文/源码差距，并确定 Nixie 的同等配置；不能只比当前 debugfs 缺字段。

### 候选三：进程组与现代分配 API 下，账本和清理能否始终对应真实占用？

**问题：**如果用户把租户定义为一组进程，在约定的 malloc/async pool/VMM/graph API 集合上，能否对逻辑、驻留、backing 分别计量，并在普通退出或 SIGKILL 后有界回收？
它可形成可复现实证或兼容性边界研究；未证明需要新架构。

**已有覆盖：**HAMi-core 已有共享配额、多 API 路径和死槽清理；Nixie 已有 pidfd 残留释放，GVM 已有 PID 驻留账本。[H1]、[H2]、[H3]、[N5]、[N6]、[G4]

| 实验条件 | 必须记录 | 推翻候选价值的观察 |
| --- | --- | --- |
| 单进程与双子进程做等量分配，混合选定分配器 | 租户 L/R/H、物理占用误差、拒绝位置、重复/漏计 | 既有系统在该边界已正确计量，差异只剩部署或包装 |
| 在分配、换出、恢复阶段退出/kill 一方，另一方继续校验 | 回收时间、残留 host/GPU 字节、其他租户结果、再次准入 | 清理依赖合作退出，或误回收共享 backing/幸存进程数据 |

**未知/前置决定：**租户究竟是 PID、进程树还是容器；共享/导入内存归属；异步 free 完成点；普通 CUDA 错误与 fatal fault 是否纳入实验。
不把 API 恶意绕过列入本题；也不因安全隔离难就悄悄排除普通程序错误。

## 建议后续决策与证据限制

1. 先决定“2 GB 申请”的对象，再选配额、驻留或保障语言；三者不是同义词。
2. 确定租户边界和普通错误/fatal fault 的保证，之后才能选择候选问题及通过标准。
3. 将 Nixie 作为最接近的用户态基线、GVM 作为驻留配额先例；版本或硬件不能运行时，记录原因并保留其已有能力。
4. 明确 host 预算、是否落盘与可等待时限；既有 Nixie/TMS 的磁盘能力不表示 gpucage 已获批准使用磁盘。
5. 选定 API 和代表负载后设计最小对照；相同容量、相同内容保留、相同 host 预算下才比较效果。

本报告只检查列出的五个对象及 GVM 两个组件，附一个 XSched 表格纠正；它不是穷尽检索。
源码没有给出某名称，不等于不存在其他等价机制，更不证明唯一性。
Nixie 的 5090 32 GB、nvshare 的 P100 16 GB、GVM 的 A100 40 GB 结果都不能移植成 RTX 4060 8 GB 实验结论。
地图提供的本机硬件信息是后续实验环境线索；此前未保留可靠产物的手工测试不计入本报告验证。
计算限速、noisy-neighbor 调度、恶意绕过、checkpoint/restore、MPS/原生 quota 共存均不扩入本票。
Nixie/nvshare 的计算串行化仅用于理解它们的内存机制，不据此为 gpucage 加入调度目标。

## 主张对应的一手证据

以下每组核心判断使用相邻的文档、源码或作者论文互证；所有 GitHub 链接均固定到上述修订。
论文中的实验是作者报告，本次只完成读取与源码核对。

- **Nixie 内存机制：**[N1：OSDI 2026 论文，§3–5、§7][N1]；[N2：malloc 限额、VA 预留、小分配透传][N2]；[N3：复制完成后释放、恢复及 OOM 边界][N3]。
- **Nixie 配额/host：**[N4：CLI 池与 device-limit 语法][N4]；[N8：每客户端握手下发限额][N8]；[N7：host 池耗尽转 storage][N7]。
- **Nixie 生命周期：**[N5：pidfd 等待退出][N5]；[N6：释放三类 backing 残留][N6]；[N9：2 MiB 常量][N9]。
- **nvshare：**[V0：公开行为与支持声明][V0]；[V1：ICSE 2024 论文，§3–4][V1]；[V2：限额、managed 转换与 hook 边界][V2]；[V3：断连请求清理][V3]；[V4：scheduler 不在时继续运行][V4]。
- **GVM 文档与组件：**[G0：接口与真实依赖链接][G0]；[G1：intercept 测试版本][G1]；[G2：driver 版本与部署环境][G2]；[G3：仓库内论文，§4–6][G3]。
- **GVM 实现：**[G4：debugfs 字段、计量与 limit 写入][G4]；[G5：实体分配与超限驱逐入口][G5]；[G6：limit 调低主动驱逐][G6]；[G7：最后 VA space 清账][G7]；[G8：同步/异步 wrapper 差异][G8]。
- **HAMi-core：**[H0：容器契约与 3060 示例][H0]；[H1：共享配额预留、死槽重查与普通分配][H1]；[H2：多进程账本与退出清理][H2]；[H3：managed/VMM/async/pool 等 hooks][H3]。
- **torch_memory_saver：**[T0：公开 pause/backup/graph 契约][T0]；[T1：VMM 释放、恢复与显式 disk 分支][T1]；[T2：preload/env 分配范围][T2]；[T3：CPU backing 分配与复制][T3]；[T4：失败退出宏][T4]。
- **XSched：**[X1：原始支持表 `rowspan`][X1]。

nvshare 论文下载文件 SHA-256：`c753ff74983bcdff7791fb80438e22b529c193b4fcb4b01ebae0517267e930e5`。
GVM 论文文件 SHA-256：`a8dd2cd84437ec4b53f36ba1850371575ea609ab645f13616add7a5b07a37fc4`；其 GitHub 链接同时固定仓库版本。

[N1]: https://www.usenix.org/system/files/osdi26-xu-yechen.pdf
[N2]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/sidecar/src/intercept.rs
[N3]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/sidecar/src/memory/streaming.rs#L125-L318
[N4]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/docs/cli.md#L34-L70
[N5]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/daemon/src/runtime/proc_ctl.rs#L55-L78
[N6]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/daemon/src/runtime/daemon.rs#L135-L155
[N7]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/daemon/src/runtime/migration/execution.rs#L1232-L1270
[N8]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/daemon/src/runtime/daemon_server.rs#L273-L300
[N9]: https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/common/src/constant.rs#L5
[V0]: https://github.com/grgalex/nvshare/blob/03ef0ece37bedcb09ee1afc71389713045761753/README.md#L53-L129
[V1]: https://grgalex.gr/assets/pdf/nvshare_icse24.pdf
[V2]: https://github.com/grgalex/nvshare/blob/03ef0ece37bedcb09ee1afc71389713045761753/src/hook.c
[V3]: https://github.com/grgalex/nvshare/blob/03ef0ece37bedcb09ee1afc71389713045761753/src/scheduler.c
[V4]: https://github.com/grgalex/nvshare/blob/03ef0ece37bedcb09ee1afc71389713045761753/docs/advanced-usage.md#L3-L12
[G0]: https://github.com/ovg-project/GVM/blob/a7d68031d50b5b59625fbccd2ae65a700bcb9fb5/README.md
[G1]: https://github.com/ovg-project/gvm-cuda-driver/blob/ee9adf23970bf536e945399c9c3ca0025634485b/README.md
[G2]: https://github.com/ovg-project/gvm-nvidia-driver-modules/blob/b1b0c38b05d915da3577ad1911166fc53f18eace/README.md
[G3]: https://github.com/ovg-project/GVM/blob/a7d68031d50b5b59625fbccd2ae65a700bcb9fb5/assets/GVM_paper.pdf
[G4]: https://github.com/ovg-project/gvm-nvidia-driver-modules/blob/b1b0c38b05d915da3577ad1911166fc53f18eace/kernel-open/nvidia-uvm/gvm_debugfs.c
[G5]: https://github.com/ovg-project/gvm-nvidia-driver-modules/blob/b1b0c38b05d915da3577ad1911166fc53f18eace/kernel-open/nvidia-uvm/uvm_va_block.c#L2192-L2253
[G6]: https://github.com/ovg-project/gvm-nvidia-driver-modules/blob/b1b0c38b05d915da3577ad1911166fc53f18eace/kernel-open/nvidia-uvm/uvm_va_block.c#L146-L205
[G7]: https://github.com/ovg-project/gvm-nvidia-driver-modules/blob/b1b0c38b05d915da3577ad1911166fc53f18eace/kernel-open/nvidia-uvm/uvm_va_space.c#L675-L686
[G8]: https://github.com/ovg-project/gvm-cuda-driver/blob/ee9adf23970bf536e945399c9c3ca0025634485b/gvm.c#L29-L118
[H0]: https://github.com/Project-HAMi/HAMi-core/blob/f0288c05339a5bbd568e534141688978a2b45c4f/README.md
[H1]: https://github.com/Project-HAMi/HAMi-core/blob/f0288c05339a5bbd568e534141688978a2b45c4f/src/allocator/allocator.c
[H2]: https://github.com/Project-HAMi/HAMi-core/blob/f0288c05339a5bbd568e534141688978a2b45c4f/src/multiprocess/multiprocess_memory_limit.c
[H3]: https://github.com/Project-HAMi/HAMi-core/blob/f0288c05339a5bbd568e534141688978a2b45c4f/src/cuda/memory.c
[T0]: https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/README.md#L7-L138
[T1]: https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/csrc/core.cpp
[T2]: https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/csrc/entrypoint.cpp#L11-L88
[T3]: https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/csrc/cpu_backup.h#L52-L121
[T4]: https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/csrc/utils.h#L19-L54
[X1]: https://github.com/XpuOS/xsched/blob/84caebc70a01720a97834673627bc87dc4173b58/README.md#L61-L108
