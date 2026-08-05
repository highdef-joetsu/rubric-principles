# Example rubric — strategic recommendations

A rubric for grading a strategy deliverable. Generalised from production use.
Read [`../README.md`](../README.md) first — this file is an application of those seven principles.

**A verdict you could write without opening the deliverable is void.**

---

## EN

### Recommendations

| # | Criterion | What counts as a pass |
|---|---|---|
| 1 | Analysis-to-recommendation link | For each recommendation, the grader can **point at the heading or line** of the analysis it rests on. A recommendation nothing can be pointed at fails |
| 2 | Measurable goals | Every goal carries **metric name, current value, target value, deadline**. Missing any of the four fails. If the current value is unknown, write "current: not yet measured (measuring it is the first action)" |
| 3 | Grounds for differentiation | Name the competitor, then show **one thing they are demonstrably not doing**. "Leverages our strengths" alone fails |
| 4 | Provenance of figures | Every figure traces to analysis in the document or to an external source. Untraceable figures are deleted or explicitly marked provisional |
| 5 | The baseline is not a straw man | When claiming a saving or an improvement, the comparison must be **what a competent person currently does**, not "doing nothing" or "everything by hand". A saving measured against full manual effort fails. If the competent alternative is unknown, finding it out is the first action |
| 6 | Limits of the analysis | State at least one concrete condition under which **this recommendation turns out to be wrong**. **Name the places that depend on a single-source fact, an estimate, or a stale figure.** No naming, or a tautology like "if the assumptions change", fails |

Criterion 6 is not "what if the business goes badly" — that is the pessimistic scenario below. Criterion 6 is **what if the analysis itself was wrong**. They are different, and both get written.

### Action list

| # | Criterion | What counts as a pass |
|---|---|---|
| 1 | Priority, owner, deadline | All three columns filled. One blank cell fails |
| 2 | The owner exists | A real named person or organisation. "The team", "the person in charge" fails. If it is your own side, name who |
| 3 | Feasibility | Any action short on resource, authority, or time is either removed or annotated "requires: X" |

### Risks and opportunities

| # | Criterion | What counts as a pass |
|---|---|---|
| 1 | Risks are concrete | Written as an event that happens. "Risk of failure" is a tautology and fails |
| 2 | Prioritised | Likelihood and impact shown, ordered by their product |
| 3 | Pessimistic scenario | At least one, and it states **what gets given up** in that case. A pessimistic scenario that ends at "growth may be slower" fails |

### No-fire list

Do not raise these. Before raising anything, ask which criterion it falls under; if none, stay quiet.

- Preferences about the substance of a recommendation ("I would have done X"). If it meets the criteria, pass it
- Taste in structure or formatting
- Requests to add topics outside the stated scope
- Re-proposing a direction already decided and recorded

### Rejection format

```
Verdict: FAIL (6 of 6 criteria checked, 2 failed)
- [Rec. 5] "8 hours saved per month" is measured against doing all of it by hand.
  A competent person using a spreadsheet template already does it in 3
  → re-baseline against the template workflow and restate the saving.
- [Rec. 6] No conditions given under which the recommendation fails. The entire
  wedge rests on "no incumbent leads with this positioning", which has zero
  corroboration → name that dependency in the document.
```

A pass verdict also gets one line stating what was inspected.

---

## 日本語

### 提言の合格ライン

| # | 基準 | 何をもって合格とするか |
|---|---|---|
| 1 | 分析→提言の論理接続 | 提言1件ごとに、根拠となる分析の**箇所（見出し名または行）を指し示せる**こと。指せない提言は不合格 |
| 2 | 測定可能な目標 | 各目標が「**指標名・現在値・目標値・期限**」の4点を持つこと。4点が揃わないものは不合格。現在値が不明なら「現在値: 未計測（計測開始が最初のアクション）」と書く |
| 3 | 競合との差別化根拠 | 比較対象の競合を実名で挙げ、その競合が**現にやっていない**ことを1つ以上示す。「当社の強みを活かす」だけは不合格 |
| 4 | 数値の出所 | 提言中の数値が、文書内の分析か外部ソースに紐づくこと。紐づかない数値は削除するか「仮置き」と明示する |
| 5 | 比較対象が藁人形でないこと | 効果・削減・改善を主張するときの比較対象は、「何もしない」「全部手作業」ではなく、**有能な担当者が現に取っている次善手**であること。全手作業を基準にした削減効果は不合格。次善手が分からないなら、それを調べることが最初のアクション |
| 6 | 分析の限界 | 「この提言が外れるとしたら、どの前提が崩れたときか」を1つ以上、事象として書く。**裏取り1件しかない事実・推定値・古い数値に依存している箇所を名指しする。** 名指しが無い、または「前提が変われば」のような同語反復は不合格 |

基準6は「事業がうまくいかなかったときの話」ではない。それは下の**悲観シナリオ**。基準6は**分析そのものが誤りだったときの話**で、別物として両方書く。

### アクションリストの合格ライン

| # | 基準 | 何をもって合格とするか |
|---|---|---|
| 1 | 優先度・実行主体・期限 | 3列とも埋まっていること。空欄が1つでもあれば不合格 |
| 2 | 実行主体の実在 | 実在の人・組織であること。「担当者」「チーム」のような架空の主体は不合格。自社側の実行なら誰かまで書く |
| 3 | 実行可能性 | リソース・権限・時間のいずれかが足りないアクションは、除外するか「前提: ◯◯が必要」と注記する |

### リスク・機会の合格ライン

| # | 基準 | 何をもって合格とするか |
|---|---|---|
| 1 | リスクの具体性 | 「何が起きるか」が事象として書かれていること。「失敗リスク」のような同語反復は不合格 |
| 2 | 優先順位化 | 発生確率と影響度が示され、その積で並んでいること |
| 3 | 悲観シナリオ | 1つ以上あり、そこで**何を諦めるか**まで書かれていること。「やや伸び悩む」で終わっているものは不合格 |

### 無視すること（no-fire list）

- 提言の中身への好み（「自分ならこうする」）。基準を満たしているなら通す
- 章立て・体裁の趣味
- 依頼スコープ外の論点の追加要求
- 既に決定済みとして記録されている方針への再提案

### 差し戻しの形式

```
判定: 不合格（6項目中2項目）
- [提言5] 「月8時間削減」の比較対象が全部手作業になっている。有能な担当者が
  スプレッドシートのテンプレでやれば既に3時間
  → テンプレ運用を基準に取り直し、削減効果を書き直す
- [提言6] 提言が外れる条件が書かれていない。楔全体が「競合は誰もこの
  ポジショニングを前面に出していない」という裏取り0件の断定に乗っている
  → その依存を文書内で名指しする
```

合格の場合も、何を見て合格としたかを1行残す。
