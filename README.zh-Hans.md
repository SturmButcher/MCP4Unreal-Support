# MCP4Unreal 支持

这是 MCP4Unreal 的官方公开支持仓库。

**语言：** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

支持范围：适用于 Windows x64 上 Unreal Engine 5.8 的 MCP4Unreal 1.0.1，仅限编辑器。其他引擎版本、其他平台和打包后的游戏不受支持。

## 文档

本仓库不托管使用指南。文档随插件一同提供，位于插件的 `Docs` 文件夹中：`Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`。

- `INSTALLATION.md`：要求、插件的安装与启用、编辑器端点、STDIO 桥接、验证设置、升级与卸载。
- `QUICK_START.md`：最初的几次调用：健康检查、列出工具和 Actor、预览更改、运行演示工作流。
- `CLIENT_SETUP.md`：通过 Streamable HTTP 或 STDIO 连接 MCP 客户端、身份验证令牌、客户端模板、验证方法和常见连接故障。
- `COMPATIBILITY.md`：受支持的引擎和平台、已覆盖的传输方式和客户端，以及可选模块的说明。
- `LIMITATIONS.md`：1.0.1 版本不涵盖的内容，以及每个工具领域的范围。
- `SECURITY.md`：插件的安全指南：身份验证令牌、默认仅限环回、速率限制、Python 执行、确认闸门和支持报告的隐私。
- `TROUBLESHOOTING.md`：常见症状及其原因和解决办法，以及如何导出支持包。
- `EXAMPLES.md`：使用插件随附工具的完整示例。

## 创建 Issue 之前

1. 确认 MCP4Unreal 和 Unreal Engine 版本。
2. 搜索现有 Issue，并尽量用最少步骤复现问题。
3. 使用[错误报告](../../issues/new?template=bug_report.yml&language=%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)或[功能请求](../../issues/new?template=feature_request.yml&language=%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87)表单。
4. 可以使用简体中文，无需翻译成英文。

在 Unreal Editor 中，**打开 GitHub Issue** 操作（位于编辑器首选项的 MCP4Unreal 下、MCP 运行状况快捷操作中，以及崩溃后显示的对话框中）会在您确认后于浏览器中打开错误报告表单。它会预填语言、MCP4Unreal 版本、Unreal Engine 版本、Windows 版本和摘要。请检查这些字段并补充其余内容。不会自动提交任何内容。

## 应包含的信息

- MCP4Unreal 版本，以及 Unreal Engine 版本/构建。
- Windows 版本、您使用的 MCP 客户端，以及连接方式（Streamable HTTP 或 STDIO）。
- 如果知道，请提供确切的工具名称。
- 清晰的复现步骤、预期结果和实际结果。
- 失败的调用是否报告了 `possibly_applied`。
- 工具响应中的错误代码和消息,以及你发送的请求参数(请先删除令牌、私有路径和私有名称)。
- 响应中是否带有 `truncated` 或拒绝。
- 仅在必要时附上已删除敏感信息的简短日志片段。
- 可选：经过清理的本地支持包。在您的 MCP 客户端中运行 `diagnostics.preview_support_bundle` 并检查结果，然后运行 `diagnostics.export_support_bundle {"confirm_mutation": true}`。zip 文件会写入项目中的 `Saved/MCP4Unreal/SupportBundles`。如果您附上已审查的支持包，请给出其 `bundle_id`。

## 保护数据

请勿公开身份验证令牌、私人提示词、未发布项目详情、凭据、私人端点、绝对路径、内存转储或未经审查的支持包。MCP4Unreal 不得自动创建 GitHub Issue 或自动上传支持包。提交前请检查所有预填文本和附件。

安全漏洞请按照 [SECURITY.md](SECURITY.md) 私下报告，不要创建公开 Issue。
