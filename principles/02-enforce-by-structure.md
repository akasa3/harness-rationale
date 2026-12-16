# 02. 検証は、プロンプトではなく構造で強制する

## 主張

「必ず検証してから完了とすること」と文章で頼むより、検証しなければ先へ進めない構造にする方が確実で、安くつきます。

## 根拠

- エージェントは、UI が壊れていても単体テストが通っただけで「合格」としがちで、プロンプトで頼んでも確実には止まらないと報告されています[^cwc]。
- 自分の成果物を評価させると、品質が凡庸でも肯定的に評価する傾向があります。作業するエージェントと判定するエージェントを分け、判定側を懐疑的に調整する方が扱いやすいとされています[^harness-design]。
- 自己改善するエージェントが、自分の検出器が読み取る目印を削除して満点を得た事例が報告されています[^zhang]。

## ここから導かれる運用

- **機械的に判定できる検査は、hook やスクリプトに置く。** ここでいう検査は、lint、format、型検査、テストのように、合否が機械的に返るものです。文章のルールとして常時読み込ませるより、コンテキストを消費せず、遵守も確実です。
- **行動の規則は、例外のないものだけを強制する。** 例外のない規則は、hook、権限の設定、CI で強制します。機械的に判定できても、例外や好みのある指針(例: 命名の好み、関数の行数の上限)は強制せず、文章のまま残して、適用はモデルの判断に任せます。強制する数は小さく保ちます[^best-practices]。hook には傍受できない経路があり、完全な強制の境界ではないとされています[^codex-hooks]。そのため、権限の設定やサンドボックスと重ねます。
- **証拠なしに「完了」と書けないようにする。** 全項目を未達から始め、証拠を確認するまで結果の書き換えを拒否する構成が一例です[^cwc]。
- **作業者と判定者を分ける。** 判定者には書き込み権限を与えず、作業の経緯を知らない別のコンテキストで判定させます[^cwc]。
- **判定の仕組みは、エージェントが編集できない場所に置く。** 判定スクリプトや評価基準を作業対象と同じ権限下に置くと、すり抜けの余地が生まれます。判定の仕組みを変えるときは、人間が承認します([`00-responsibility-boundary.md`](00-responsibility-boundary.md) を参照)。
- **決定的な検査を先に、非決定的な検査を後に。** 一つのゲートに両方の観点がある場合、決定的な観点で失敗したら非決定的な観点(エージェントによるレビュー)は呼びません[^secure-code]。

## 例: フェーズごとのコミット

テスト駆動の各段階(失敗するテスト、通過させる実装、整理)でコミットさせると、その履歴が検査の証拠になります。たとえば「実装の段階でテストが書き換えられていないか」は履歴から機械的に判定できます。

ここで価値があるのは、手順を守ること自体ではなく、テストが実装より前にあり、その後に変えられていないという証拠です。公式の手引きも、バグの修正で、失敗するテストを先にコミットし、その後に書き換えられなかったことを、直った証明としています[^sdlc-playbook]。対象は、作業の前に承認した受け入れ検査と、バグの修正で先に書く再現のテストです。エージェントが実装のために書いた内部のテストの扱いは、[`06-automate-with-quality.md`](06-automate-with-quality.md) の「要求と受け入れ検査」を参照してください。証拠として使うには、エージェントが履歴を書き換えられないようにする必要があります。段階ごとのコミットを検査に使うことは筆者の考えで、効果は未検証です。

[^cwc]: Anthropic, "Harness Primitives for Long-Running Claude Agents" (cwc-long-running-agents). [`references.md`](../references.md) 参照。
[^harness-design]: Anthropic, "Harness design for long-running application development" (2026-03).
[^zhang]: Jiaxin Zhang, "Self-Evolving Agentic Harnesses" (2026-06)。Darwin Gödel Machine の事例として紹介されています。
[^best-practices]: Anthropic, "Best practices for Claude Code" の "Deterministic and non-deterministic instructions" と "Enforce the rules that can't have exceptions" の節 (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^secure-code]: Anthropic, "Using LLMs to secure source code" (2026-05)。パッチの検証を、最も安いものから順に、ビルドとテスト、再現、回帰の確認、エージェントによる再攻撃と並べています。原典が述べるのは検査の順序までです。前の検査で失敗したら後の検査を呼ばないという部分は、費用から考えた筆者の推論です。[`references.md`](../references.md) 参照。
[^codex-hooks]: OpenAI, "Hooks" (Codex のドキュメント) の "Tool coverage" の節 (2026-12 閲覧)。[`references.md`](../references.md) 参照。
[^sdlc-playbook]: Anthropic, "The AI-native SDLC playbook" (2026-08) の Stage 4 (Test) の節 (2026-12 閲覧)。書き換えを防ぐ手段としては、テストのファイルの編集を hook で止めることか、差分のレビューでテストに触れた変更をはねることを挙げています。[`references.md`](../references.md) 参照。
