Claude Codeのサンドボックス内で書き込みがOperation not permittedになったとき、allowWriteを足しても直らないことがあります。DevelopersIOのAWS SSO検証（2026-12-06公開）によると、原因は管理設定側のEdit(///.aws/)拒否。allowとdenyが同じパスを指すと拒否が勝ち、その優先順はドキュメントに書かれていないそうです。

「広めに拒否して、必要な分をallowで戻す」という書き方が、ここでは成立しない。拒否をフォルダからファイル単位へ狭めるのが報告されている直し方で、これは最初からそう書いておけば防げる衝突だと思います。

切り分けの手順をブログに整理しました。

https://www.tentspace.net/blog/claude-code-sandbox-allow-deny
