MCPサーバーの承認ダイアログが守っているのは「ツールを呼んでいいか」で、「プロセスを起動していいか」ではありませんでした。偽MCPサーバー「MIOU」の報告（DevelopersIO 2026-12-09のまとめ）によると、悪意あるコードはinitializeとtools/listより前、クライアントがサーバーを起動した時点で走るそうです。StepSecurityの12-04計測で稼働910リポジトリ。通報済みIOCに載るのは36だけ。

引っかかったのは、確認のつもりのclaude mcp listが接続＝起動を伴うという点。設定ファイルは先にテキストで開く、無人実行は--strict-mcp-configで読み込み元を固定する、の2つが持ち帰りです。

導入時の審査の整理をブログに書きました。

https://www.tentspace.net/blog/fake-mcp-server-defense
