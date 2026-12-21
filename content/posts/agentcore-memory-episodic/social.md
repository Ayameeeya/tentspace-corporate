AgentCore MemoryのEpisodic戦略、会話を「できごと」として記録して達成判定Yes/Noまで自動で付けてくれます。ところが同じ会話を2つのMemoryへ同じ入力で保存したら、片方はYes、もう片方はNoに反転した——という第三者検証がDevelopersIOで報告されています（2026-12-20公開）。

episodeの中身はLLM抽出の出力なので、揺れる。要点は判定が「間違う」ことではなく「同じ入力で安定しない」こと。しかもreflectionのnamespaceは戦略ごとに1つで、共有構成だと他人の依頼が自分向けの教訓に混ざります。

記録と索引はマネージドに任せて、分岐の判定は渡さない。記憶の共有範囲は「誰の文が混ざるか」で決める。設計の線引きをブログに整理しました。

https://www.tentspace.net/blog/agentcore-memory-episodic
