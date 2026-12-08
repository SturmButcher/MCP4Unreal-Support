# MCP4Unreal サポート

MCP4Unreal の公式公開サポートリポジトリです。

**言語：** [English](README.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Polski](README.pl.md) · [Português (Brasil)](README.pt-BR.md) · [Русский](README.ru.md) · [Türkçe](README.tr.md) · [简体中文](README.zh-Hans.md)

サポート対象：Windows x64 上の Unreal Engine 5.8 向け MCP4Unreal 1.0.1、エディタのみ。他のエンジンバージョン、他のプラットフォーム、パッケージ化されたゲームはサポート対象外です。

## ドキュメント

このリポジトリにはガイドは置かれていません。ドキュメントはプラグインに同梱されており、`Docs` フォルダにあります：`Engine\Plugins\Marketplace\<MCP4Unreal>\Docs` （Fab）/ `<Project>\Plugins\MCP4Unreal\Docs`。

- `INSTALLATION.md`：要件、プラグインのインストールと有効化、エディタのエンドポイント、STDIO ブリッジ、セットアップの確認、アップグレードとアンインストール。
- `QUICK_START.md`：最初の呼び出し：ヘルスチェック、ツールとアクターの一覧表示、変更のプレビュー、デモワークフローの実行。
- `CLIENT_SETUP.md`：Streamable HTTP または STDIO での MCP クライアントの接続、認証トークン、クライアントのテンプレート、確認方法、よくある接続失敗。
- `COMPATIBILITY.md`：サポート対象のエンジンとプラットフォーム、対象となるトランスポートとクライアント、オプションモジュールに関する注記。
- `LIMITATIONS.md`：1.0.1 リリースが対象としない範囲と、各ツール領域の範囲。
- `SECURITY.md`：プラグインのセキュリティガイド：認証トークン、ループバックのみの既定値、レート制限、Python の実行、確認ゲート、サポートレポートのプライバシー。
- `TROUBLESHOOTING.md`：よくある症状と原因・対処、およびサポートバンドルのエクスポート方法。
- `EXAMPLES.md`：プラグインに付属するツールを使った実例。

## Issue を作成する前に

1. MCP4Unreal と Unreal Engine のバージョンを確認してください。
2. 既存の Issue を検索し、できるだけ少ない手順で問題を再現してください。
3. [バグ報告](../../issues/new?template=bug_report.yml&language=%E6%97%A5%E6%9C%AC%E8%AA%9E)または[機能リクエスト](../../issues/new?template=feature_request.yml&language=%E6%97%A5%E6%9C%AC%E8%AA%9E)フォームを使用してください。
4. 日本語で投稿できます。英語への翻訳は不要です。

Unreal Editor では、**Open GitHub Issue** アクション（Editor Preferences の MCP4Unreal、MCP Health のクイックアクション、クラッシュ後に表示されるダイアログ）で確認すると、ブラウザでバグ報告フォームが開きます。言語、MCP4Unreal のバージョン、Unreal Engine のバージョン、Windows のバージョン、概要が自動入力されます。これらの欄を確認し、残りを追記してください。自動的に送信されるものはありません。

## 記載する情報

- MCP4Unreal のバージョンと Unreal Engine のバージョン／ビルド。
- Windows のバージョン、使用している MCP クライアント、接続方式（Streamable HTTP または STDIO）。
- 分かる場合は正確なツール名。
- 明確な再現手順、期待した結果、実際の結果。
- 失敗した呼び出しが `possibly_applied` を報告したかどうか。
- ツールの応答に含まれるエラーコードとメッセージ、および送信したリクエストのパラメーター(事前にトークン、非公開のパス、非公開の名前を削除してください)。
- 応答に `truncated` または拒否が含まれていたかどうか。
- 必要な場合のみ、機密情報を除いた短いログ。
- 任意：サニタイズ済みのローカルサポートバンドル。MCP クライアントで `diagnostics.preview_support_bundle` を実行して結果を確認し、その後 `diagnostics.export_support_bundle {"confirm_mutation": true}` を実行してください。zip はプロジェクトの `Saved/MCP4Unreal/SupportBundles` に書き出されます。確認済みのバンドルを添付する場合は、その `bundle_id` を記載してください。

## データの保護

認証トークン、非公開プロンプト、未公開プロジェクト情報、認証情報、非公開エンドポイント、絶対パス、ミニダンプ、未確認のサポートバンドルを公開しないでください。MCP4Unreal が Issue を自動作成したり、バンドルを自動アップロードしたりしてはいけません。送信前に自動入力された文章と添付ファイルを確認してください。

脆弱性は公開 Issue ではなく [SECURITY.md](SECURITY.md) に従って報告してください。
