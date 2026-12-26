# Gaussian AI 助手

Windows 桌面端的 Gaussian 计算工作流助手。可整理研究背景、结合分子结构拟定方案、逐项核对参数，跟踪本机及 Linux 服务器作业。

[下载最新版本](https://github.com/Saikoww/GaussianAI/releases/latest) · [全部版本](https://github.com/Saikoww/GaussianAI/releases)

## 选择下载 · Windows x64

首次使用任选一种完整版即可。旧用户建议直接在软件里检查更新。

| 适用情况 | v1.2.1 下载 | 使用方法 |
| --- | --- | --- |
| 想解压即用 | [免安装版 Portable](https://github.com/Saikoww/GaussianAI/releases/download/v1.2.1/GaussianAI-Portable-Win64-v1.2.1.zip) | 完整解压到可写目录，双击 GaussianAI.exe |
| 想用安装向导 | [安装版 Setup](https://github.com/Saikoww/GaussianAI/releases/download/v1.2.1/GaussianAI-Setup-v1.2.1.exe) | 双击 EXE，按提示安装 |
| 已有旧版，需要离线升级 | [更新包 Update](https://github.com/Saikoww/GaussianAI/releases/download/v1.2.1/GaussianAI-Update-v1.2.1.zip) | 解压后运行更新.cmd，选择原程序目录 |

普通用户无需另下 .sig 签名文件。GitHub 自动生成的 Source code 压缩包只含本仓库的发行说明，无法启动助手。

## 安装与更新

- **系统要求**　Windows 10/11 x64、Edge WebView2 运行时及 .NET Framework 4.7.2 或更高版本。安装文件未使用 Windows Authenticode 签名。
- **免安装版**　程序自带 Python 环境。计算记录和配置保存在解压目录内的 data 文件夹。删除目录前先备份 data，分享时请转发原始 ZIP。
- **原免安装版**　等任务完成，退出系统托盘里的助手及网页后台，备份 data。单独解压 Update ZIP，双击更新.cmd 选择包含启动.cmd 的原目录。原有记录继续留在该目录。
- **v1.2.0 起**　用 GaussianAI.exe 打开软件，进入「执行设置」底部检查更新。保存工作后点击「下载并安装」。签名验证通过后备份数据，更新兼容版本并重启。大版本请以发行说明为准。
- **数据**　安装版保存在 %LOCALAPPDATA%\GaussianAI\data，卸载时保留。若从免安装版迁移，先关闭双方后台，将旧 data 完整复制到空的目标目录，勿覆盖另一份记录。临时密码需重填。备份包含私人数据，请勿转发。

## 使用须知

水分子演练使用模拟结果。正式计算需用户自行准备有授权的 Gaussian 和运行环境。AI 功能需另行配置模型接口，相关分子及研究信息会发送给所选服务商，可能产生费用。请核查计算方法、输入文件和科学结论。

本仓库用于发行说明与下载，不提交开发源码树。发行包中包含可读的程序代码。每个发行附件附有同名 .sig 文件，供 Ed25519 验签。

## English

Gaussian AI Assistant for Windows x64 helps plan, review and track Gaussian workflows. Choose the Portable ZIP for a standalone copy or the Setup EXE for installation. Use the Update ZIP only for upgrades. Gaussian and AI service credentials are not included. Review all AI recommendations before use.

Ed25519 public key (Base64)

    sRDB/bEhck0W85T8Cac68Xkl+ukCaDar67WfdgYnqw0=
