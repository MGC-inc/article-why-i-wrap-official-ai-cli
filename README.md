# AIに短い報告を頼んだだけなのに、裏で説明書を1,271件も読んでいた

「ツールなし」と指定してあったのに、です。公式のCLIの手前にはさんだ自分の小さなプログラムを一か所直したら、0件になりました。

この記事に合わせて用意したものです。記事:https://ai-sns-site.pages.dev/a/why-i-wrap-official-ai-cli

## 試す

Claude Code か Codex に、こう頼んでください。

> https://github.com/MGC-inc/article-why-i-wrap-official-ai-cli を読んで、何ができるか説明してから、例を動かして見せて。

## 入っているもの

| どこ | 何 |
|---|---|
| [`agent-call/`](agent-call/) | agent-call: AIの呼び方を一つにまとめるCLI |
| [`data/token-drop.csv`](data/token-drop.csv) | 報告を一回頼むごとに読ませていた、およその量 |
| [`data/where-rules-work.csv`](data/where-rules-work.csv) | 決まりが効くのは、ラッパーを通った仕事だけ |
| [`data/speed-check.csv`](data/speed-check.csv) | 一回ずつ測った、およその秒数 |
| [`sources.md`](sources.md) | 記事に出てきた事実の出典 |

ふだん使っているCLIの一式は [one-chat-kit](https://github.com/MGC-inc/one-chat-kit) にあります。MITライセンス。使ってみて分かったことがあれば、Issues に書いてもらえるとうれしいです。
