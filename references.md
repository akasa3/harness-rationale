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
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12、同月閲覧)
  - 完成した成果物への完了確認、具体的な失敗を返して再試行を制限すること、途中段階のレビューを避けること。Claude Code のシステムプロンプトを8割以上削っても、コーディングの評価で測れる低下がなかったという報告。数値の多くは窓口業務を使った小規模な実験によるもの。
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

## OpenAI の資料

- [Hooks (Codex のドキュメント)](https://learn.chatgpt.com/docs/hooks) (2026-12 閲覧)
  - hook には傍受できない経路があり、完全な強制の境界ではないという注意。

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
