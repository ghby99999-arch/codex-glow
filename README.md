# Codex Glow

Codex Glow 是面向 Codex / ChatGPT Desktop 的主题、桌宠与聊天空白区装饰控制器。它通过本机 CDP 注入实现，不修改 `app.asar`、应用签名或二进制文件。

## 下载安装

当前版本：`v5.2.2`

- [下载 Codex-Glow-v5.2.2.skill](Codex-Glow-v5.2.2.skill)
- SHA-256：`3a55d55178a5e73598ac3d5813db442ac3de332175349f7b29e3cc21fabcec49`

可以把 `.skill` 文件交给 Codex 安装。需要手动安装时，先解压该文件：

macOS：

```bash
HEIGE_SKIP_APPLY=1 ./heige-codex-skin-studio/scripts/install.command
```

Windows PowerShell：

```powershell
& ".\heige-codex-skin-studio\scripts\install.ps1" -SkipApply
```

Windows 用户也可以双击解压目录中的 `scripts\install.bat`。

## 功能

- 一键切换内置主题，并同步深色/浅色外观。
- 主题对应的聊天空白区装饰，自动避开标题栏、消息、代码、输入框、滚动条和窗口边缘。
- 自定义图片主题，自动压缩、取色并保持文字清晰。
- 统一主题与桌宠控制入口。
- 9 个内置桌宠均显示独立彩色徽标，不再出现黑色空白预览框。
- 上传图片授权在渲染器受限时自动走本机控制器通道。
- macOS 与 Windows 安装入口。
- 「皮肤常驻」由用户在顶部菜单显式控制；关闭后下次启动恢复原生界面。

## 价格

- 内置主题免费。
- 上传自己的照片制作主题：一次性 ¥9.9 永久解锁。
- 激活与支持：管理员微信 `ghnnnnnn`。

## 验证范围

- macOS 已完成真实 Codex Desktop 现场验收。
- 完整 Node 自动化测试与发布包边界测试通过。
- Windows PowerShell 5.1 / PowerShell 7 自动化入口已提供；Microsoft Store / MSIX 真机路径仍待补充验收，不宣称已完成 Windows 实机验证。

## 安全说明

- CDP 仅监听 `127.0.0.1`。
- 不修改 Codex / ChatGPT Desktop 的安装包、签名或二进制文件。
- 完整恢复会关闭常驻控制器并恢复原生界面。

## 许可与素材

软件代码使用 [MIT License](LICENSE)。MIT 许可不自动覆盖图片、人物、角色设计、截图或商标。部分预设涉及第三方名称或视觉素材，公开再分发存在已记录的来源与授权风险；请在继续复制或分发前阅读 [NOTICE](NOTICE) 和 [ASSET_PROVENANCE.md](ASSET_PROVENANCE.md)。

本项目是非官方项目，与 OpenAI 及相关第三方权利人不存在隶属、认可或背书关系。
