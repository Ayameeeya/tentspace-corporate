Google Workspaceを触るAIエージェント、2027年2月1日から「どの経路を通るか」が規約の条件になります。

Workspace AI Tools Addendum（11-24公開・12-21改訂）は、Workspaceデータへ触れるエージェントのツールにGoogleのMCPサーバー経由を要求。REST直叩きの経路は遮断ではなく、無償Standard Tierへのクォータ降格で効いてきます。エラーが出ないまま割り当てだけ変わる形。

第三者検証の実測では、同じ作業（DriveへSheetsとSlides作成）でも許可プロンプトがClaudeのコネクター5〜6回に対しgwscliは9〜10回。公式経路の中でも、無人運用の止まりやすさは入口で分かれます。

降格後のStandard Tierの具体的な割り当てと、例外認定（管理者認定・外部OAuth同意画面なしのプロジェクト限定）の設定手順は未確認のままです。

https://www.tentspace.net/blog/workspace-ai-tools-addendum
