# AI エージェント向けガイド（ツイッ棚）

全文読み込みを避け、触るファイルだけ開く。

## 最初に読む

| やること | 入口 |
| -------- | ---- |
| 未完了タスク・決まった範囲 | [`task.md`](./task.md) |
| 設計書（書いたら） | `docs/superpowers/specs/` |

## 制約

- X API（有料・従量課金）は呼ばない。
- 拡張から X へ自分でリクエストを送らない。X の画面が受け取ったデータを横で読むだけ（受け身の取り込み）。自動スクロール・自動クリックもしない。X の規約（スクレイピング禁止）に近づかないため。
- サーバー・データベース・ログインの仕組みを足さない。データは拡張の IndexedDB だけに置く。
- 名前・アイコンに「Twitter」単体や X のロゴを使わない（X 社が商標を保持・行使中）。説明文で「Twitter（現 X）」と書くのは可。「非公式」を明記する。
- 拡張の画面に広告を入れない（Chrome ウェブストアの規約で AdSense は拡張に使えない）。収益は寄付リンクと、将来の紹介サイトの広告。

## Git

切りの良いところで日本語メッセージを commit し `origin` へ push する。コードを変えたら、push の前に CI と同じ `npm run typecheck`・`npm run lint`・`npm test` を通す（CI は型で落ちるとテスト・ビルドまで進まないので、テストが通っても型で止まる。2026-11-24 NunuDB web で起きた）。

Windows の既定ターミナルは PowerShell。bash 形式の heredoc は使わず、1行メッセージか PowerShell here-string（`@'...'@`）/ `git commit -F` を使う。

## ドキュメント

- 完了タスク → `task.md` から削除（履歴は `git log`）
- README は起動手順のみ。製品補足が必要なら `docs/product/`
- 800 行を超えるファイルは責務単位で分割する

## 層の決まり（どこを書き換えてよいか）
- 事実（読み書きする）: task.md・AGENTS.md・docs/maintenance.md・docs/manual-test.md。済んだ節は docs/history/ へ移す（入口の task.md と AGENTS.md は 20KB まで）
- 原本（書き換えない）: docs/history/ の記録・docs/privacy.html と docs/store/（公開・申請済みの文面）
- 成果物（手で直さない。元かスクリプトを直して作り直す）: `dist/`・`.output/`・`.wxt/`・`test-results/`・`graphify-out/`（git の外）
