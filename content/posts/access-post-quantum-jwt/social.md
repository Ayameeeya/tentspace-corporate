Cloudflare AccessのJWT署名に、ポスト量子が来ました。

12-30のchangelogで、オリジンへ渡すJWTをML-DSA-44で署名できるように（beta・Accessアプリ単位のオプトイン）。NISTのポスト量子署名標準で、署名サイズは2,420バイト。ES256の64バイトと並べると約38倍です。

切り替えるスイッチはCloudflare側にあります。でも、そのJWTを検証するのは自分のオリジン。手元の検証ライブラリがML-DSA-44を読めるかを数えるのが先で、私はまだ有効化しません。

古典署名との併用か置き換えか、オリジン側に何が要るか、GA時期。この3つはchangelogにまだ書かれていません。

https://developers.cloudflare.com/changelog/post/2026-12-30-access-post-quantum-jwt-signing/

整理はこちら。
https://www.tentspace.net/blog/access-post-quantum-jwt
