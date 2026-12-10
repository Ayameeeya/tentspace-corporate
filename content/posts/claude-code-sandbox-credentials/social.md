Claude Code 2.1.341で、サンドボックス内のコマンドが保存済みのSSH・クラウドのログイン情報を既定で読まなくなりました。これまでは「読める」が既定で、隠すほうが追加設定。それが裏返った形です。

戻し方は2段で、allowReadで1つずつ申告するか、credentials.presetを"none"にして全部戻すか。私は前者に寄せます。presetで全戻しすると、壁の内側に何があるかを数える機会ごと失うので。

管理設定側の「設定を1つ書くとサンドボックスが切れる」罠も含めて、ブログに整理しました。

https://www.tentspace.net/blog/claude-code-sandbox-credentials
