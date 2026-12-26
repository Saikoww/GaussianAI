# Gaussian AI 助手

Windows 桌面端的 Gaussian 计算工作流助手。可整理研究背景、结合分子结构拟定方案、逐项核对参数，跟踪本机及 Linux 服务器作业。

[下载最新版本](https://github.com/Saikoww/GaussianAI/releases/latest) · [全部版本](https://github.com/Saikoww/GaussianAI/releases)

## 安装与更新

- **首次安装**　下载 GaussianAI-Setup 开头的 EXE，在 Windows 10/11 x64 当前账户下安装。需要 Edge WebView2 运行时及 .NET Framework 4.7.2 或更高版本。安装文件未使用 Windows Authenticode 签名。
- **原免安装版**　等任务完成，退出系统托盘里的助手及网页后台，备份 data。单独解压 Update ZIP，双击更新.cmd 选择包含启动.cmd 的原目录。原有记录继续留在该目录。
- **v1.2.0 起**　用 GaussianAI.exe 打开软件，进入「执行设置」底部检查更新。保存工作后点击「下载并安装」。签名验证通过后备份数据，更新兼容版本并重启。大版本请以发行说明为准。
- **数据**　安装版保存在 %LOCALAPPDATA%\GaussianAI\data，卸载时保留。若从免安装版迁移，先关闭双方后台，将旧 data 完整复制到空的目标目录，勿覆盖另一份记录。临时密码需重填。备份包含私人数据，请勿转发。

## 使用须知

水分子演练使用模拟结果。正式计算需用户自行准备有授权的 Gaussian 和运行环境。AI 功能需另行配置模型接口，相关分子及研究信息会发送给所选服务商，可能产生费用。请核查计算方法、输入文件和科学结论。

本仓库用于发行说明与下载，不提交开发源码树。发行包中包含可读的程序代码。每个发行附件附有同名 .sig 文件，供 Ed25519 验签。

## English

Gaussian AI Assistant for Windows x64 helps plan, review and track Gaussian workflows. Get the Setup EXE for a new installation or the Update ZIP for existing portable copies. Gaussian and AI service credentials are not included. Review all AI recommendations before use.

Ed25519 public key (Base64)

    sRDB/bEhck0W85T8Cac68Xkl+ukCaDar67WfdgYnqw0=
