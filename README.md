# Echo Data RAT — 架构与行为分析

> 一份纯防御视角的恶意软件分析档案。样本来自 Telegram 陌生人投递的「Echo Data 成品号商城」安装包。

[![Type](https://img.shields.io/badge/type-analysis-blue)]()
[![Family](https://img.shields.io/badge/family-Rust%20RAT-red)]()
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)]()
[![License](https://img.shields.io/badge/license-CC%20BY--NC%204.0-green)]()

## 这是什么

2026 年 12 月，一个以「成品号商城」为名的安装包在 Telegram 上流传。它不含任何商城功能，
实际是一个用 Rust 编写的全功能远程控制框架，专门用于批量窃取 Telegram 账号数据（`tdata`）、
劫持剪贴板中的加密货币地址。

本仓库记录对该样本的**静态逆向 + 动态沙箱验证**结果，输出：

- 七层加载链的完整还原
- 软件的 crate / module 架构（自研，非开源项目二开）
- 通信与隧道设计（含实测抓到的 C2 基础设施）
- 能力矩阵与运行期行为时间线
- 检测方法、IOC 清单、防御与处置建议

## 不属于什么

本仓库**不包含**：

- 样本二进制文件（沙箱里都不外传，何况公开仓库）
- 任何可直接编译运行的攻击代码
- 任何可用于实际入侵的操作步骤

所有内容均为分析结论与检测方法，供安全防御、威胁情报、事件响应使用。

## 目录

| 文档 | 内容 |
|---|---|
| [docs/01-sample-overview.md](docs/01-sample-overview.md) | 样本来源、加载链七层还原、哈希 |
| [docs/02-architecture.md](docs/02-architecture.md) | crate 分层、模块职责、依赖解剖 |
| [docs/03-network-design.md](docs/03-network-design.md) | C2 寻址、隧道协议、传输栈设计 |
| [docs/04-capabilities.md](docs/04-capabilities.md) | 按模块梳理的能力矩阵 |
| [docs/05-runtime-behavior.md](docs/05-runtime-behavior.md) | 隔离环境实测的行为时间线 |
| [docs/06-infrastructure.md](docs/06-infrastructure.md) | 域名链、IP、证书、注册信息画像 |
| [docs/07-detection.md](docs/07-detection.md) | 主机侧/网络侧检测与狩猎方法 |
| [docs/08-iocs.md](docs/08-iocs.md) | IOC 清单（域名/IP/证书/文件指纹） |
| [docs/09-attribution.md](docs/09-attribution.md) | 代码来源判定：为何是自研而非二开 |
| [docs/10-defensive-notes.md](docs/10-defensive-notes.md) | 处置建议与加固 |

## 关键结论速览

1. **七层加载链**：Inno Setup → 改造版 `py.exe`（盗用 Oracle 签名）→ VMProtect 加密 DLL →
   PNG 图片尾部隐写载荷 → RC4 → LZNT1 → 内嵌 Rust PE。
2. **完全自研**：第三方 crate 仅 3 个（`ahash` / `hashbrown` / `miniz_oxide`），
   自写了 JSON、JPEG 编码、WebSocket 帧、HTTP 客户端、SChannel TLS 绑定、DoH、SOCKS5、zip、
   正则引擎、字节码虚拟机、六种加密货币地址编解码。
3. **定向窃号**：`domain/telegram/src/batch/{scanner,catalog,packer}.rs` 三件套专门做
   「扫描 tdata → 编目 → 打包上传」，是「成品号」生产线的作业工具，不是通用远控。
4. **C2 基础设施**：`jh.iixjed.com` 两级 CNAME 隐藏，A 记录跨云跨洲轮换；
   域名注册到投递仅 13 天；证书现签。
5. **抗封锁设计**：DoH 多供应商冗余、TCP-over-WebSocket 隧道、SOCKS5、DoH 失败自动降级。

## 免责声明

见 [disclaimer.md](disclaimer.md)。**本仓库仅供防御目的使用。**

## 数据

`data/` 目录存放可机读的结构化结果（模块清单 JSON、IOC JSON），供自动化检测流水线直接引用。

## 引用

如果你在自己的报告中引用本分析：

```
Echo Data RAT Analysis (2026-12), GitHub: <your-repo>
```
