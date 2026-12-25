# 出典

- 公式の説明にも、内蔵の機能を絞る指定はMCPの機能には効かない、と書いてある。MCPも外すには別の指定が要る。
  https://code.claude.com/docs/en/cli-reference
- Claude Codeは、ふつうはMCPの機能の説明を必要になるまで読み込まない。ただし例外がある。
  https://code.claude.com/docs/en/mcp
- 公式の説明では、CLAUDE.mdに書いたことは参考として読まれるもので、強制される設定ではない。必ず止めたいことにはフックを使うよう案内している。
  https://code.claude.com/docs/en/memory
- 公式のフックは、決まった場面で必ず動く。Claude Codeの中だけで守れば足りる決まりなら、フックで入れられる。
  https://code.claude.com/docs/en/hooks-guide
- 公式のCLIにも、設定を読み込まずに速く始める指定（--bare）がある。ただし、この指定ではサブスクのログインが使われない。
  https://code.claude.com/docs/en/headless
- 公開版のagent-callは誰でも開ける場所にある。要るのはClaude CodeかCodexのどちらか片方と、Python 3.9以上だけ。
  https://github.com/MGC-inc/one-chat-kit/tree/main/agent-call
- Claude Codeを使うには有料のプランかConsoleのアカウントが要り、無料プランでは使えない。
  https://code.claude.com/docs/en/setup
- APIをそのまま使わない理由。公式の説明では、Messages APIは標準では前のやり取りを覚えず、毎回それまでの会話を全部送る。どこまで続けて送るか、何回で止めるか、何を記録するかは、呼ぶ側のプログラムで決めることになる。
  https://platform.claude.com/docs/en/build-with-claude/working-with-messages
- 公式の説明では、claude -pで動かすとき、環境にAPIキーがあれば必ずそちらが使われる。昔試したキーが残っていると、サブスクではなくAPIの料金になる。公開版のラッパーは、キーを外してから呼ぶ。
  https://code.claude.com/docs/en/authentication
