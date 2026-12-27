MCPサーバーを束ねる入口、便利になった分だけ「出どころ」が遠くなっていませんか。

CloudflareのMCP server portal（複数のMCPサーバーを1つの入口へ束ねる中継層）に、2026年12月の1週間で4つの変更が入りました。Skills拡張の素通し（12-14）、自動OAuthの共有コールバックURL化（12-15）、EMAでサインイン1回化（12-18）、MCP Eventsのプッシュ配信中継（12-18）。

4つを並べると全部同じ向きでした。上流の手順書・イベント・認可が、中継を素通しして1点の信頼にまとまる方向。一方で、通すものを検査・統制する側の記述は4件とも記載がありません。

挟む前に数えるのは3つ——信頼するIdP、skillを配れる上流、購読するイベント型。EMAのセッション失効と中継の統制粒度は記載がなく、未検証です。

https://www.tentspace.net/blog/mcp-server-portal?utm_source=threads&utm_medium=social&utm_campaign=blog_2026w52_mcp_server_portal
