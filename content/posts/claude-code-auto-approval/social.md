Claude Code 2.1.345で、auto modeの自動承認の経路が2つ同時に閉じられました。サンドボックス内のBashも他のコマンドと同じ審査を通るようになり、autoAllowBashIfSandboxedは承認を出さない。skill・command・agent由来のhookが返す承認も無視されます。残るのはsettingsとplugin側だけ。

「壁の内側だから通す」は隔離と審査の取り違えだったわけで、この方向は支持です。実行物が自分で自分を承認できる構図も、ここで閉じられました。

承認の出どころの数え方をブログに整理しました。

https://www.tentspace.net/blog/claude-code-auto-approval
