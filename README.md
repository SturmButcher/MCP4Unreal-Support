# MCP4Unreal Support

Official public support repository for MCP4Unreal.

**Languages:** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

Supported: MCP4Unreal 1.0.1 for Unreal Engine 5.8 on Windows x64, editor only. Other engine versions, other platforms, and packaged games are not supported.

## Documentation

This repository does not host the guides. The documentation comes inside the plugin, in its `Docs` folder: `Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` (Fab) / `<Project>\Plugins\MCP4Unreal\Docs`.

- `INSTALLATION.md`: requirements, installing and enabling the plugin, the editor endpoint, the STDIO bridge, verifying the setup, upgrading, and uninstalling.
- `QUICK_START.md`: your first calls: a health check, listing tools and actors, previewing a change, and running a demo workflow.
- `CLIENT_SETUP.md`: connecting an MCP client over Streamable HTTP or STDIO, the auth token, client templates, verification, and common connection failures.
- `COMPATIBILITY.md`: the supported engine and platform, the transports and clients that are covered, and notes on optional modules.
- `LIMITATIONS.md`: what the 1.0.1 release does not cover, and the scope of each tool area.
- `SECURITY.md`: the plugin's security guide: the auth token, the loopback-only default, rate limits, Python execution, confirmation gates, and support-report privacy.
- `TROUBLESHOOTING.md`: common symptoms mapped to causes and fixes, and how to export a support bundle.
- `EXAMPLES.md`: worked examples that use the tools shipped with the plugin.

## Before opening an issue

1. Confirm the MCP4Unreal and Unreal Engine versions.
2. Search existing issues and reproduce the problem with the smallest practical project or steps.
3. Use the [bug report](../../issues/new?template=bug_report.yml&language=English) or [feature request](../../issues/new?template=feature_request.yml&language=English) form.
4. Write in any language listed above. You do not need to translate your report into English.

In Unreal Editor, the **Open GitHub Issue** action (in Editor Preferences under MCP4Unreal, in the MCP Health quick actions, and in the dialog shown after a crash) opens the bug report form in your browser once you confirm. It prefills the language, MCP4Unreal version, Unreal Engine version, Windows version, and a summary. Check those fields and add the rest. Nothing is submitted automatically.

## Include

- MCP4Unreal version and Unreal Engine version/build.
- Windows version, the MCP client you use, and the connection mode (Streamable HTTP or STDIO).
- The exact tool name, when you know it.
- Clear reproduction steps, expected behavior, and actual behavior.
- Whether a failed call reported `possibly_applied`.
- The error code and message from the tool answer, and the request parameters you sent (remove tokens, private paths, and private names first).
- Whether the answer carried `truncated` or a refusal.
- A short, redacted log excerpt only when it is relevant.
- Optional: a sanitized local support bundle. In your MCP client, run `diagnostics.preview_support_bundle` and review the result, then run `diagnostics.export_support_bundle {"confirm_mutation": true}`. The zip is written to `Saved/MCP4Unreal/SupportBundles` in your project. If you attach a reviewed bundle, give its `bundle_id`.

## Protect your data

Never publish authentication tokens, private prompts, unreleased project details, credentials, private endpoints, absolute project paths, minidumps, or an unreviewed support bundle. MCP4Unreal must never create a GitHub issue or upload a bundle automatically. Review all prefilled text and attachments before submitting.

For a security vulnerability, follow [SECURITY.md](SECURITY.md) instead of opening a public issue.
