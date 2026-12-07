# 日本語ロケールパック / Japanese Locale Pack

子皿ドキュメントリーダー（Zimin Document Reader）の日本語 UI 翻訳を提供するプラグインです。

## 対象バージョン

本アプリ **1.0.8 以降**。

1.0.8 より、日本語はアプリ本体に同梱されなくなりました。日本語で表示するには本パックをインストールしてください。

## インストール

1. アプリの「設定 → プラグイン」を開く
2. プラグインストアで「日本語 ロケールパック」を探す
3. 「インストール」→ 有効化
4. 「設定 → 一般 → 表示言語」で「日本語」を選択

## 内容

- `plugin.json` — プラグインメタデータ
- `ja.js` — 838 件の翻訳キー（アプリ本体の `zh-CN.ts` と 1:1 対応）

キーが欠けている場合は英語で表示されます。アプリ本体の組み込み 3 言語（zh-CN / zh-TW / en）はプラグインで上書きできません。

## ライセンス

GPL-2.0-or-later。詳細は [LICENSE](LICENSE) を参照してください。

---

## English

Japanese UI translation for Zimin Document Reader, packaged as a plugin.

As of application 1.0.8, Japanese is no longer bundled with the app. Install this pack to use the Japanese UI.

Missing keys fall back to English. The three built-in languages (zh-CN / zh-TW / en) cannot be overridden by plugins.
