# 06. 自動化と並列化は、品質の担保と一緒に進める

## 主張

エージェントで自動化や並列化できる作業は、そうします。同時に、その成果物の品質を担保します。

自動化を広げる前提は、境界を定めることです([`00-responsibility-boundary.md`](00-responsibility-boundary.md))。何を任せ、何を報告させ、何で止めるかが決まっていなければ、どこまで自動で進めてよいかも決まりません。

## 出発点の仮説

> 要求、仕様、合否の返る受け入れ検査がそろい、節目で人間が確かめれば、実装は自動化できる。

これは**未検証の仮説**です。この文書の残りは、自動化を、品質を保って進めるための要件です。

## 仕様に書くこと

仕様には、何を作るかと、どう確かめるかを精密に書きます。どう作るかは、基本設計の水準にとどめます。

長時間の自律コーディングのハーネスの報告では、計画役のエージェントに、細かな実装ではなく、製品の文脈と高水準の技術設計に集中するよう指示しています。細かな技術的詳細を先に決めて誤ると、その誤りが後段の実装に連鎖するおそれがあるためです[^harness-design]。

曖昧な点の扱いは、種類で分けます。実装の曖昧さは任せて報告させ、要求の曖昧さは止めて聞きます。区別と止まる基準は [`00-responsibility-boundary.md`](00-responsibility-boundary.md) を参照してください。

## 要求と受け入れ検査

- **どの要求にも、対応する受け入れ検査がある。** コードまで層ごとに追跡するかどうかは手段の選択で、ここでは求めません。
- **要求、受け入れ検査、仕様のうち何を作るかとどう確かめるかを書いた部分は、実装に合わせて変えない。** 変える必要があるときは、止めて人間の承認を得ます。仕様のうち、どう作るかを書いた高水準の設計から外れるときは、[`00-responsibility-boundary.md`](00-responsibility-boundary.md) のとおり報告します。
- **仕様に書く契約は、外から見えるものに限る。** 公開 API、データの形式、不変条件がこれに当たります。内部の関数のシグネチャや型は書きません。

この三点は筆者の考えで、公式の裏付けは見つかっていません。受け入れ条件を先に書き、それを完了の基準にすることは、公式のガイドも勧めています[^best-practices]。

## 並列化の要件

並列にするのは、次の要件を満たすときです。

- 互いに依存しない単位に限る
- 互いの変更が混ざらないよう、作業する場所を隔離する
- 合流点で、全体を検証する
- 並列の数は、費用と効果で決める

並列の数に固定の上限は置きません。費用の増加に効果が見合う範囲で決め、大きく並列にする前に小さく試します。

- 公式のドキュメントは、エージェントチーム(互いに連絡し合いながら並列に動くセッション)について、人数を増やすと費用はそれに応じて増え、調整の負担も増え、ある点を超えると効果が比例しなくなると述べています。順番に進める作業、同じファイルの編集、依存の多い作業には、チームより単独のセッションやサブエージェントのほうが向くとしています[^agent-teams]。
- 多数のエージェントを動かす前に、作業の一部で使用量を見積もるよう勧める記事があります[^loops]。
- 並列のセッションごとに別の作業ディレクトリを使うと、互いの編集が衝突しないとされています[^worktrees]。

## メインのセッションの役割

メインのセッションは、前提の確定、裁定、報告に集中させ、肥大させません。まとまった実装と、独立して進められる作業は委任します。委任の方法は実装に任せます。これは筆者の考えです。公式のドキュメントは、計画、実装、テストが多くの文脈を共有する作業を、メインの会話に向く場面に挙げており、まとまった実装を委任するこの考えとは異なります[^sub-agents]。

すぐ済む局所的な変更は、メインのセッションが直接行ってかまいません。公式のドキュメントも、すばやく的を絞った変更はメインの会話で行う場面として挙げています。一方で、出力が多く要約だけ戻せばよい作業や、それだけで完結する作業は、サブエージェントに向くとしています[^sub-agents]。

レビューは、作業したものとは別のエージェントが行います([`02-enforce-by-structure.md`](02-enforce-by-structure.md) の、作業者と判定者を分ける運用を参照)。いつ評価者をかけるかは [`03-cost-is-an-objective.md`](03-cost-is-an-objective.md) を参照してください。

[^harness-design]: Anthropic, "Harness design for long-running application development" (2026-03)。計画役(planner)への指示の記述。[`references.md`](../references.md) 参照。
[^best-practices]: Anthropic, "Best practices for Claude Code" の "Write a specific prompt"、"Brainstorm with Claude first"、"Let Claude run without you" の節 (2026-12 閲覧)。完了の姿を先に示すことや、仕様を書いてから実装を始めることを勧めています。[`references.md`](../references.md) 参照。
[^agent-teams]: Anthropic, "Orchestrate teams of Claude Code sessions" (Claude Code のドキュメント) の "When to use agent teams" と "Choose an appropriate team size" の節 (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^loops]: Anthropic, "Loop engineering: Getting started with loops" (2026-06)。大きく走らせる前に小さく試すという助言。[`references.md`](../references.md) 参照。
[^worktrees]: Anthropic, "Run parallel sessions with worktrees" (Claude Code のドキュメント) (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^sub-agents]: Anthropic, "Create custom subagents" (Claude Code のドキュメント) の "Choose between subagents and main conversation" の節 (2026-12 閲覧)。[`references.md`](../references.md) 参照。
