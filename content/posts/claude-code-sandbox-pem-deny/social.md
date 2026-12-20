Claude Codeのサンドボックスで、秘密鍵を守るつもりの`Read(//**/*.pem)`拒否を足したら、curl・git・AWS CLIが全部証明書検証エラーになった——という第三者検証がDevelopersIOで報告されています（2026-12-16公開）。

.pemは秘密鍵の専用拡張子ではなく、/etc/ssl/cert.pemのような公開のルートCA束も同じ拡張子。拡張子で広く止めると、秘密と一緒に公開インフラまで巻き込みます。しかもエラーの顔は権限拒否ではなくTLS失敗。

直し方は拒否を消すことではなく、CA束だけをファイル単位でallowReadへ戻すこと。切り分けの順番をブログに整理しました。

https://www.tentspace.net/blog/claude-code-sandbox-pem-deny
