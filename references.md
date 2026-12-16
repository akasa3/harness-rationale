# 参照

このリポジトリの記述が依拠している論文・記事です。閲覧時期は2026年10月です。2026年12月に足した資料は、各項目に閲覧時期を記します。

## Anthropic の記事・資料

- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026-03)
  - ハーネスの部品はモデルへの仮定であるという考え、部品を一つずつ外す方法、作業者と評価者の分離、費用の実例。評価者が見合う境目がモデルの世代とともに動くこと、計画役に高水準の設計を書かせる理由。
- [Harness Primitives for Long-Running Claude Agents (cwc-long-running-agents)](https://github.com/anthropics/cwc-long-running-agents)
  - 既定で未達とする契約、別コンテキストの評価者、エージェント自身による引き継ぎ。
- [Loop engineering: Getting started with loops](https://claude.com/blog/getting-started-with-loops) (2026-06)
  - ループの四分類(ターン型、ゴール型、時間型、プロアクティブ型)。大きく走らせる前に、作業の一部で使用量を見積もるという助言(2026-12 閲覧)。
- [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows)
  - スクリプトで多数のサブエージェントを段取りする仕組み。
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (2026-12 閲覧)
  - 例外のない規則だけを hook や権限で強制し、強制する数を小さく保つという基準。prompt 型や agent 型の hook は決定的ではないという注意。
  - サブエージェントの費用と、レビュアーの価値が作業の経緯を見ていないことにあるという説明。仕様と照らし合わせるレビューで文体を外し、すべての指摘を直さないという注意。完了の姿を先に示すこと。
  - 無人で走らせる前に確かめる五つの問いと、最後に人間が承認すること。
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12、同月閲覧)
  - 完成した成果物への完了確認、具体的な失敗を返して再試行を制限すること、途中段階のレビューを避けること。Claude Code のシステムプロンプトを8割以上削っても、コーディングの評価で測れる低下がなかったという報告。数値の多くは窓口業務を使った小規模な実験によるもの。
  - 不要になった指示や構造をエージェントに洗い出させ、変更の前後で評価を実行して、スコアとコストを比べるという手順。
- [Using LLMs to secure source code](https://claude.com/resources/articles/using-llms-to-secure-source-code) (2026-05、2026-12 閲覧)
  - パッチの検証を、安いものから順にビルドとテスト、再現、回帰、再攻撃と並べる手順。
- [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams) (2026-12 閲覧)
  - 並列に動くエージェントの数に応じた費用と調整の負担、効果の逓減。
- [Create custom subagents](https://code.claude.com/docs/en/sub-agents) (2026-12 閲覧)
  - サブエージェントとメインの会話の使い分け。
- [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees) (2026-12 閲覧)
  - 並列のセッションごとに作業ディレクトリを分け、編集の衝突を避ける方法。
- [Configure permissions](https://code.claude.com/docs/en/permissions) (2026-12 閲覧)
  - コマンドの規則は書かれた文字列に対して働き、プログラムに対するセキュリティの境界ではないという注意。
- [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) (2026-08、2026-12 閲覧)
  - 本番へのリリースの承認を人間に残す手順。エージェントが行うのは本番の手前まで。
  - バグの修正で、失敗するテストを先にコミットし、書き換えられなかったことを証明とする手順。テストが落ちたら、テストではなくコードを直すこと。
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) (2026-11、2026-12 閲覧)
  - 変更が、自分を判定する検査を変えられないようにすること。
- [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) (2026-10、2026-12 閲覧)
  - 文脈を共有する利点と、サブエージェントに分けるなら文脈の切れ目で分けるという助言。主な対象は企業向けのエージェント。
- [Extend Claude Code](https://code.claude.com/docs/en/features-overview) (2026-12 閲覧)
  - 常時読み込むファイル、skill、hook などの、用途ごとの使い分け。
- [The enterprise guide to securing coding agents](https://claude.com/resources/articles/enterprise-guide-to-securing-coding-agents) (2026-11、2026-12 閲覧)
  - 取り消せず、1回の誤りの損失が毎回の人間の確認の手間より大きい操作に、人間の承認を求めるという基準。作業ディレクトリから出ないよう指示するだけでは、影響の範囲を区切ったことにならないという説明。
- [How we built Claude Code auto mode](https://www.anthropic.com/research/claude-code-auto-mode) (2026-03、2026-12 閲覧)
  - 利用者が認めた範囲を超える行動を、許可されていないものとして扱う判定。
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) (2026-12 閲覧)
  - 戻しにくい操作や共有のものに影響する操作を、行う前に利用者に確かめさせる指示の例。
- [Harnessing Claude's intelligence](https://claude.com/resources/articles/harnessing-claudes-intelligence) (2026-04、2026-12 閲覧)
  - 戻しにくい操作を、利用者の確認で止めるという設計。
- [A field guide to Claude Fable 5: Finding your unknowns](https://claude.com/resources/articles/a-field-guide-to-claude-fable-finding-your-unknowns) (2026-07、2026-12 閲覧)
  - 見れば分かるが言葉にしにくい基準を、実装の前に試作で見つけるという助言。
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) (2026-12 閲覧)
  - 評価の基準を、具体的で測れる、目的に沿ったものにし、複数の観点で評価するという手引き。
- [Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) (2026-01、2026-12 閲覧)
  - 能力を伸ばす評価と合わせて、ほかが壊れていないかを確かめる回帰の評価を行うこと。評価がないと、悪化とばらつきを区別できないという説明。同じ課題を複数回実行すること。
- [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/research/infrastructure-noise) (2026-02、2026-12 閲覧)
  - 実行環境の違いだけでも、コーディングの評価の点数が変わるという報告。
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) (2026-12 閲覧)
  - 同じ誤りが2度目に起きたときに、常時読み込むファイルへ書き足すという目安。
- [Customize Code Review](https://code.claude.com/docs/en/code-review-customize) (2026-12 閲覧)
  - CI がすでに強制しているものを報告から外し、リポジトリ固有の確認事項を足す例。
- [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) (2026-10、2026-12 閲覧)
  - レビューの手間と人間の承認の数を、変更のリスクに合わせる運用。低リスクの変更を自動の検査だけで通す例。
- [Code Review](https://code.claude.com/docs/en/code-review) (2026-12 閲覧)
  - レビューの深さの三段階と、深いほど費用が増えるという説明。

## OpenAI の資料

- [Hooks (Codex のドキュメント)](https://learn.chatgpt.com/docs/hooks) (2026-12 閲覧)
  - hook には傍受できない経路があり、完全な強制の境界ではないという注意。
- [Get from idea to proof of concept](https://learn.chatgpt.com/use-cases/idea-to-proof-of-concept) (2026-12 閲覧)
  - 文章の計画より動く試作のほうが多くを答える場面があるという説明。
- [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) (2026-12 閲覧)
  - 評価の目的を決めてから指標を決め、汎用的すぎる指標に頼らないという手引き。印象による評価を避けるべきものに挙げている。
- [Review GitHub pull requests with Codex](https://learn.chatgpt.com/docs/third-party/github) (2026-12 閲覧)
  - レビューの規則を、リポジトリ固有の短いものに絞り、機械的な検査は CI に残すという手引き。
- [Best practices (Codex のドキュメント)](https://learn.chatgpt.com/guides/best-practices) (2026-12 閲覧)
  - 規則は繰り返す誤りに気づいてから足し、同じ誤りが2回起きたら見直すという目安。依頼に完了の条件を書くこと。
- [Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex) (2026-12 閲覧)
  - 仕様、計画、節目ごとの検証を文書にして、長時間の実装を続けさせた実験の報告。
- [Subagents (Codex のドキュメント)](https://learn.chatgpt.com/docs/agent-configuration/subagents) (2026-12 閲覧)
  - 主となるエージェントを、要求、決定、最終の出力に集中させるという助言。

## まとめ記事

- Lilian Weng, [Harness Engineering for Self-Improvement](https://lilianweng.github.io/posts/2026-07-04-harness/) (2026-07)
- Jiaxin Zhang, [Self-Evolving Agentic Harnesses](https://jxzhangjhu.github.io/blog/2026/self-evolving-agentic-harnesses/) (2026-06)
  - 著者自身が、2026年の論文の絶対値は参考程度とし、差分で読むよう注意しています。

## 論文

- Zhang et al., [Darwin Gödel Machine: Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) (ICLR 2026)
- Wang et al., [Huxley-Gödel Machine](https://arxiv.org/abs/2510.21614) (ICLR 2026)
- Lee et al., [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052) (2026)
- Lin et al., [Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses](https://arxiv.org/abs/2604.25850) (2026, プレプリント)
- Zhang et al., [Self-Harness: Harnesses That Improve Themselves](https://arxiv.org/abs/2606.09498) (2026, プレプリント)

## 注意

プレプリントは査読を経ていません。このリポジトリでは、プレプリントに基づく記述を確定した事実としては扱いません。
