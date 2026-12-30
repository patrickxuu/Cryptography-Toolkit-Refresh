# Cryptography Toolkit Refresh

Cryptography Toolkit Refresh 是一款面向密码学学习的 Windows 桌面应用，使用 C#、.NET 8 和 WinUI 3 开发。它把概念讲解和交互演示放在同一个界面中，适合用示例数据观察算法步骤和计算结果。它不是生产级加密库。

## 主要内容

| 主题 | 内容 |
| --- | --- |
| 数学基础 | 基础数论、有限域、原根、二次剩余、素性测试和随机数生成 |
| 对称密码 | 移位密码、替换密码、仿射密码、基于移位寄存器的流密码，以及 AES 的内部结构和解密演示 |
| 公钥密码 | RSA、Diffie–Hellman 密钥交换、ElGamal、Rabin，以及椭圆曲线群运算和 ECDH |
| 数字签名 | RSA 签名、ElGamal 签名、DSA 和 ECDSA |
| 辅助功能 | 组件导航、AI 搜索和双因素认证相关页面 |

## 本地运行

1. 在 Windows 上安装 Visual Studio 2022、.NET 8 SDK，以及 Visual Studio Installer 中的 WinUI / Windows 应用开发组件（含 MSIX 工具）。
2. 打开 [`Cryptography-Toolkit.sln`](Cryptography-Toolkit.sln)，等待 NuGet 包还原。
3. 选择与设备匹配的平台（`x86`、`x64` 或 `ARM64`）。普通 64 位 Intel / AMD 电脑可选 `x64`。
4. 选择 `Cryptography-Toolkit (Package)` 或 `Cryptography-Toolkit (Unpackaged)` 启动配置，按 **F5** 运行。若 MSIX 部署受阻，可先尝试未打包配置。

项目目标框架为 `net8.0-windows10.0.19041.0`，清单声明的最低 Windows 版本为 `10.0.17763.0`。项目当前引用 Windows App SDK 1.8 实验版，构建与部署时请以项目文件中的实际依赖版本为准。

## AI 搜索

AI 搜索是可选功能。需要使用时，在应用设置中启用 AI 集成，并在 **DeepSeek Open Platform** 配置自己的 DeepSeek API 密钥。请勿提交 API 密钥，也不要在搜索中输入密码、私钥或其他敏感信息。

## 项目结构

| 路径 | 用途 |
| --- | --- |
| [`Cryptography-Toolkit.sln`](Cryptography-Toolkit.sln) | Visual Studio 解决方案 |
| [`Cryptography-Toolkit/Pages/`](Cryptography-Toolkit/Pages/) | XAML 页面及其交互逻辑 |
| [`Cryptography-Toolkit/Components/`](Cryptography-Toolkit/Components/) | 算法演示组件和页面导航 |
| [`Cryptography-Toolkit/Helpers/`](Cryptography-Toolkit/Helpers/) | 通用计算、AI 接入及版本等辅助代码 |
| [`Cryptography-Toolkit/Assets/`](Cryptography-Toolkit/Assets/) | 图片、应用图标及 AI 提示词资源 |

> 请使用测试数据学习和演示。不要用本项目的教学实现保护真实数据；生产环境应选用经过审查的标准密码库。
