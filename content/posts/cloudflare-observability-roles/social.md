Cloudflareの監視権限、「見るだけ」をやっと素直に渡せるようになりました。

12-21のchangelogで監視系のロールが3つに分離。Observability Readはanalytics・ログ・Logpush・通知の読み取り専用で、APIトークンにもできます。一方でDashboardsロールはメンバー専用でAPIトークンにできず、Read / Writeはアカウント内の全ゾーンに掛かる仕様。ゾーンを絞るならゾーン単位の権限を使え、と明記されています。

読み取り専用を選べば最小権限、とはならない設計です。操作の軸は絞れても、範囲の軸はアカウント全体のまま。

対象プランと既存ロールからの移行手順はchangelogに記載がなく、そこは未確認のままです。

https://www.tentspace.net/blog/cloudflare-observability-roles
