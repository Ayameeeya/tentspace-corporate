hooksで禁止線を引いたとき、そのhookスクリプト自体は誰が守っているのか。Claude Code 2.1.346で、auto modeがPreToolUse・PermissionRequestのhookスクリプトへのClaude自身の編集を検査するようになりました。本体は読み取り専用化、サンドボックスのbwrap・socatはPATH先頭を信用しない。3つとも同じ向きです。

追加されたのは守りというより、「ここは今まで守られていなかった」という線の明文化だと読みました。審査する側の実体はただのファイルで、被審査側の編集範囲に同居している限り、統制は「まだ書き換えられていない」状態に依存します。

書き換えられたら困る判定をどこに置くか。整理をブログに書きました。

https://www.tentspace.net/blog/claude-code-hook-tamper-check
