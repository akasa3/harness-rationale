# 06. 自動化と並列化は、品質の担保と一緒に進める

## 主張

エージェントで自動化や並列化できる作業は、そうします。同時に、その成果物の品質を担保します。

自動化を広げる前提は、境界を定めることです([`00-responsibility-boundary.md`](00-responsibility-boundary.md))。何を任せ、何を報告させ、何で止めるかが決まっていなければ、どこまで自動で進めてよいかも決まりません。

## 出発点の仮説

> 要求、仕様、合否の返る受け入れ検査がそろい、節目で、人間か、人間が決めた基準による判定が確かめれば、実装は自動化できる。

何を作るかと、どう確かめるかが決まっていれば、実装の良し悪しは検査で分かり、誤っていてもエージェントが自分で直せると考えるためです。検査だけでは、要求や検査そのものの誤りに気づけないので、節目の確認も条件にします。節目の確認を基準による判定に任せられる条件は、[`00-responsibility-boundary.md`](00-responsibility-boundary.md) の「境目が動く条件」を参照してください。

仕様と検査をそろえて長く自律で進めるという方向は、公式の資料も支えています[^unattended]。ただし、成功した例や手引きであって、証明ではありません。また、公式の手引きは最後の承認を人間に残しており、節目の確認を基準による判定に任せられるというのは、筆者の考えです。これは**未検証の仮説**です。この文書の残りは、自動化を、品質を保って進めるための要件です。

## 仕様に書くこと

仕様には、何を作るかと、どう確かめるかを精密に書きます。どう作るかは、基本設計の水準にとどめます。

精密に書くのは、解釈の誤りが検査で落ち、エージェントに任せられる範囲が広がるためです。曖昧なまま始めると、エージェントが要求を推測で決めることになり、その誤りは検査でも見つかりません。公式の資料も、完了の姿を先に示すよう勧めています[^done]。

最初からすべてを書く必要はありません。作業を始めるまでに精密になっていればよく、確かめ方の案はエージェントが作ってかまいません。採るかどうかは人間が決めます。

長時間の自律コーディングのハーネスの報告では、計画役のエージェントに、細かな実装ではなく、製品の文脈と高水準の技術設計に集中するよう指示しています。細かな技術的詳細を先に決めて誤ると、その誤りが後段の実装に連鎖するおそれがあるためです[^harness-design]。

曖昧な点の扱いは、種類で分けます。実装の曖昧さは任せて報告させ、要求の曖昧さは止めて聞きます。区別と止まる基準は [`00-responsibility-boundary.md`](00-responsibility-boundary.md) を参照してください。

## 要求と受け入れ検査

- **どの要求にも、対応する受け入れ検査がある。** 対応する検査がない要求は、実装が漏れていても、誰も気づけないためです。自動のテストにできない要求は、評価者か人間が判定するための基準を、受け入れ検査として書きます。コードまで層ごとに追跡するかどうかは手段の選択で、ここでは求めません。
- **要求、受け入れ検査、仕様のうち何を作るかとどう確かめるかを書いた部分は、実装に合わせて変えない。** 変える必要があるときは、止めて人間の承認を得ます。実装を判定する基準を、実装する側が変えられると、基準を緩めるだけで合格にできてしまうためです[^own-check]。対象は、作業の前に承認した受け入れ検査と、バグの修正で先に書く再現のテストです。そのほかの、エージェントが実装のために書いた内部のテストは、変えたことと理由を報告すればかまいません。仕様のうち、どう作るかを書いた高水準の設計から外れるときは、[`00-responsibility-boundary.md`](00-responsibility-boundary.md) のとおり報告します。
- **仕様に書く契約は、外から見えるものに限る。** 公開 API、データの形式、不変条件がこれに当たります。内部の関数のシグネチャや型は書きません。先に決めて誤ると、その誤りが後段の実装に連鎖するためです[^harness-design]。並列に進める単位の間の受け渡しの形は、それぞれの単位から見れば外にあるので、仕様に書きます。

この三点は、方向は公式の資料に支えられています。どの要求にも検査を対応させること、基準を変えるときに人間の承認を得ること、契約の具体的な線引きは、筆者の考えです。受け入れ条件を先に書き、それを完了の基準にすることは、公式のガイドも勧めています[^best-practices]。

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

メインのセッションは、前提の確定、裁定、報告に集中させ、肥大させません。まとまった実装と、独立して進められる作業は委任します。筆者の運用では、メインのセッションが自分で作業すると文脈が肥大し、作業の質が落ちたためです。OpenAI の公式のドキュメントも、主となるエージェントを、要求、決定、最終の出力に集中させるよう勧めています[^codex-subagents]。

まとまった実装は、計画、実装、テストをひとまとまりにして、一つの委任先に渡します。工程ごとに別のエージェントへ分けません。受け渡しのたびに情報が落ちるためです[^fold]。まとめて渡せば、それらが共有する文脈は、委任先の中で保たれます。そのほかの委任の方法は実装に任せます。

まとまった実装を委任することは筆者の考えで、効果は未検証です。Anthropic の公式のドキュメントは、計画、実装、テストが多くの文脈を共有する作業を、メインの会話に向く場面に挙げており、この考えとは異なります[^sub-agents]。

すぐ済む局所的な変更は、メインのセッションが直接行ってかまいません。公式のドキュメントも、すばやく的を絞った変更はメインの会話で行う場面として挙げています。一方で、出力が多く要約だけ戻せばよい作業や、それだけで完結する作業は、サブエージェントに向くとしています[^sub-agents]。

レビューは、作業したものとは別のエージェントが行います([`02-enforce-by-structure.md`](02-enforce-by-structure.md) の、作業者と判定者を分ける運用を参照)。いつ評価者をかけるかは [`03-cost-is-an-objective.md`](03-cost-is-an-objective.md) を参照してください。

[^harness-design]: Anthropic, "Harness design for long-running application development" (2026-03)。計画役(planner)への指示の記述。[`references.md`](../references.md) 参照。
[^best-practices]: Anthropic, "Best practices for Claude Code" の "Write a specific prompt"、"Brainstorm with Claude first"、"Let Claude run without you" の節 (2026-12 閲覧)。完了の姿を先に示すことや、仕様を書いてから実装を始めることを勧めています。[`references.md`](../references.md) 参照。
[^agent-teams]: Anthropic, "Orchestrate teams of Claude Code sessions" (Claude Code のドキュメント) の "When to use agent teams" と "Choose an appropriate team size" の節 (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^loops]: Anthropic, "Loop engineering: Getting started with loops" (2026-06)。大きく走らせる前に小さく試すという助言。[`references.md`](../references.md) 参照。
[^worktrees]: Anthropic, "Run parallel sessions with worktrees" (Claude Code のドキュメント) (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^sub-agents]: Anthropic, "Create custom subagents" (Claude Code のドキュメント) の "Choose between subagents and main conversation" の節 (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^unattended]: Anthropic, "Best practices for Claude Code" の "Let Claude run without you" の節は、無人で走らせる前に、完了の姿、自分で確かめる手段、触ってよい範囲、止まる条件、最後に承認する人を確かめるよう勧めています。OpenAI, "Run long horizon tasks with Codex" は、仕様と節目ごとの検証を文書にして約25時間続けて実装させた実験を報告し、本番での運用ではないと断っています (いずれも 2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^done]: Anthropic, "Best practices for Claude Code" の "Write a specific prompt" と "Brainstorm with Claude first" の節、OpenAI, "Best practices" (Codex のドキュメント) (いずれも 2026-12 閲覧)。Anthropic, "Harness design for long-running application development" (2026-03) は、製品の仕様は高水準にとどめ、作業の直前に、完了の姿を細かい基準で取り決めています。[`references.md`](../references.md) 参照。
[^own-check]: Anthropic, "How the Claude Code team thinks about verification" (2026-11) は、変更が自分を判定する検査を変えられるなら、その検査は壊れていると述べています。"The AI-native SDLC playbook" (2026-08) は、テストが落ちたら、テストではなくコードを直すとしています (いずれも 2026-12 閲覧)。述べているのは主に検査についてで、要求や仕様も対象にすることと、変えるときに人間の承認を得ることは、筆者の考えです。[`references.md`](../references.md) 参照。
[^codex-subagents]: OpenAI, "Subagents" (Codex のドキュメント) の "Why subagent workflows help" の節 (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^fold]: Anthropic, "Building agents: When to fold subagents into your main agent loop" (2026-10)。文脈を共有するほうが答えは良くなるとし、サブエージェントに分けるなら、問題の種類ではなく文脈の切れ目で分けるよう勧めています。主な対象は企業向けのエージェントで、コーディングに限った話ではありません。[`references.md`](../references.md) 参照。
