# 02 · 软件架构

> 结论先行：这是一个 **7 crate 的 Cargo workspace**，按 DDD（领域驱动设计）分层，
> 共 95 个源文件模块，除 3 个基础 crate 外**全部自研**。

## 1. Workspace 布局

从二进制中未剥离的 panic 路径可还原出完整工程结构：

```
<workspace>/
├── crates/
│   ├── app/                    ← 应用层：启动、会话管理、配置、设备身份
│   ├── http/                   ← HTTP 实体抽象
│   ├── infra/                  ← 基础设施：35 个模块（最大头）
│   ├── tunnel_wire/            ← 隧道线格式编解码
│   ├── ws/                     ← WebSocket 帧编解码
│   └── domain/                 ← 领域层，11 个子 crate
│       ├── browser/
│       ├── clipboard/
│       ├── desktop/
│       ├── file/
│       ├── host/
│       ├── keyboard/
│       ├── plugin/
│       ├── proxy_flow/
│       ├── proxy_forward/
│       ├── telegram/
│       └── terminal/
└── Cargo.toml
```

### 分层语义

```
        ┌─────────────┐
        │     app     │  编排：谁在什么时候调用谁
        └──────┬──────┘
               │
   ┌───────────┴───────────┐
   │        domain         │  领域能力：每个子 crate 一件事
   └───────────┬───────────┘
               │
        ┌──────┴──────┐
        │    infra    │  基础设施：IO、加密、编码、协议
        └──────┬──────┘
               │
   ┌───────────┴───────────┐
   │  ws / http / tunnel_wire│  线格式：字节怎么排
   └───────────────────────┘
```

这个划分方式说明作者熟悉常规的 Rust 工程实践（不是随手堆代码）：
- **domain 层零 IO**：每个子域只表达"要做什么"，不关心怎么做
- **infra 层提供实现**：DNS、传输、存储、编解码
- **app 层做编排**：`runtime/loop.rs` 是主事件循环

## 2. 依赖解剖：只有 3 个第三方 crate

穷举二进制内全部 `index.crates.io-*` 路径并去重：

| crate | 版本 | 实际作用 |
|---|---|---|
| `ahash` | 0.8.12 | 快速哈希算法 |
| `hashbrown` | 0.14.5 | ahash 的宿主哈希表容器 |
| `miniz_oxide` | 0.7.4 | deflate 压缩（纯算法） |

**这三个都是"数据结构 / 压缩算法"基础件，不含任何业务逻辑。**

而正常 Rust 程序几乎必然出现的这些，命中数 **全部为 0**：

```
tokio  async_std  smol  rayon  crossbeam  parking_lot
serde_json  syn  quote  proc_macro
rustls  openssl  hyper  reqwest  tungstenite
windows  windows-sys
```

### 为什么这件事很重要

一个用 Rust 写网络程序却不引入 `tokio` 或 `rustls` 的项目，只有两种可能：

1. 作者刻意手写全部底层（为了体积、为了规避检测、或纯技术洁癖）
2. 这个二进制经过特殊处理，把依赖信息抹掉了

第 2 种不成立 —— 因为**自研模块的路径完整保留在二进制里**（95 条），如果要做信息抹除，
不会只抹第三方而不抹自己的。所以只能是第 1 种：**刻意的零依赖设计**。

## 3. 自写替代清单

这是本样本最有技术含量的部分 —— 一整套"标准库重写"：

| 自研模块 | 替代了什么 | 说明 |
|---|---|---|
| `infra/json/{parse,serialize,value}.rs` | `serde_json` | 手写 JSON 词法+语法分析器与序列化器 |
| `infra/jpegenc/{dct,mod}.rs` | `image` / `zune-jpeg` | 手写 JPEG 编码（DCT 变换 + 量化表） |
| `ws/src/frame.rs` | `tungstenite` | 手写 WebSocket 帧编解码（含掩码、分片） |
| `infra/transport/http_client/{dial,pool,stream}.rs` | `reqwest` / `hyper` | 手写 HTTP/1.1 客户端与连接池 |
| `infra/transport/crypto.rs` + SChannel 绑定 | `rustls` / `openssl` | 直接调 Windows SChannel 做 TLS |
| `infra/dnsresolve/doh/{http,wire}.rs` | `hickory-dns` | 手写 DNS-over-HTTPS 报文 |
| `infra/netroute/socks5/{io,protocol}.rs` | `socks` | 手写 SOCKS5 协议 |
| `infra/zip_stream.rs` / `ziparc.rs` | `zip` | 手写流式 zip 打包 |
| `infra/minirex.rs` | `regex` | 手写迷你正则引擎 |
| `infra/mxvm/{cells,dialect,pathdecode,vm}.rs` | **无对应库** | 自定义字节码虚拟机 |
| `app/cryptoaddr/{base58,bech32,cashaddr,keccak,monero,stellar}.rs` | 各币种 SDK | 手写六种加密货币地址编解码与校验 |

### 关于 `mxvm`

`mxvm` = 自定义字节码虚拟机，四件套：

- `cells.rs` — 内存单元模型
- `dialect.rs` — 指令集定义
- `pathdecode.rs` — 路径/地址编码
- `vm.rs` — 执行引擎

配合二进制里出现的 `VM_GAS_EXHAUSTED` 常量，这是一个**带 gas 计量的执行沙箱** ——
用途是安全地执行**服务端下发的脚本**，避免恶意/错误脚本把客户端搞崩。

这是相当高端的做法：攻击者可以在不下发新样本的情况下，通过 VM 加载新逻辑。**这是 APT 级设计。**

## 4. 模块职责清单（95 个，按 crate 分组）

### 4.1 `crates/app`（24 个）

| 模块 | 职责 |
|---|---|
| `app/archive_cleanup.rs` | 用完即清的临时归档清理 |
| `app/device_profile.rs` | 生成/维护主机画像（主机名、硬件指纹等） |
| `device_identity.rs` | 设备唯一 ID，持久化 |
| `status_change.rs` | 状态变更广播 |
| `bootstrap/config_buffer.rs` | 配置缓冲区（配置可能加密/分片下发） |
| `config/mod.rs` | 配置加载与解析 |
| `runtime/loop.rs` | **主事件循环** |
| `runtime/desktop_input/{queue,worker}.rs` | 远程键鼠指令队列与执行 worker |
| `session/extbridge.rs` | 会话桥接（`ExtBridgeSessionInitData` 协议常量出自此处） |
| `session/network_time.rs` | 网络校时（用 NTP 类服务器对齐时间，保证指令时效） |
| `session/endpoints/discovery/work.rs` | C2 端点发现 |
| `session/endpoints/select/{measure,score}.rs` | 端点质量测量与打分 |
| `session/endpoints/select/pipeline/{runtime,state}.rs` | 端点选择流水线（状态机） |
| `session/proxy_data/data_loop.rs` | 代理数据循环 |
| `session/proxy_data/downstream_replay.rs` | 下行数据重放（断线续传语义） |
| `session/proxy_data/target/reads.rs` | 目标端读取 |
| `cryptoaddr/{base58,bech32,cashaddr,keccak,monero,stellar,mod}.rs` | 币种地址编解码与校验 |

> **端点选择流水线**（discovery → measure → score → select/pipeline）是一个真正的
> "多 C2 自动优选"实现：发现候选、测延迟/可用性、打分、按状态机切换。
> 这正是我们在动态测试中看到的 **1 小时 327 次重连、每次间隔 3~7 秒** 的代码侧解释。

### 4.2 `crates/domain/*`（11 个子域）

| 子域 | 模块 | 能力 |
|---|---|---|
| `browser` | `clean/cleaner.rs`, `clean/registry.rs` | 清理浏览器痕迹与注册表（反取证） |
| `clipboard` | `hijack/replace.rs` | **剪贴板地址劫持** |
| `desktop` | `session.rs`, `session/capture.rs`, `session/image.rs`, `input/ownership.rs` | 截屏会话、图像编码、输入归属判定 |
| `file` | `command.rs`, `search/{entry,mft_index,scan}.rs` | 文件操作、**NTFS MFT 全盘索引检索** |
| `host` | `process.rs` | 进程枚举/管理 |
| `keyboard` | `listener.rs` | 键盘记录 |
| `plugin` | `pluginloader/{map,pe}.rs`, `pluginrunner/{artifact_stage,decrypt,runner}.rs` | **PE 插件热加载**（映射、解密、落地、执行） |
| `proxy_flow` | `flow.rs`, `recovery.rs`, `retirement.rs` | 代理流量编排与故障恢复 |
| `proxy_forward` | `recovery.rs`, `runtime.rs` | 端口转发 |
| `telegram` | `batch/{scanner,catalog,packer}.rs` | **tdata 扫描 → 编目 → 打包** |
| `terminal` | `session.rs` | 远程 Shell |

### 4.3 `crates/infra`（35 个）

| 分组 | 模块 | 说明 |
|---|---|---|
| **crash** | `crash/recovery.rs` | 崩溃恢复（重启后继续工作） |
| **desktop_input** | `desktop_input/windows.rs` | Win32 输入注入实现 |
| **dnsresolve** | `dnsresolve/dial.rs`, `doh/{http,wire}.rs`, `resolver/segment.rs`, `screen_evidence.rs` | DoH 客户端、解析器分片、**DNS 结果筛选取证** |
| **input_hook** | `input_hook/mod.rs` | 全局输入钩子 |
| **jpegenc** | `jpegenc/dct.rs`, `jpegenc/mod.rs` | JPEG 编码器 |
| **json** | `json/{parse,serialize,value}.rs` | JSON 实现 |
| **local_store** | `local_store/{anchor,resolve}.rs` | 本地持久化定位 |
| **minirex** | `minirex.rs` | 迷你正则 |
| **mxvm** | `mxvm/{cells,dialect,pathdecode,vm}.rs` | 字节码 VM |
| **netroute** | `netroute/heur/ports.rs`, `manager/state.rs`, `probe/{pac,transport}.rs`, `scan/coordinator/round.rs`, `scan/screen/tunnel.rs`, `scan/verdict.rs`, `socks5/{io,protocol}.rs` | **内网探测**：端口启发式、PAC 探测、扫描协调、结果判定、SOCKS5 |
| **neturl** | `neturl/mod.rs` | URL 解析 |
| **transport** | `transport/crypto.rs`, `http_client/{dial,pool,stream}.rs`, `http_over_ws/{mux,wire}.rs`, `session.rs` | **传输栈**：TLS、HTTP 客户端、**HTTP-over-WebSocket 多路复用** |
| **zip** | `zip_stream.rs`, `ziparc.rs` | 流式 zip |

### 4.4 线格式层

| crate | 模块 | 说明 |
|---|---|---|
| `crates/ws` | `frame.rs` | WebSocket 帧 |
| `crates/http` | `entity.rs` | HTTP 实体 |
| `crates/tunnel_wire` | `codec.rs` | **隧道线协议**编解码 |

## 5. 架构层面的几个观察

### 5.1 三段式传输栈

```
应用数据
   ↓
tunnel_wire/codec      自定义隧道线格式
   ↓
http_over_ws/mux       HTTP 语义跑在 WebSocket 上（多路复用）
   ↓
ws/frame               WebSocket 帧
   ↓
transport/http_client  手写 HTTP/1.1
   ↓
transport/crypto       SChannel TLS
   ↓
TCP 443
```

把 C2 流量包装成 **WebSocket 上的 HTTP**，从网络层看就是一个浏览器在跟某网站正常通信。
这是我们动态测试中看到"TLS ClientHello 的 SNI 是 `jh.iixjed.com`，但应用层看不出聊天协议"的原因。

### 5.2 端点选择是一个完整子系统

`discovery → measure → score → pipeline` 四个模块构成一个自适应选路系统：

- 发现可用端点（`discovery/work.rs`）
- 测量质量（`select/measure.rs`）
- 打分排序（`select/score.rs`）
- 状态机切换（`select/pipeline/*`）

配合 `network_time.rs` 的校时 —— 说明协议里有**时效性指令**（指令过期失效，防止重放）。

### 5.3 插件系统

`domain/plugin` 五个模块构成完整的 PE 插件链：

```
pluginloader/pe.rs        → 解析 PE 结构
pluginloader/map.rs       → 映射到内存
pluginrunner/decrypt.rs   → 解密插件
pluginrunner/artifact_stage.rs → 落地暂存
pluginrunner/runner.rs    → 执行
```

**这解释了为什么样本能做到"无更新文件、功能却能变"** —— 新能力以加密 PE 插件形式下发。

### 5.4 反取证闭环

- `browser/clean/{cleaner,registry}.rs` — 清浏览器历史/Cookie
- `app/archive_cleanup.rs` — 清自己产生的临时归档
- `infra/crash/recovery.rs` — 崩溃后可恢复继续工作

清理 + 恢复并存，是**长期驻留**的设计取向，不是一次性投毒。

## 6. 代码质量评估

从工程角度看，这份代码水平明显高于常见的黑产工具：

**优点**
- 分层清晰，职责单一（95 个模块，平均每模块职责很窄）
- 命名规范统一（英文语义化，无拼音、无缩写乱用）
- 有自研 VM、插件系统、端点优选这类"基础设施级"建设
- 错误处理走 `panic` 路径保留（说明未做刻意抹除，也说明未做过度优化）

**代价**
- 零依赖导致代码量巨大（2.4 MB 二进制 ≈ 数万行源码）
- 自写 TLS/HTTP/JSON 意味着更多潜在 bug
- 需要团队才能维护

**结论**：这是**团队级投入**的产物，具备产品化特征，不是个人一次性作品。

## 7. 小结

| 维度 | 结论 |
|---|---|
| 工程结构 | 7 crate workspace，DDD 分层 |
| 代码规模 | 95 个模块，估算 3~6 万行 Rust |
| 第三方依赖 | 仅 3 个（ahash/hashbrown/miniz_oxide） |
| 技术亮点 | 自研字节码 VM、PE 插件热加载、端点优选子系统 |
| 成熟度 | 产品级，可持续运营 |
| 来源 | 自研（详见 §09） |
