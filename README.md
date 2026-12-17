# PowerShellドキュメント

会社のWindows PCでPowerShellを書く人のための実践ドキュメントです。
Microsoft Copilotに作らせたスクリプトを、自分で読んで直せるようになるための情報をまとめています。

公開サイト: https://powershell.kawax.biz/

## 構成

- ルート直下: Copilot前提のページ（頼み方、生成コードの読み方、エラー対処）と、互換・移行
- `5.1/`: Windows PowerShell 5.1で自力で書くためのページ
- `7/`: PowerShell 7で自力で書くためのページ

5.1でも7でも動く書き方と、5.1から7への移行を意識して書いています。

## 開発

[Mintlify](https://mintlify.com)で構築しています。ページはMDX、設定は `docs.json` です。

```bash
mint dev        # ローカルプレビュー
mint validate   # 設定とページの検証
mint broken-links
```
