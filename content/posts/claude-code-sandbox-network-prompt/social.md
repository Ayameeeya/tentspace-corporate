許可を聞かれたときには、もう失敗しています。

Claude Code 2.1.349でサンドボックスの通信確認が変わりました。許可していないサイトへのコマンドはその場で失敗し、確認カードはターンが終わってから出ます。Ctrl+X Oでそのセッションだけ、Ctrl+X Yで常時許可。許可すれば再試行されます。

「実行前に止めて聞く」から「先に失敗して後から聞く」への転換で、無人運用では確認待ちで固まる経路が消える代わりに、失敗が先へ走るようになります。再試行の回数やリダイレクト時の扱いはchangelogに記載がなく、未検証の点も含めて整理しました。

https://www.tentspace.net/blog/claude-code-sandbox-network-prompt?utm_source=threads&utm_medium=social&utm_campaign=blog_2026w51_sandbox_network_prompt
