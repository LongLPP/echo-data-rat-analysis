# 09 · 代码来源判定

> 结论：**自研，非任何开源项目的二次开发。**

## 1. 证据一：依赖表异常狭窄

从二进制中穷举所有 `index.crates.io-*` 路径，得到的**全部**第三方依赖只有三个：

| crate | 版本 | 实际作用 |
|---|---|---|
| `ahash` | 0.8.12 | 快速哈希函数 |
| `hashbrown` | 0.14.5 | ahash 底层哈希表 |
| `miniz_oxide` | 0.7.4 | deflate 压缩 |

**这三者都是基础设施组件，不含任何网络、加密、GUI、系统调用逻辑。**

而下面这些"Rust 项目几乎必然会用"的库，命中数全部为 **0**：

```
tokio  async_std  smol  rayon  crossbeam  parking_lot
serde_json  syn  quote  proc_macro
rustls  openssl  tungstenite  reqwest  hyper  windows
```

一个用 Rust 写的远控，连 `tokio` 和 `serde` 都不使用 —— 这非常不正常。

## 2. 证据二：全部功能自写

工程自行实现了本可以用现成库解决的模块：

| 自研模块 | 原本可以用 |
|---|---|
| `infra/json/{parse,serialize,value}.rs` | serde_json |
| `infra/jpegenc/{dct,mod}.rs` | image / zune-jpeg |
| `ws/src/frame.rs` | tungstenite |
| `transport/http_client/{dial,pool,stream}.rs` | reqwest / hyper |
| `transport/crypto.rs` + Sspi | rustls / openssl |
| `dnsresolve/doh/{http,wire}.rs` | hickory-dns |
| `netroute/socks5/{io,protocol}.rs` | socks |
| `zip_stream.rs` / `ziparc.rs` | zip |
| `minirex.rs` | regex |
| `infra/mxvm/*` | 无对应库（自研字节码 VM） |
| `cryptoaddr/{base58,bech32,cashaddr,keccak,monero,stellar}.rs` | 各币种 SDK |

**如果是从某个项目 fork 后修改，不会把所有这些都重写一遍。**
反而，任何成熟开源 RAT（AsyncRAT、QuasarRAT、RustDesk 变种）都会大量复用现成库。

## 3. 证据三：协议常量公开检索为零

| 检索串 | grep.app 命中 |
|---|---|
| `ExtBridgeSessionInitData` | **0** |
| `VM_GAS_EXHAUSTED` | **0** |
| `tdata_unreadable` | **0** |

若为某项目的二次开发，这类独特常量必然能在上游找到。**一个都找不到。**

## 4. 证据四：编译痕迹无第三方项目目录

二进制中保留了未剥离的 panic 路径：

```
C:\Users\Administrator\.rustup\toolchains\stable-x86_64-pc-windows-msvc\...
C:\Users\Administrator\.cargo\registry\src\index.crates.io-1949cf8c6b5b557f\...
```

- 编译账户：`Administrator`（Windows）
- 工具链：`stable-x86_64-pc-windows-msvc`
- **没有任何项目名路径**（如 `rustdesk-main\`、`asyncrat-master\`）

如果是从某仓库 clone 后编译，路径里必然带着仓库目录名。这里全是
`crates\app\src\...` 这种相对 workspace 路径 —— 只有一个自己搭的工程。

## 5. 证据五：GitHub 上无同源项目

对公开仓库做对照（2026-12-14 检索）：

| 项目 | 语言 | ★ | 与样本的关系 |
|---|---|---|---|
| AsyncRAT / QuasarRAT / DcRat / XWorm / VenomRAT | C# | 1k~5k | **同类不同源**，语言都不同 |
| `SaladinoBelisario/RAT_Rust` | Rust | 42 | 同类，体量小一个数量级 |
| `gsoukupuiw/Art3misRAT` | Rust | 33 | 同上 |
| `vibheksoni/ferrox` | Rust | 41 | 只窃密，无远控 |
| `sqlerrorthing/ShadowSniff` | Rust | 88 | 只窃密，无远控 |
| `thedemons/opentele` | Python | 478 | **方向相反**（tdata 解密取证工具） |
| `ntqbit/tdesktop-decrypter` | Python | 138 | 同上 |

**没有任何一个项目同时具备**：

```
Rust + 零依赖自写全栈 + tdata 批量窃取 + 币种剪贴板劫持
+ 字节码 VM + PE 插件热加载 + DoH 抗封锁 + TCP-over-WS 隧道
+ MFT 检索 + DXGI 截屏
```

## 6. 定性

| 维度 | 判断 |
|---|---|
| 工程水平 | **团队级**（95 模块、Ddd 分层、命名统一、7 crate workspace） |
| 投入估计 | 3~6 万行代码，月级人力 |
| 设计取向 | **刻意零依赖**（缩体积 + 规避依赖相似度查杀） |
| 业务定位 | **"成品号"生产线的作业工具**（`telegram/batch/*` 专做扫盘→编目→打包） |
| 性质 | 私有商业化框架，与号商业务闭环 |

## 7. 局限

- 只能证明"没有开源骨架"，不能排除个别标准算法（base58/keccak 等）参考过公开实现。
  标准算法不构成"二次开发"。
- grep.app 非全量索引。但结论由**依赖表 + 模块结构 + 编译路径**三条独立证据交叉支撑，
  不单靠检索。
