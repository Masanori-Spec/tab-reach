# TabReach

[配布ZIPをダウンロード](./TabReach-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。以下のファイル名は展開した配布ZIP内のものです。


A local workbench for replacing index dividers in an existing paper binder. Give it the order of the tabs, your spare positions, and the routes people actually use. It returns a replacement ticket and names the first divider that hides each destination, before and after. **The page order stays fixed.**

**Start:** unzip the whole folder and open `index.html` in a modern browser. The two synthetic examples run without a server, installation, login, or network connection. Use **Open JSON** or **Edit plan JSON** for your binder. Change **Replacement limit** to explore a smaller budget, then **Compare layouts**. The selector under **Trace a jump** shows each intermediate tab in scanning order. Print the report or save its JSON. The exported report is an analysis result, not a replacement for the original input file. Keep a copy of the input JSON separately (copy an edited plan from the editor before closing); changes are held only in memory.

**Why this exists:** replacement of a single divider can expose one destination while hiding another. A plain index names destinations but does not express which opening you start from, the blockers along that route, or which available spare tabs to install. For context, [Avery dividers](https://www.avery.com/products/dividers/11432) and [Esselte indices](https://www.esselte.com/en-gb/products/filing--archiving/indices--dividers/esselte-colour-breeze-a4-indices-12-tabs--pp/) are physical products. This is a general planning model, not a claim of compatibility, uniqueness, measured savings or affiliation.

## Try the linked example

At the front cover, Agenda (Top) hides Orders (Top); Returns (Middle) is visible. The binder receives 8 visits to Orders and 5 to Returns. Moving Orders to Middle alone exposes Orders but hides Returns. With one Middle spare and one Low spare, swap Orders to Middle **and** Returns to Low: direct critical routes go from 1/2 to 2/2, direct visits from 5/13 to 13/13. Set the limit to 1 to see the tradeoff (one critical route, 8 direct visits). Open the two-way example for a jump starting at the back cover.

## Model and input

See `examples/linked.json` for a complete starter file and `examples/bidirectional.json` for routes starting inside the binder. All input is local UTF-8 JSON. Edit the arrays in place. Unknown fields are rejected.

- `lanes`: named positions down the exposed edge; each `{id,stock}` gives the number of **unused, compatible replacement dividers** at that position. Integer stock 0–36. Stock is not a capped count of installed dividers. Removing a divider never adds to stock.
- `tabs`: array in physical front-to-back order. Each has a unique `id`, its current `lane`, and `alternatives` (the lane IDs to which it can be replaced). Use `[]` to lock it. The present lane is always eligible at no cost; do not repeat it in alternatives. Exact case-sensitive IDs; up to 48 UTF-16 code units. `@front` and `@back` are reserved divider names.
- `jumps`: `{from,to,visits,critical}`. The source is a cover (`@front`, `@back`) or an opened divider; the target is a different divider. Combine repeated routes into one record. `visits` is an integer from 1 to 1,000,000; `critical` is true or false. Choose a consistent frequency period.
- Optional `maxChanges`: number of permitted replacements from zero to the number of tabs (default: all tabs); never permits extra stock.
- Both views assume you can read/use the destination tab from either side. Starting at a divider means it is already turned away. Search the intervening dividers strictly between source and destination, toward the destination. Only the **first** tab at the destination's lane blocks the view; others may also lie behind it. The source and destination cannot block themselves. An adjacent jump is always direct.
- Objective, lexicographically: maximize number of distinct directly visible **critical routes**; next maximize sum of visits over **all** direct routes; then minimize replacements. Critical status is not weighted by visits at the first stage. Total direct visits can fall to save a critical route. For remaining ties, dividers in front-to-back order prefer their current lane, then alternatives in the given order. The report shows one optimum; there may be others.

### Exact, within a bounded space

1–12 lanes, 1–36 dividers, 1–60 routes, 120,000 input bytes at the CLI/file/editor boundary. The product of per-divider choices (current plus alternatives with nonzero starting stock) must be ≤50,000, except that a zero replacement allowance has only one layout. This conservative bound is tested **before** global stock or change-budget pruning: a small positive cap does not necessarily bring a large example in bounds. Lock more tabs or remove alternatives if refused; the program never silently substitutes a heuristic. The solver enumerates each feasible layout with depth-first assignment and remaining-stock tracking, counts feasible layouts, and scores routes exactly. Worst case O(layouts × routes × dividers) at scoring, O(dividers + lanes + routes) working memory besides output/validated choices.

The geometry is discrete: identical protrusion and width, different lanes never overlap. No fan angle, transparency, cover lips, partial overlap, crowded labels, left/right-hand physics, vendor sizing, reordering, sheet thickness, serial lookup time or real-world time-saving estimate. Unknown or approximate overlaps require a physical mock-up. Locked lanes and permitted alternatives must reflect materials you actually have.

## CLI and tests

Node 20+ recommended; no npm install. From this directory:

    node cli.js examples/linked.json
    node cli.js --json examples/bidirectional.json
    node cli.js --json - < examples/linked.json
    npm test

The CLI accepts a file or standard input, returns 0 for success or 2 with a diagnostic for errors. Machine output includes before/after scores, feasible and raw layout counts, lane usage, final positions, and blocker IDs (`null` = direct).

`tests/core.test.js` compares 900 deterministic small binders against an independently implemented full mixed-radix enumerator. It counts stock and changes after a complete layout is built, finds blockers by sorting equal-position intermediates by distance from the opening, and compares winners, score, blocker IDs and feasible counts. Fixed tests cover linked changes, both directions and adjacency, critical-vs-frequency tradeoffs, validation, limits and actual CLI subprocesses. `tests/ui.test.js` executes the actual HTML entry scripts in a lightweight DOM harness and checks actions/data; it does not render CSS. Optional real-browser script: Python Playwright plus a locally installed Chromium, then `python3 tests/browser.py` (or set CHROMIUM_PATH). See `VERIFICATION.md` for what was actually run.

## 日本語ガイド

紙のバインダーで「今の開き位置から目的のタブが直接見えるか」を調べ、手持ちの予備仕切りでできる交換案を出します。ページを並べ替える必要はありません。

1. ZIPをすべて展開し、`index.html`を開きます。最初は架空の注文台帳です。「Edit plan JSON」で直接編集するか、「Open JSON」でファイルを開きます。ネット接続や登録は不要です。
2. `lanes` には上・中・下などの位置と未使用の予備枚数 `stock`、`tabs` には手前から順に仕切り名・現在位置・変更可能な位置を書きます。変更できない仕切りの `alternatives` は空配列です。取り外した仕切りは予備に足しません。
3. `jumps` に出発点（表紙は `@front`、裏表紙は `@back`、または開いた仕切り名）、目的地、一定期間の利用回数、重要かどうかを入力します。開いている仕切りそのものは遮りません。
4. 「Compare layouts」で比較します。最優先は直接見える重要経路の本数、次に全経路の直接見える利用回数、最後に交換枚数の少なさです。重要経路を優先した結果、利用回数の合計が減ることもあります。「Current」は現状、「Proposed」は提案後、「Behind」は最初に手前を遮る仕切りです。
5. 「Replacement ticket」が交換指示です。付属例は「Ordersを上→中」だけだと今度はReturnsが隠れます。「Returnsを中→下」も行うと重要な2経路が両方見え、直接届く利用が5/13から13/13になります。
6. 「Save report JSON」は結果の保存、「Print report」は紙への出力です。編集内容は自動保存されません。上限は12位置・36仕切り・60経路・5万候補（上限超過は計算せず明示）。タブの幅・角度・部分的な重なりまで再現するものではありません。実物で確認してから交換してください。

Synthetic sample data only. MIT license; see LICENSE.
