そのonFailure、止めるために書きましたか。通すために書きましたか。

Claude Code 2.1.353で、mcp_toolフック（検査をMCPサーバーのツールに載せる型）の既定が変わりました。サーバーの接続・セッションが失われると、フックが守っていた操作は一部のケースでブロックされます。通すには "onFailure": "continue" の明示が必要です。

2.1.295では「通す」が既定で、止める側が onFailure: "block" のオプトイン。今回は「止める」が既定で、通す側がオプトアウト。同じ設定キーの意味が1年で裏返りました。

continueを付けるのは記録・通知系のフックだけにして、公開や削除を守る強制系は既定のまま止める側に置く——という線引きで整理しています。「in some cases」の条件は記載がなく未検証です。

https://www.tentspace.net/blog/claude-code-mcp-tool-hook-onfailure?utm_source=threads&utm_medium=social&utm_campaign=blog_2026w51_mcp_tool_hook_onfailure
