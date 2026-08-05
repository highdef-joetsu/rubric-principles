# Example rubric — research and analysis output

A rubric for grading what a research agent returns. Generalised from production use.
Read [`../README.md`](../README.md) first — this file is an application of those seven principles, not a standalone standard.

---

## EN

### 0. The request is canonical — do not rewrite or summarise it

- Preserve the requester's wording **verbatim** and hand the identical string to every sub-agent.
- A sub-agent that rephrases the query has started a different investigation.
- Keep "the request (original)" and "output requirements (destination, citation format, structure)" in separate blocks. Mixing them contaminates the original.

### 1. Count independent originators, not sources

One press release syndicated across five outlets is **one** source, not five.

- Assign an **independence cluster** to each source. Anything tracing to the same announcement, study, or original article shares a cluster.
- Signs of syndication: figures match exactly / identical phrasing / the same person's same quote / a distribution-service byline / "according to X" pointing at the same X.
- **Pass line: 3 or more independent clusters.** Three sources in one cluster is a fail.
- The report must state `n independent / m collected`.

*(Principle 1: countable. Principle 4: the shortcut — "I found five links" — is named and disqualified.)*

### 2. Only quote what survived comparison against the original

- Anything in quotation marks, and every specific figure, must exist **character-for-character** in the retrieved original.
- Quoting from memory or from a summary is prohibited. If it cannot be matched, delete it or drop the quotation marks and label it a paraphrase.
- Official statistics need document name, year, and table number (page, for a PDF).
- For figures published a while ago, check for a revised or updated release before using them.

### 3. Search for disconfirming evidence at least once, explicitly

- Do not finish on confirming searches alone. Run at least one pass on "X failure", "X problems", "X criticism", "X withdrawal".
- **If nothing turns up, write "searched for disconfirming evidence; none found."** Silence must not be indistinguishable from not having looked.
- In competitive analysis, separate first-party announcements from third-party assessment.

*(Principle 2: silence cannot buy a pass.)*

### 4. Work down the source hierarchy — do not substitute a lower tier

| Tier | What |
|---|---|
| 1 Official primary | Government statistics portals, ministry publications, regional and municipal statistics and plans, procurement notices, official gazettes, corporate registries, published financial statements |
| 2 Party primary | The company's own announcements, investor relations, careers pages, price lists, terms of service |
| 3 Near-primary | Trade association material, trade press, your own on-site observation |
| 4 Secondary | Newspapers and general media |
| 5 Reference only | Aggregator sites, personal blogs, AI-generated summaries — **never sufficient on their own** |

For topics needing academic grounding, hit the scholarly indexes before tier 1.

### 5. Post-completion changes are patches only — no regeneration

- Fix only the passage that was flagged. Do not regenerate the whole document.
- Reason: regeneration silently alters passages nobody objected to, and breaks quotations that had already passed original-text comparison.
- If the problem is too large to patch, do not rewrite unilaterally — report it as structural and ask.

### 6. Downstream must not conclude from upstream summaries alone

The structural hole in any `research → analysis → strategy` chain: original-text comparison (criterion 2) only ever binds the first stage. Everything downstream builds on summaries it never verified.

- **Summaries narrow the search space. They are not grounds for a conclusion.**
- Before any non-trivial judgement (investment, entry, exit, pricing, contract terms, technology selection), **open at least one primary source yourself**.
- If a summary and a primary source disagree, **the primary source wins.** Keep both and describe the difference — do not quietly drop one.
- List **what you personally opened** at the end of the deliverable. Only things you fetched by specifying a URL or file path count. Things that merely appeared in a summary handed to you do not.
- **Pass line: at least one self-opened primary source per non-trivial judgement.** An empty list is a fail regardless of what was concluded.

### Rejection format

```
Verdict: FAIL (2 of 7)
- [Criterion 1] 2 independent clusters, 3 required. Three sources trace to the same
  press release → add one from a different originator.
- [Criterion 6] "What I opened" is empty, but the deliverable recommends entering the
  market → open the primary source behind the market-size figure and cite it.
```

A pass verdict also gets one line stating what was inspected.

### No-fire list

Do not raise these. Before raising anything, ask which criterion it falls under; if none, stay quiet.

- Wording and word-order preferences
- Rough edges in sections this revision did not touch
- Requests for chapters that were never in scope
- Stylistic inconsistencies not covered by an explicit style rule

### A note on tool permissions

The agent that reads untrusted external web pages should not hold shell execution. If it hits a prompt injection, the blast radius stays inside search-fetch-report. Ledger writes and file edits belong to a different agent.

---

## 日本語

### 原則0: 依頼文は正本。改変も要約もしない

- 依頼文を**逐語のまま**保持し、全サブエージェントに同じ文言で渡す。
- 自分の解釈でクエリを言い換えたサブエージェントは、別の調査を始めている。
- 「調査依頼（原文）」と「出力要件（保存先・引用形式・章立て）」は別枠で渡す。混ぜると原文が汚れる。

### 原則1: ソースは「本数」でなく「独立した発信元の数」で数える

プレスリリース1本が5媒体に転載されたものは、5件ではなく**1件**。

- 各ソースに**独立クラスタ**を割り当てる。同一の発表・調査・元記事に由来するものは同一クラスタ。
- 転載を見抜く手掛かり: 数値が完全一致／言い回しが同一／同じ人の同じコメント／配信サービスの表記／「〜によると」の参照先が同じ。
- **合格ライン: 独立クラスタ3件以上。** 「ソース3件」でも同一クラスタなら不合格。
- レポートに `独立ソース n 件 / 収集 m 件` を明記する。

### 原則2: 引用は原文照合を通ったものだけ出せる

- 「」で括った文、および具体的な数値は、取得した原文に**一字一句**存在すること。
- 記憶や要約からの引用は禁止。照合できないものは削除するか、括弧を外して「要旨」と明示する。
- 公的統計は「資料名・年次・表番号（PDFならページ）」まで書く。
- 発表から時間が経った数値は、訂正版・更新版の有無を確認してから使う。

### 原則3: 反証を必ず1回は明示的に探す

- 順張りの検索だけで終えない。「◯◯ 失敗」「◯◯ 課題」「◯◯ 批判」「◯◯ 撤退」で最低1回検索する。
- **見つからなかった場合も「反証を探したが否定材料は出なかった」と書く。** 探していないのと同じ扱いにしない。
- 競合分析では、自社発表と第三者評価を必ず分けて記載する。

### 原則4: 情報源の階層。上から順に当たる

上位で取れるものを下位で代用しない。

| 階層 | 中身 |
|---|---|
| 1 公的一次 | 政府統計ポータル・各省庁資料・都道府県／市区町村の統計と計画・入札公告・官報・法人登記情報・決算公告 |
| 2 当事者一次 | 企業の公式発表・投資家向け情報・採用ページ・価格表・規約 |
| 3 準一次 | 業界団体資料・業界紙・現地実査・自分の観測 |
| 4 二次 | 新聞・一般メディア |
| 5 参考 | まとめサイト・個人ブログ・生成AIの要約 ← **単独では根拠にしない** |

学術的な裏取りが要るテーマは、階層1の前に学術データベースに当たる。

### 原則5: 完成後の修正はパッチのみ。作り直し禁止

- 指摘された箇所の差し替えだけ。全文を再生成しない。
- 理由: 再生成は指摘のない箇所まで静かに変わり、原文照合を通したはずの引用が壊れる。
- パッチに収まらない場合は勝手に書き直さず、「構造的な問題」として報告し判断を仰ぐ。

### 原則6: 下流は上流の要約だけで結論を出さない

`調査 → 分析 → 戦略` の連鎖に構造的な穴がある。原文照合（原則2）は最初の段にしか効かず、下流は自分で検証していない要約の上に結論を積める。

- **要約は探索範囲を絞るためだけに使う。最終判断の根拠にしない。**
- 非自明な判断（投資・参入・撤退・価格・契約条件・技術選定）の前に、**それを支える一次資料を最低1本、自分で開く**。
- 要約と一次資料が食い違ったら、**一次資料を採る。** 握り潰さず両方を残して差分を書く。
- 成果物末尾に「**自分で開いたもの**」を列挙する。自分がURL・ファイルパスを指定して取得したものだけが対象。渡された要約に載っていただけのものは書かない。
- **合格ライン: 非自明な判断1件につき、自分で開いた一次資料1本以上。** 列挙が空なら不合格。

### 差し戻しの形式

```
判定: 不合格（7項目中2項目）
- [原則1] 独立クラスタが2件（必要3件）。3本が同一プレスリリース由来
  → 別の発表元から1件追加
- [原則6] 「自分で開いたもの」が空なのに参入を推奨している
  → 市場規模の数値の一次資料を自分で開き、出所を書く
```

合格の場合も、何を見て合格としたかを1行残す。

### 無視すること（no-fire list）

以下を差し戻し理由に挙げない。挙げる前に「これは上のどの基準に当たるか」を自問し、当たらなければ黙る。

- 好みの範囲の言い回し・語順
- 今回の修正が触っていない既存箇所の粗
- 依頼スコープ外の章の追加要求
- 明文の表記規定が無い表記ゆれ

### ツール権限についての注記

信頼できない外部Webページを読むエージェントに、シェル実行権限を持たせない。プロンプトインジェクションを踏んだときの影響範囲を、検索・取得・報告に限定できる。台帳への追記やファイル編集は別のエージェントの仕事にする。
