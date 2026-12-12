AWSのGreenlight（re:Invent 2026 preview）、前提の一言が身も蓋もなくて良いです。「プロンプトはお願いにすぎない」。

ルールを起草→有効化前に自動推論で検証→実行時はLLMを介さず決定論で評価、の3層。しかも「機械が保証するのは上の2層まで」「やり取りに現れない値はNot enforceable」と、できないことが最初から明記されています。

採るのはLOG_ONLYで数えてからENFORCEで止める順番。自分の運用には「止めずに数える」層が無いことに気づかされました。

整理をブログに書きました。

https://www.tentspace.net/blog/aws-greenlight
