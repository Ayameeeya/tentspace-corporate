Claude Codeを複数の組織で使い分けるCLAUDE_CONFIG_DIR、分かれるのはログインだけだと思っていませんか。

実際に2組織を並行運用した第三者検証（DevelopersIO・12-14公開）によると、資格情報・管理設定・同期スキル・MCP登録・プラグインまでフォルダ単位で分かれます。MCPは新フォルダで登録し直し。

さらに同日公開の2.1.347で、CLAUDE_CONFIG_DIR設定時は~/.claudeの指示書が読み込まれなくなる破壊的変更が入りました。維持するには@importの明示が必要。どの外れ方もエラーが出ません。

分ける前に数えるチェックリストをブログに整理しました。

https://www.tentspace.net/blog/claude-code-config-dir
