# 参照

このリポジトリの記述が依拠している論文・記事です。閲覧時期は2026年10月です。2026年12月に足した資料は、各項目に閲覧時期を記します。

## Anthropic の記事・資料

- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) (2026-03)
  - ハーネスの部品はモデルへの仮定であるという考え、部品を一つずつ外す方法、作業者と評価者の分離、費用の実例。
- [Harness Primitives for Long-Running Claude Agents (cwc-long-running-agents)](https://github.com/anthropics/cwc-long-running-agents)
  - 既定で未達とする契約、別コンテキストの評価者、エージェント自身による引き継ぎ。
- [Loop engineering: Getting started with loops](https://claude.com/blog/getting-started-with-loops) (2026-06)
  - ループの四分類(ターン型、ゴール型、時間型、プロアクティブ型)。
- [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows)
  - スクリプトで多数のサブエージェントを段取りする仕組み。
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (2026-12 閲覧)
  - 例外のない規則だけを hook や権限で強制し、強制する数を小さく保つという基準。prompt 型や agent 型の hook は決定的ではないという注意。
- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) (2026-12、同月閲覧)
  - 完成した成果物への完了確認。数値は窓口業務を使った小規模な実験によるもの。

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
