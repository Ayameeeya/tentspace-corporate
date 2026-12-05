D1の読み取り課金、LIMITを付けても減りません。

課金されるのは「返した行数」ではなく「スキャンした行数」。LIMIT 10でも、ORDER BYにインデックスがなければ全行読んでからの10行です。SELECTの列を絞っても1行は1行。

減らす順番は、meta.rows_readで測る→EXPLAIN QUERY PLANでSCANを見つける→インデックス→クエリ書き換え。手順をブログにまとめました。

https://www.tentspace.net/blog/cloudflare-d1-rows-read