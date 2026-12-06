# gpucage：现有消费卡与驱动能提供哪些透明换出和隔离能力？

关联问题：[gpucage：现有消费卡与驱动能提供哪些透明换出和隔离能力？](https://linear.app/polygala/issue/ENG-2461/gpucage现有消费卡与驱动能提供哪些透明换出和隔离能力)。

开题地图：[gpucage 开题地图：8 GB 消费级 GPU 的透明多租户显存弹性管理](https://linear.app/polygala/issue/ENG-2459/gpucage-开题地图8-gb-消费级-gpu-的透明多租户显存弹性管理)。

## 结论

现有 CUDA 提供两条有条件成立的路线：managed/UVM 自动迁移，以及 VMM 分离地址与物理页后的显式备份、释放、重建。[D1][D2][D3]

UVM 能保持地址与数据语义，但公开 advice、prefetch 接口不构成租户驻留下限或硬上限。[D1][D3]

VMM 能准确管理自身创建的设备物理分配，但换出后必须阻止访问，回迁完成才可恢复执行；稳定地址本身不保存数据。[D2][N1][T1]

**两条路线都没有依据支持“任意 CUDA 应用无需源码改动即可透明接入”，也不能从独立地址空间推出消费卡上的完整故障隔离。**[D4][D5][D6][N2][T2]

这是一份选型证据，未选择 gpucage 的实现路线，也未替用户定义“申请 2 GB”和“最高 3 GB”的保证。

## 证据范围与版本

本文使用四种标签：**文档能力**表示接口契约；**源码观察**表示固定提交中的实现；**项目宣称**表示作者说明；**[INFERENCE]** 表示由证据推导的设计要求。

硬件输入沿用任务上下文：本机 RTX 4060、8 GB、驱动 595.112.07；RTX 3070 的当前驱动未知。本次没有重新查询硬件。

核心接口文档固定为 **CUDA Toolkit 13.1.0 归档**；其发行说明列出的 Linux 配套驱动为 590.44.01，低于任务提供的 595.112.07。[D0]

因此，595 的版本号没有显示出 13.1 基线驱动不足，但这不是已安装 toolkit、用户态库、内核模块、具体属性均满足条件的实测。[D0]

RTX 4060 的 CC 为 8.9，RTX 3070 为 8.6；硬件代际不是属性查询的替代品。[H1][D7]

| 来源 | 固定版本 | 本文用途 |
| --- | --- | --- |
| CUDA Driver API / Programming Guide | archive/13.1.0 | 分配、迁移、VMM、池、IPC、错误契约 |
| CUDA C++ Programming Guide | archive/13.1.0 中的 legacy 文档 | Graph 内存生命周期、capture 同步限制；该文档注明 13.0 后停止更新 |
| NVIDIA NVML 头文件 | 13.0.39；提交 `6950f761d65243387893bc1e809f3a82c47eac90` | 监控字段定义、设备支持限制 |
| NVIDIA Xid Errors | r555 archive | 错误分类与恢复边界；不将数据中心专有能力移植到 GeForce |
| Nixie | `eebf5839a869041e8ee2f342775b4b3041ab2fd0` | VMM 复制、映射、同步和拦截的实际实现 |
| torch_memory_saver | `f67956841b39ffc1ab3103f23a717d7fcdc36222` | 保地址与保内容的区别、Graph/备份限制 |
| NVIDIA cuda-checkpoint | `ffac063f7b71b9a8c7208432ef9a5ef76eef0004` | 仅记录 UVM 不兼容背景，不提出 checkpoint 路线 |

H1 是 NVIDIA 当前硬件列表，读取于 2026-12-07，没有固定历史快照；涉及行为的判断仍以固定 CUDA 文档为准。

## 先分清五个量

以下是开题评估需要的记账定义，不是 CUDA 已提供的租户合同。

| 量 | 含义 | 不可混同的对象 |
| --- | --- | --- |
| 逻辑存活字节 `L_i` | 租户仍持有、未来允许访问的分配大小之和 | 换到主存后仍属于存活数据；框架缓存还需单独统计 |
| 虚拟保留字节 `V_i` | 保留的虚拟地址范围 | `cuMemAddressReserve` 不分配物理页；可大于 `L_i` [D2] |
| 设备物理字节 `R_i` | 属于该租户的、尚未真正释放的设备 backing | 含未映射但仍有引用的 VMM handle、设备池缓存；不是单纯映射长度 [D2][D4] |
| 请求保证 `G_i` | 用户“申请 2 GB”所要求的合同 | 可能是逻辑容量、保留物理容量、最低驻留量，或有时限的回迁权；仍待用户决定 |
| 突发上限 `B_i` | 用户允许的最高用量，例如 3 GB | 必须说明限制 `L_i` 还是 `R_i`、是否含缓存/上下文、超限返回错误还是等待 |

还应记录主存备份 `H_i`、临时迁移缓冲区和不可换出的设备开销 `O`。[INFERENCE]

例如 A、B 各有 3 GiB 活数据，但仅各 2 GiB 在 GPU，另各 1 GiB 在主存，则 `L_A=L_B=3 GiB`、`R_A≈R_B≈2 GiB`，不意味着已经实现“各保证 2 GiB”。

只有保证合同、计费粒度与开销边界确定后，才有可检验的 `ΣR_i + O ≤ 可用设备容量`；8 GB 标称容量不能直接代入可用预算。[D8][D9]

如果 `G_i` 定义为实际保留的物理容量，准入还需满足保证总量和系统余量；如果定义为回迁权，则必须另定等待时间与容量竞争规则。[INFERENCE]

## 路线能力与限制

| 路线 | 存活进程换出与重入 | 驻留控制与观测 | 接入/兼容边界 | 证据性质 |
| --- | --- | --- | --- | --- |
| 原生 `cudaMalloc` / `cuMemAlloc` | 无 UVM 自动主存换出；复制后 free 会结束该分配 | 创建的是设备分配；UVM prefetch 不会驱逐此类内存 | 已经返回的普通 malloc 指针不能据此变成可随意 unmap 的 VMM reservation | 文档能力 [D1][D2][D3] |
| `cudaMallocManaged` / `cuMemAllocManaged` | 支持条件满足时，缺页驱动主存↔GPU 迁移，地址保持有效 | 驱动可随时驱逐；prefetch 是流内有序迁移，advice 是策略提示；没有本文所需每租户硬驻留限额接口 | 必须本来使用 managed，或替换分配入口；legacy CUDA IPC 不支持 managed | 文档能力 [D1][D3][D5] |
| HMM 系统分配内存 | 满足 Linux HMM 条件后，普通 `malloc/new/mmap` 可由 GPU 访问并迁移 | 仍由驱动管理，不能从 HMM 推出租户驻留保证 | 指 host system allocation，不是把 `cudaMalloc` 自动变成可换出；需 open kernel modules 等条件 | 文档能力 [D1] |
| VMM 设备页 + 主存备份 | 先复制，释放设备 backing；重建页、映射同一 VA，再复制回来 | 自己可记账/限制创建的物理块；所有引用和映射释放后才真正回收 | 换出期间 VA 无 backing；运行中的 kernel 访问不是 UVM 可恢复缺页；必须有覆盖访问入口的协议 | 文档能力与源码观察 [D2][N1][T1] |
| VMM host backing / mapped pinned host | 支持对应属性时可建立 host backing 的映射；不等价于设备页自动迁移 | HOST/HOST_NUMA VMM 支持需另查；CPU 备份缓冲不要求采用这种映射 | GPU 经 PCIe 访问主存与“暂停后回迁”是不同语义，性能与可用操作不能沿用 VRAM 假设 | 文档能力 [D1][D2][D7] |
| 原生 device pool / `cudaMallocAsync` / Graph allocation | trim 可释放空闲 backing；不能换出仍存活的分配 | 池/Graph 有物理 backing 计数；release threshold 不是硬配额 | 分配/释放有流内生命周期，capture 后分配归 Graph，不能按普通 malloc 生命周期处理 | 文档能力 [D4][D6] |

CUDA 13.1 的 Driver API 还记录 **managed memory pool**：必须使用 `CU_MEM_ALLOCATION_TYPE_MANAGED`，所有设备需支持 concurrent managed access，不支持 IPC，且 `maxSize` 必须为零。[D4]

所以“所有 async 分配不可迁移”也不准确；应区分默认 device pool 与显式 managed pool，而不能把新接口存在当作当前应用正在使用它。[D4]

`cuMemPoolProps::maxSize` 可限制相应原生 pool 的最大大小，但不是进程级驻留配额；managed pool 又明确不允许非零 `maxSize`。[D4]

这些原生能力只用于划清事实边界；本文不提出与原生配额或 MPS 集成。

## RTX 4060/595 与 RTX 3070 的条件判断

**文档能力：** managed 超额订阅的关键条件是 `CU_DEVICE_ATTRIBUTE_CONCURRENT_MANAGED_ACCESS != 0`，而非“消费卡/数据中心卡”的名称。[D1]

Linux HMM 还要求内核 6.1.24+、6.2.11+ 或 6.3+，CC≥7.5、驱动≥535，以及 NVIDIA Open Kernel Modules。[D1]

两张卡满足文档列出的 CC 门槛，但本次没有查询 `MANAGED_MEMORY`、`CONCURRENT_MANAGED_ACCESS`、`PAGEABLE_MEMORY_ACCESS` 或 open/proprietary 模块状态。[H1][D1]

VMM 必须查询 `VIRTUAL_MEMORY_MANAGEMENT_SUPPORTED`、具体 allocation granularity；若要直接映射主存，还需 `HOST_VIRTUAL_MEMORY_MANAGEMENT_SUPPORTED` 或 `HOST_NUMA_VIRTUAL_MEMORY_MANAGEMENT_SUPPORTED`。[D2][D7]

因此对 RTX 4060/595 的结论是“存在有文档依据的候选机制，具体属性和兼容性未实测”；对 RTX 3070，还增加驱动、运行库、操作系统未知。

尤其不能由“驱动较新”推定任意运行时版本、框架、Graph 或 IPC 使用方式均兼容。[D0][D4][D5]

## UVM：迁移控制不等于容量保证

**文档能力：** `cuMemAllocManaged` 返回时物理页可能尚未建立，随后按访问填充；驱动可为其他分配把 managed 页驱逐到主存。[D1]

`cuMemPrefetchAsync` 只能作用于契约支持的 managed/系统分配等内存，不能用来换出任意普通设备分配；设备空间不足时可驱逐其他 managed 页，不会驱逐 `cuMemAlloc` 或 CUDA array。[D3]

prefetch 在指定 stream 的先前操作之后开始，并在该 stream 后续操作之前完成；它相对 host 和其他设备异步。[D1][D3]

GPU 之后访问这些页，驱动仍可迁回或建立远程映射；一次已完成的 host prefetch 不能证明后续持续满足 `R_i≤B_i`。[D1][D3]

`SetPreferredLocation` 不立即搬数据，也不保证当前位置；`SetAccessedBy` 的重点是映射，不保证驻留。[D3]

device preferred location 甚至可能覆盖驱动的抖动缓解策略，使某些页持续来回迁移；把它当成性能保证没有依据。[D3]

`ReadMostly` 可能产生只读副本，因此主存中有一份数据不能证明 GPU 副本已经回收。[D3]

UVM 自动迁移保证的是合法访问下的数据一致性；应用原有的跨流读写竞态仍需同步，UVM 不修复应用竞态。[D1][D3]

[INFERENCE] UVM 可作为透明容量扩展候选或对照基线，但要宣称物理驻留隔离，仍需额外证据说明控制粒度、观测误差、超限处理和驱动重新迁入行为。

## VMM：必须证明的最小迁移时序

下面是基于 VMM 契约和两份实现得到的正确性要求，不是已实现的 gpucage 协议。[D2][N1][T1]

```mermaid
sequenceDiagram
    participant App as 租户提交线程
    participant Gate as 迁移协调器
    participant GPU as CUDA 上下文与流
    participant Host as 主存备份
    Gate->>App: 阻止新访问与新提交
    Gate->>GPU: 等待所有相关既有工作完成
    Gate->>Host: 取得足量备份空间
    GPU->>Host: D2H 复制
    Gate->>GPU: 等待复制成功完成
    Gate->>GPU: cuMemUnmap，释放所有设备 backing 引用
    Note over App,Host: VA 保留，App 不可访问；完整内容在 Host
    Gate->>GPU: cuMemCreate → cuMemMap 原 VA → cuMemSetAccess
    Host->>GPU: H2D 恢复内容
    Gate->>GPU: 等待恢复成功完成
    Gate->>App: 开放新提交
```

**文档能力：** reservation、physical handle、mapping、access permission 是独立对象；`cuMemMap` 不自动授予访问权限。[D2]

`cuMemUnmap` 后 reservation 仍在；新 mapping 必须重新 `cuMemSetAccess`。解除映射不是主存备份，也不是数据迁移。[D2]

只有最后一个 mapping 与最后一个 handle 引用（含跨进程共享引用）都释放后，设备 allocation 才真正释放；单独 release 或 unmap 不足以证明回收。[D2]

文档要求解除完整连续 mapping，不能任意拆掉一个 mapping 的子区间；换出粒度必须在最初映射设计中考虑，并使用查询到的 granularity。[D2]

**[INFERENCE]** 已返回的普通 `cudaMalloc` 地址不能通过这套 API 无条件原地改造；应从分配创建时就掌握 reservation、backing 与引用生命周期。

**[INFERENCE]** 同步只能排空已提交工作，不能阻止另一 CPU 线程紧接着提交；还需要提交入口和迁移状态之间的互斥。一个迁移 stream 的 event 不会自动等待所有应用 stream。

**[INFERENCE]** 长时间运行的 kernel、持有指针的 device 工作、未覆盖的上下文/提交入口可能延迟安全换出，甚至让它没有及时到达的安全边界；这属于内存正确性约束，不是本文范围外的算力限流设计。

## 实现证据：能证明什么，不能证明什么

### Nixie

**源码观察：** `memory/mod.rs` 使用 device location 和 `CU_MEM_ALLOCATION_TYPE_PINNED` 创建设备 backing，随后 `cuMemMap`、`cuMemSetAccess`；释放顺序为 unmap→release。[N1]

这里的 `PINNED` 是 VMM allocation type，不能据词面误读为这块内存位于 CPU；实际 location 是 DEVICE。[N1]

`streaming.rs` 的 D2H 路径先提交复制并记录 event，worker 等 event 后才 unmap/release；H2D 路径先创建、映射同一地址，再复制和等待完成。[N1]

`set_allow_running(Disable)` 设置 Paused，并调用 `cuCtxSynchronize`；这是实现中的排空机制，不代表所有任意 CUDA context 都已被证明覆盖。[N3]

**源码观察：** `cudaMalloc` 的小分配转发给原始 allocator，大分配进入 VMM；因此“被拦截分配字节”与“可换出设备字节”不是同一个量。[N2]

`cudaMallocAsync` 使用 event 缓存块，未命中时同步 stream 再进入 `cudaMalloc`；它不是天然保留原生 async allocator 所有行为的证据。[N2]

`cudaMemGetInfo` 被改写为 `max_allocation_size - CURRENT_ALLOCATION_SIZE`；这个返回值反映项目虚拟化的预算，不能当作真实设备 free 或 UVM 驻留量。[N2]

**局限：** H2D 的 `cuMemCreate` 遇 OOM 仍有 `todo!("Fallback")`，capture 等待处也有作者标注的 unsound TODO；不能据此宣称迁移失败或并发 capture 已可靠处理。[N1][N3]

这些是固定提交的源码事实；本文没有安装、编译或运行 Nixie，也没有复核其端到端性能或安全结论。

### torch_memory_saver

**项目宣称及源码观察：** pause 保留 VA、释放设备 backing；resume 在同一 VA 创建和映射新 backing。[T1][T2]

**关键区别：** 默认 `enable_cpu_backup=False`，内容会丢弃；只有启用备份路径才复制数据。不能把“resume 地址不变”引用成“默认数据不变”。[T1][T2]

CPU 备份默认使用 `cudaMallocHost`，还可选 `mmap`；`cpu_backup.h` 执行 D2H/H2D，pageable H2D 后有同步。[T3]

Python `pause` 先同步受影响设备，再调用 C++；这表明清空在途工作是具体实现要求，但不等于它会阻止任意其他线程继续提交。[T4]

Graph 支持要求其包装入口和 preload 模式；README 明确提示 NCCL Graph 注册可能因物理 backing 更换而失效，导致 replay hang。[T2][T4]

因此，它证明了“受控分配生命周期下，用 VMM 保地址、按需备份内容”的实现方式；没有证明无需应用配合的普适接入。

## 指标与控制：哪些能用于驻留判断

| 接口/指标 | 实际测量或控制的内容 | 可用于什么判断 | 不能据此证明什么 |
| --- | --- | --- | --- |
| 分配拦截账本 | 逻辑请求、对齐块、reservation、handle 状态 | 自管 VMM 的 `L_i/V_i/R_i` 分账，按物理对象去重 | 不含漏拦截分配、驱动和库内开销；不自动测到 UVM 物理页 [D2][N2] |
| `cuMemGetInfo` / `cudaMemGetInfo` | 当前上下文所见 total、OS 估计 device free；存在多进程竞争 | 设备剩余量辅助观测，记录调用时刻和是否被 hook | 不是每租户驻留表；free 数值不是预留，不能保证下一次分配成功 [D8] |
| NVML process `usedGpuMemory`、device MemoryInfo | 进程总 GPU 使用量、设备 FB 汇总及系统预留字段 | 外部交叉检查真实设备占用变化 | 不提供某 allocation 的页驻留图；GeForce 部分 API 可能不支持；不是强制机制 [D9] |
| `cuMemRangeGetAttribute` | preferred/accessed-by/read-mostly/last-prefetch 属性 | 检查策略与上次请求 | preferred 可不等于实际位置；last-prefetch 不证明开始或完成，更不证明当前驻留 [D3] |
| device pool `RESERVED_MEM_CURRENT` / `USED_MEM_CURRENT` | backing 已分配量 / 应用在用量 | 区分池缓存与活分配；device pool backing 可辅助物理记账 | pool reserved 不是纯 VA reservation；不覆盖池外对象，也不能推定 managed pool 的 GPU 驻留 [D4] |
| Graph reserved/used 属性与 trim | 进程 Graph backing 量、至少一张图映射量；trim 空闲页 | 单独统计 Graph 物理占用 | trim 不释放活 allocation 或运行/排队中 Graph 使用的页，不保存被 free 数据 [D6] |
| VMM create/unmap/release、pool threshold/trim | 前者管理物理对象；后者尝试归还安全可释放的池 backing | 完整引用账本下约束自管 VMM；归还空闲缓存 | access permission 不是驻留控制；release threshold 不是容量上限；trim 不是存活数据换出 [D2][D4] |

NVML 的 `memory` utilization 百分比是采样窗口内读写设备内存的时间占比，不是容量占用率；用于显存配额会混淆带宽活动与字节数。[D9]

[INFERENCE] 对 UVM，此处引用的公开接口没有给出完整、实时、每租户逐页驻留真值；对 VMM，自管物理对象账本更确定，但仍须外部观测校准系统开销。

[INFERENCE] 观测应从独立进程取得，并保留原生 API 与 hook 返回值的差异；否则像 Nixie 这样的预算改写可能形成“自己报告自己正确”的循环。

## Graph、池与 IPC 为什么改变透明性边界

**文档能力：** async 分配返回指针不代表 stream allocation 已执行；跨 stream 使用需要事件或其他依赖，free 后访问为未定义行为。[D4]

capture 中 `cuMemAllocAsync` 生成 Graph allocation node，分配归 Graph；不能简单把函数调用当成已经建立并永久有效的普通分配。[D4]

Graph allocation 地址在节点生命周期内稳定，但 allocation 可每次执行重新创建，free 后内容不持久；Graph 自己也会做 backing alias/remapping。[D6]

capture 期间同步正在 capture 的 stream/event，或包含它的 device/context，是非法操作；“所有情况都先 device synchronize”不是可普遍套用的方案。[D6]

[INFERENCE] 外部既存 buffer 的 Graph replay 与 Graph 内存节点需分开验证；恢复同一 VA 是必要条件之一，不能覆盖 NCCL 或其他库持有的物理注册信息。[T2][D6]

**文档能力：** 普通进程的 device pointer 不在其他进程直接有效；共享需要 IPC/VMM handle，再得到接收进程本地指针。[D5]

legacy IPC 不支持 managed；VMM 支持显式 shareable handle，但 handle 生命周期和引用计数独立于一个进程的某个 VA。[D2][D5]

[INFERENCE] 若一个物理 allocation 被另一个进程映射，单方 unmap 不会释放整个物理对象；单方用新 handle 恢复自己的 VA，也不会更新接收者的旧 mapping。

因此，共享 allocation 的透明换出需要所有共享者参与或明确拒绝；不能把“独立租户地址空间”与“同一共享对象的别名”混记。[D2][D5]

## 资源耗尽、中断与故障边界

### 主存和 pinned memory 不是无限后备

**文档能力：** 大量 page-locked host allocation 会减少系统可分页内存并降低性能；这些 API 可以返回 OOM。[D1]

**源码观察：** torch_memory_saver 为备份分配 pinned 或 mmap buffer；保留 CPU backup 可使活跃状态继续占用同等量的主存。[T2][T3]

**[INFERENCE]** 使用 pageable backing 可以改变主存压力和复制路径，不能创造容量；从 mmap 成功到实际页面写入仍不是“未来一定有足量物理主存”的证明。

**[INFERENCE]** 安全换出应在释放最后一个 GPU 副本前，确认备份空间已可用且 D2H 成功；若备份分配或复制失败，应保持最后一个有效副本并向上层报告失败。

**[INFERENCE]** 回迁时 GPU 可能再次 OOM；必须保留 host 的完整副本和“尚未可访问”的状态，而不能因为 VA 已映射就报告恢复成功。[N1][T1]

### 迁移中断和异常进程死亡

| 事件 | 已有证据 | 开题中必须保留的边界 |
| --- | --- | --- |
| D2H 尚未完成 | Nixie 先等复制 event，再释放设备页 [N1] | 中途 host 数据可能不完整；不得提早计入已回收字节或已完成备份 [INFERENCE] |
| H2D 尚未完成 | Nixie 完成 event 后才返回迁移响应 [N1] | 不得在此之前放行应用；失败后 host 副本是否保留要写入协议 [INFERENCE] |
| 租户进程被 SIGKILL/退出 | Xid 45 说明内核驱动拆除被中止的 GPU 应用 [D10] | 不能声称 destructor 一定执行；外部账本、SHM 和共享 handle 的清理仍需证明 [INFERENCE] |
| 控制器或迁移线程退出 | 本文没有此类运行验证 | 被暂停租户可能无法自行完成回迁；“进程仍活着”不保证服务可用 [INFERENCE] |
| GPU/context 在复制中失效 | CUDA 错误可延迟在后续 API 上报 [D2][D3] | 未成功完成的迁移不能宣称内容完整；主存备份也不能恢复已经失效的执行上下文 [INFERENCE] |

VMM 物理释放取决于全部 mapping/reference；若别的进程或导出的 OS handle 仍持有对象，单个进程死亡不能推出所有共享资源已经回收。[D2]

本文不提出崩溃恢复或 checkpoint 产品机制，但异常死亡和迁移中断必须列入保证合同的失败条件。

### 地址空间隔离与故障隔离必须分别陈述

**文档能力：** 独立进程本地指针、显式 handle 导入和 VMM access 权限提供地址可见性边界；这不包含恶意绕过安全证明。[D2][D5]

普通参数错误、分配 OOM、launch out-of-resources 与 device illegal access 不是同一种错误；应保留返回码、发生 API、首次异步错误位置。[D1][D11]

`CUDA_ERROR_ILLEGAL_ADDRESS(700)` 和 `LAUNCH_FAILED(719)` 的文档说明进程状态不一致，后续 CUDA 工作继续报错，需终止重启；`ASSERT(710)` 使 context 不可用，既有分配失效。[D11]

Xid 43 描述应用软件故障需终止、GPU 仍健康；Xid 31 的 MMU fault 常见于应用错误，也可能来自驱动或硬件。[D10]

所以不能声称“一次普通应用错误必然重置整卡”，也不能声称“非法访存绝不影响另一租户”；后者在两张消费卡上尚无本文所需的保证证据。[D10][D11]

Xid 79 表示 PCIe 上 GPU 已不可访问；这是共享设备层面的失效，独立 VA 不能让另一租户继续访问同一失联 GPU。[D10]

r555 文档的 contained/uncontained ECC 恢复说明从 A100 等支持 error containment 的 GPU 开始；不能用来证明 RTX 4060/3070 有同等能力。[D10]

**[INFERENCE]** fatal GPU reset、驱动/硬件失效可能使多个租户丢失可用 context；本项目的主存换出本身不提供对此的完整隔离或自动重建保证。

普通错误应否保证 B 继续正常、fatal fault 应承诺到哪一级，仍是地图中的用户决策；本报告没有擅自将这些错误排除。

### checkpoint 背景边界

NVIDIA 固定提交的 README 仍列出“不支持 UVM memory、`cuMemExportToShareableHandle` 创建的 IPC memory”，且错误后不保证进程状态良好；595 与 610 的 IPC 能力也有版本区别。[C1]

这说明不能把 checkpoint 的透明性当成 UVM 或 VMM 任意组合的兼容证明；checkpoint/restore 本身不属于本地图的研究路线。

## 最小未来判别实验：全部未执行

以下是后续可批准的实验设计，不是本报告的验证结果；优先小内存、短 kernel、单一变量，不以填满 8 GB 为起点。

| 实验 | 最小输入与步骤 | 必留观测 | 能区分的选择 |
| --- | --- | --- | --- |
| 1. 能力指纹 | 两张卡分别记录 GPU/driver/runtime、内核模块类型和上述 device attributes；不改系统 | 原始属性、错误码、版本、granularity | managed、HMM、device VMM、host VMM 哪些实际可用；3070 版本未知首先解决 |
| 2. managed 与普通分配对照 | 各 64 MiB，写入确定图案；managed 做 GPU→host prefetch→GPU 访问，普通分配检查 API 合同 | 每阶段同步、内容校验、外部 FB/process 量、prefetch 请求属性 | UVM 保内容和重入；last-prefetch 与真实占用变化为何不同；不用于证明硬 quota |
| 3. VMM 生命周期 | 两个 granularity 对齐块，D2H→unmap/release→同 VA map/set-access→H2D；同时记保留 handle 的对照 | 指针恒等、全内容 hash、引用账本、外部释放量和回迁耗时 | 保地址≠保内容；unmap≠物理释放；小粒度显式换出是否可行 |
| 4. 在途工作与并发入口 | 两个 stream 写不重叠块，一条提交线程竞争迁移入口；短 kernel、显式事件依赖 | 提交/排空/复制/放行时序及内容 hash | 一条流 event 是否覆盖全部访问；同步后新增提交能否被阻止；不访问未映射指针 |
| 5. async / Graph 接口矩阵 | 各 16–64 MiB：默认池缓存、captured malloc/free、使用既存 buffer 的 replay；另记库注册依赖 | pool/Graph used/reserved、capture 错误、指针/内容、回放结果 | 空闲 trim 与存活换出区别；Graph 包装是否需要改变接入合同 |
| 6. 受控失败与死亡清理 | 给测试 allocator 注入明确的 host/GPU 分配失败；独立小进程在各迁移阶段退出，含共享 handle 对照 | 最后有效副本、是否提前放行、外部占用、SHM/handle 生命周期 | OOM、中断、租户死亡是否泄漏或误报成功；不耗尽真实主存、不故意触发 GPU reset |
| 7. 两租户合同与普通错误 | A/B 各 64 MiB 保证候选、96 MiB burst 候选；验证计费后，再在专用可丢弃环境测试 A 参数错误/设备错误与 B 短校验任务 | `L/V/R/H/O`、返回码、B 内容与延迟、Xid、退出清理记录 | 先区分逻辑/驻留 cap，再观察具体错误传播；小实验不能证明任意 fatal fault 隔离 |

IPC 一旦纳入候选接入范围，应在实验 3/6 增加同一物理 handle 的导出、导入和别名；否则结果只能描述无共享 allocation 的工作负载。

fatal reset 的边界优先由驱动文档和自然故障证据界定；本任务不安排任何重置、压力、SSH、驱动升级或系统修改。

性能评估应分别报告 D2H/H2D 字节与耗时、达到安全边界的等待、额外主存、不可回收开销、应用结果和恢复等待；不能只看成功分配或 nvidia-smi 下降。[INFERENCE]

## 尚未解决的事实与决策

- **实际能力未知：** 两张卡的完整属性、3070 当前驱动，以及当前框架/运行库和模块配置。
- **接入覆盖未知：** 普通/async/Graph/IPC、直接 Driver API、自建 allocator、库内分配与多个 context 的实际使用集合。
- **驻留合同未定义：** `G_i/B_i` 对逻辑还是物理字节生效，系统开销如何归属，以及超限和回迁等待如何处理。
- **故障合同未定义：** 普通应用错误、进程死亡和 fatal GPU fault 分别承诺哪些内容、清理和可用性结果。
- **实现可靠性未验证：** Nixie/TMS 的源码结构不是这两张卡上的运行证明，既往没有可保留证据的手工测试不作为验证。

本科开题可据此提出待验证问题：**在明确的 CUDA 接入集合和错误合同内，透明分配接管能否以可观测的物理预算完成保内容换出与回迁，代价及边界是什么？**

这仍是假设与评估问题，不是已经证明的新颖性、普适兼容性或强隔离能力。

## 一手来源索引

- [D0] NVIDIA，CUDA Toolkit 13.1 Release Notes，§2.2、Table 3：[驱动兼容与版本](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-toolkit-release-notes/index.html#cuda-driver)。
- [D1] NVIDIA，CUDA 13.1 Driver API，Memory Management：`cuMemAllocManaged`、`cuMemAllocHost`：[分配与超额订阅](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-driver-api/group__CUDA__MEM.html)；Programming Guide §4.1：[UVM/HMM、allocator 表、prefetch](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-programming-guide/04-special-topics/unified-memory.html)。
- [D2] NVIDIA，CUDA 13.1 Driver API §6.14：[VMM 完整契约](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-driver-api/group__CUDA__VA.html)，重点 `cuMemAddressReserve/Create/Map/SetAccess/Unmap/Release`；[VMM Guide 的支持查询](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-programming-guide/04-special-topics/virtual-memory-management.html#query-for-support)。
- [D3] NVIDIA，CUDA 13.1 Driver API §6.17：[Unified Addressing](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-driver-api/group__CUDA__UNIFIED.html)，重点 `cuMemAdvise`、`cuMemPrefetchAsync`、`cuMemRangeGetAttribute`。
- [D4] NVIDIA，CUDA 13.1 Driver API §6.15：[Stream Ordered Memory Allocator](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-driver-api/group__CUDA__MALLOC__ASYNC.html)，重点 allocation/free 生命周期、pool create/maxSize、managed pool、used/reserved、threshold/trim。
- [D5] NVIDIA，CUDA 13.1 Programming Guide §4.15：[Interprocess Communication](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-programming-guide/04-special-topics/inter-process-communication.html)。
- [D6] NVIDIA，CUDA 13.1 归档中的 legacy C++ Programming Guide：[Graph Memory Nodes](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-c-programming-guide/index.html#graph-memory-nodes)、[Prohibited and Unhandled Operations during capture](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-c-programming-guide/index.html#prohibited-and-unhandled-operations)。
- [D7] NVIDIA，CUDA 13.1 Driver API：[Device attributes](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-driver-api/group__CUDA__TYPES.html)，重点 `VIRTUAL_MEMORY_MANAGEMENT_SUPPORTED`、`HOST_NUMA_VIRTUAL_MEMORY_MANAGEMENT_SUPPORTED`、`HOST_VIRTUAL_MEMORY_MANAGEMENT_SUPPORTED`。
- [D8] NVIDIA，CUDA 13.1 Driver API：[cuMemGetInfo 所在 Memory Management](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-driver-api/group__CUDA__MEM.html)，说明 OS free 估计和多租户竞争。
- [D9] NVIDIA，NVML 13.0.39，固定提交：[nvml.h](https://github.com/NVIDIA/go-nvml/blob/6950f761d65243387893bc1e809f3a82c47eac90/pkg/nvml/nvml.h#L254)，重点 `nvmlMemory_t/v2`、`nvmlUtilization_t`、`nvmlProcessInfo_t`、[MemoryInfo](https://github.com/NVIDIA/go-nvml/blob/6950f761d65243387893bc1e809f3a82c47eac90/pkg/nvml/nvml.h#L6290)、[ComputeRunningProcesses](https://github.com/NVIDIA/go-nvml/blob/6950f761d65243387893bc1e809f3a82c47eac90/pkg/nvml/nvml.h#L6943)。
- [D10] NVIDIA，Xid Errors r555 archive：[Xid 31/43/45/79 与 94/95](https://docs.nvidia.com/deploy/xid-errors/archive/index.html#common-xid-errors)。文档同时提示 Xid 不是唯一根因诊断。
- [D11] NVIDIA，CUDA 13.1 Driver API：[CUDA error enum](https://docs.nvidia.com/cuda/archive/13.1.0/cuda-driver-api/group__CUDA__TYPES.html)，重点 700、701、710、719。
- [H1] NVIDIA，[CUDA GPU Compute Capability](https://developer.nvidia.com/cuda-gpus)，当前表，访问于 2026-12-07。
- [N1] Nixie 固定提交：[memory/mod.rs](https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/sidecar/src/memory/mod.rs)、[streaming.rs](https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/sidecar/src/memory/streaming.rs)。
- [N2] Nixie 固定提交：[intercept.rs](https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/sidecar/src/intercept.rs)，重点 `cudaMalloc`、`cudaMallocAsync`、`cudaFreeAsync`、`cudaMemGetInfo`。
- [N3] Nixie 固定提交：[schedule/mod.rs](https://github.com/XOR-op/Nixie/blob/eebf5839a869041e8ee2f342775b4b3041ab2fd0/src/sidecar/src/schedule/mod.rs)，重点 `set_allow_running`，含 capture 等待的作者 TODO。
- [T1] torch_memory_saver 固定提交：[csrc/core.cpp](https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/csrc/core.cpp)，重点 malloc/pause/resume。
- [T2] torch_memory_saver 固定提交：[README](https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/README.md)，重点 CPU Backup、Release Memory in CUDA Graph、Hook Modes。
- [T3] torch_memory_saver 固定提交：[csrc/cpu_backup.h](https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/csrc/cpu_backup.h)。
- [T4] torch_memory_saver 固定提交：[entrypoint.py](https://github.com/fzyzcjy/torch_memory_saver/blob/f67956841b39ffc1ab3103f23a717d7fcdc36222/torch_memory_saver/entrypoint.py)，重点 `_sync_affected_devices`、pause、cuda_graph。
- [C1] NVIDIA cuda-checkpoint 固定提交：[README Functionality 与版本说明](https://github.com/NVIDIA/cuda-checkpoint/blob/ffac063f7b71b9a8c7208432ef9a5ef76eef0004/README.md#functionality)。

## 验证声明

本报告实际完成的是官方文档读取、GitHub 提交固定及源码检查；引用支持对应条目的接口契约或源码行为。

没有执行 GPU 实验、SSH、安装、升级、驱动操作、构建、测试或压力任务；所有未来实验均未执行，源码检查不作为运行验证。
