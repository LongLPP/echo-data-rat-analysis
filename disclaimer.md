# 免责声明 / Disclaimer

## 中文

本仓库内容基于对一份真实恶意软件样本的**防御性安全研究**，包括静态逆向工程与在完全隔离的
虚拟机环境中进行的动态行为观察。

**允许的用途：**

- 威胁情报分析与共享
- 恶意软件检测规则开发（YARA、Sigma、IDS 规则、EDR 行为特征）
- 安全产品测试与红蓝对抗中的防守方验证
- 学术研究与安全教育培训

**禁止的用途：**

- 任何形式的未授权访问、入侵、数据窃取
- 重建、复刻、改造本样本以实现相同或类似功能
- 将其用于攻击、诈骗、非法监控
- 任何违反当地法律法规的行为

**本仓库不提供任何可直接执行攻击的代码或工具。** 文中出现的代码片段（如有）均为分析演示或
检测逻辑，不可用于入侵。

作者不对任何滥用行为承担责任。使用者须自行确认其行为符合所在司法辖区的法律。

## English

This repository documents **defensive security research** on a real malware sample, based on
static reverse engineering and dynamic observation in a fully isolated virtual machine.

Permitted: threat intelligence, detection engineering, defensive validation, academic study.
Prohibited: unauthorized access, malware reconstruction, or any offensive use.

No offensive tooling or weaponized code is provided. Use is at your own risk and must comply
with applicable law.

## 关于样本本身

本仓库**不托管**样本二进制。若你需要样本用于检测规则验证，请通过正规威胁情报渠道获取，
并在隔离环境中处理。
