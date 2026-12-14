# 04 · 能力矩阵

> 本章按"这套工具能对受害者做什么"组织，每个能力标注其代码证据与危害等级。

危害等级：🔴 极高（直接造成资产损失） / 🟠 高（长期控制） / 🟡 中（信息收集）

## 1. 窃密能力

### 1.1 Telegram 账号窃取 🔴

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/telegram/src/batch/scanner.rs`、`catalog.rs`、`packer.rs` |
| 相关常量 | `tdata_unreadable`、`upload_http_status` |
| 目标 | `%APPDATA%\Telegram Desktop\tdata` |

**这是本样本的核心目的。** 三个模块构成一条生产线：

```
scanner.rs   → 扫描文件系统，定位所有 tdata 目录（多账号、多版本、便携版）
catalog.rs   → 编目：账号名、手机号、注册时间、是否会员、活跃度
packer.rs    → 打包成可上传的归档
```

`tdata` 是 Telegram Desktop 的本地加密数据库，包含登录会话密钥。
拿到 `tdata` 目录 = 拿到该账号的登录态，可离线解密后在别处登录，
**不需要验证码、不需要二次验证，受害者毫无感知**。

这也是为什么 `tdata_unreadable` 这个常量存在 —— 当 tdata 版本不兼容或文件损坏时，
扫描器会记录"这个读不了"，仅上报失败状态而不中断流程。**有专门的错误分类，
说明是在批量、规模化地做这件事。**

> 这就是"成品号"的来源。本文档分析的样本，正是生产"成品号"的作业工具。

### 1.2 剪贴板加密货币地址劫持 🔴

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/clipboard/src/hijack/replace.rs` |
| 支撑模块 | `app/cryptoaddr/{base58,bech32,cashaddr,keccak,monero,stellar}.rs` |

工作方式：

1. 持续监视剪贴板内容
2. 用六种币种的地址校验算法判断"这是不是一个加密货币地址"
3. 如果是，替换成攻击者自己的同类型地址
4. 受害者在钱包里粘贴后，钱直接打进攻击者账户

支持的币种从模块名可确定：

| 编码方式 | 对应币种 |
|---|---|
| `base58` | Bitcoin（BTC）、部分山寨币 |
| `bech32` | Bitcoin SegWit（bc1q...）、Cardano 等 |
| `cashaddr` | Bitcoin Cash（BCH） |
| `keccak` | Ethereum（ETH）及所有 EVM 链 |
| `monero` | Monero（XMR） |
| `stellar` | Stellar（XLM） |

**为什么要自己实现这些编解码？** 因为要能**正确识别并生成**同类型地址 ——
换成错误格式的地址，受害者转不出去，劫持就失败了。这说明作者对这块业务很熟练。

### 1.3 键盘记录 🟠

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/keyboard/src/listener.rs`、`infra/input_hook/mod.rs` |

全局低级键盘钩子，记录所有按键。通常用于抓密码、助记词、聊天内容。

### 1.4 浏览器数据 🔴

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/browser/src/clean/{cleaner,registry}.rs` |

注意这两个模块是**清理**，不是窃取。窃取部分大概率在插件里（`domain/plugin`），
或者用通用文件搜索能力抓取。清理能力的存在说明**窃取已经发生并完成，现在要收尾**。

### 1.5 全盘文件检索 🟠

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/file/src/search/{mft_index,scan,entry}.rs` |

`mft_index.rs` 直接读 **NTFS 主文件表（MFT）**，这是磁盘上所有文件的元数据索引。
相比遍历目录，读 MFT 可以：

- 绕过文件系统 API 监控
- 发现已删除文件的痕迹
- 极快地枚举数十万文件
- 不受访问权限限制（部分情况）

找什么？钱包文件、助记词截图、`tdata`、`.env`、私钥、备份文件。

## 2. 控制能力

### 2.1 远程 Shell 🟠

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/terminal/src/session.rs`、`domain/file/src/command.rs` |

### 2.2 远程桌面（截屏 + 键鼠）🟠

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/desktop/src/session/{capture,image}.rs`、`infra/jpegenc/*`、`infra/desktop_input/windows.rs`、`app/runtime/desktop_input/{queue,worker}.rs` |

- **截屏**：DXGI / D3D11 桌面复制（比 GDI 快，能抓全屏/多屏）
- **编码**：自己写的 JPEG 编码器，控制带宽
- **输入**：Win32 `SendInput` 类注入，控制鼠标键盘
- `input/ownership.rs` 判断"这次输入是人还是程序"，避免自己打架

**为什么要自研 JPEG 编码？** 因为要控制压缩率与质量，在低带宽下维持可用帧率。
用现成库会引入依赖，且体积大。

### 2.3 文件管理 🟡

上传、下载、删除、执行。`domain/file/src/command.rs`。

### 2.4 进程控制 🟡

`domain/host/src/process.rs` —— 枚举、结束进程（常用于关杀软/关监控）。

## 3. 网络能力

### 3.1 内网穿透与代理 🟠

| 项 | 内容 |
|---|---|
| 代码证据 | `infra/transport/http_over_ws/{mux,wire}.rs`、`crates/tunnel_wire/codec.rs` |

把受控主机变成代理节点，攻击者可以借它访问受害者内网。

### 3.2 SOCKS5 服务 🟠

`infra/netroute/socks5/{io,protocol}.rs` —— 自己实现 SOCKS5 服务端，
提供标准代理接口给上层工具（浏览器、扫描器）使用。

### 3.3 内网探测 🟠

| 模块 | 作用 |
|---|---|
| `netroute/heur/ports.rs` | 端口启发式 |
| `netroute/probe/pac.rs` | **读 PAC 文件找企业代理** |
| `netroute/scan/coordinator/round.rs` | 扫描轮次控制 |
| `netroute/scan/verdict.rs` | 存活判断 |

`probe/pac.rs` 存在说明这个工具**明确考虑了企业内网场景**。

### 3.4 端口转发 🟡

`domain/proxy_forward/{runtime,recovery}.rs` —— 定向端口转发，配合内网探测使用。

## 4. 对抗与持久能力

### 4.1 PE 插件热加载 🟠

| 项 | 内容 |
|---|---|
| 代码证据 | `domain/plugin/src/pluginloader/{pe,map}.rs`、`pluginrunner/{decrypt,artifact_stage,runner}.rs` |

**这是最有威胁的能力之一。** 服务端可以在不下发新样本的情况下，
给已感染主机投递加密 PE 插件并执行 —— 功能无限扩展，而文件哈希永远不变。

### 4.2 字节码虚拟机（mxvm）🟠

| 项 | 内容 |
|---|---|
| 代码证据 | `infra/mxvm/{cells,dialect,pathdecode,vm}.rs` |
| 相关常量 | `VM_GAS_EXHAUSTED` |

服务端下发脚本，本地 VM 执行。带 gas 计量（防止死循环拖垮客户端）。
比 PE 插件更轻量、更隐蔽 —— 纯数据流，无新文件落地。

### 4.3 反取证 🟠

| 模块 | 作用 |
|---|---|
| `browser/clean/cleaner.rs` | 清浏览器历史/Cookie/缓存 |
| `browser/clean/registry.rs` | 清注册表痕迹 |
| `app/archive_cleanup.rs` | 清自己产生的临时归档 |

### 4.4 崩溃恢复 🟡

`infra/crash/recovery.rs` —— 崩溃/被杀后重建状态继续工作。

### 4.5 网络校时 🟡

`app/session/network_time.rs` —— 对齐时间，配合有时效性的指令（防重放）。

## 5. 能力汇总表

| 类别 | 能力 | 模块数 | 危害 |
|---|---|---|---|
| 窃密 | Telegram tdata 批量窃取 | 3 | 🔴 |
| 窃密 | 剪贴板币种地址劫持 | 1 + 6 | 🔴 |
| 窃密 | 键盘记录 | 2 | 🟠 |
| 窃密 | MFT 全盘检索 | 3 | 🟠 |
| 窃密 | 浏览器数据 | 2(清理) | 🔴 |
| 控制 | 远程 Shell | 2 | 🟠 |
| 控制 | 截屏 + 远程键鼠 | 6 | 🟠 |
| 控制 | 文件管理 | 1 | 🟡 |
| 控制 | 进程管理 | 1 | 🟡 |
| 网络 | TCP-over-WS 隧道 | 3 | 🟠 |
| 网络 | SOCKS5 代理 | 3 | 🟠 |
| 网络 | 内网探测 | 7 | 🟠 |
| 网络 | 端口转发 | 2 | 🟡 |
| 对抗 | PE 插件热加载 | 5 | 🟠 |
| 对抗 | 字节码 VM | 4 | 🟠 |
| 对抗 | 痕迹清理 | 3 | 🟠 |
| 对抗 | 崩溃恢复 | 1 | 🟡 |

## 6. 一句话概括

**这不是"远控木马"，而是一套完整的账号盗窃流水线：**
MFT 扫盘找目标 → 批量打包 tdata → 顺路劫持钱包地址 → 清理痕迹 → 通过隧道外传 →
用插件和 VM 按需扩展能力。

**受害者画像**：手里有多个 Telegram 账号、会用加密货币的人 ——
也就是买卖账号的圈子。攻击者本身就在这个圈子里，用行业术语伪装，精准投毒。
