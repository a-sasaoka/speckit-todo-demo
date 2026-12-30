# バグ評価: 完了件数が2倍になり未完了件数が負数になる

- **Slug**: `completed-count-double`
- **Created**: `2026-12-30`
- **Source**: pasted text
- **Verdict**: `valid`
- **Severity**: `medium`（保存データや操作自体は壊れないが、`002-filter-and-counts` の主要要件 `FR-005`・`FR-006`・`SC-003` に直接違反し、完了1件で `完了（2）`・`未完了（-1）` のような明らかな誤表示が発生するため）

## Report (verbatim or summarized)

> TODOを1件だけ完了状態にしたのに、フィルタボタンの件数が「完了（2）」になり、「未完了」の件数も実際より少なく（1件だけ登録した場合は -1 に）表示されます。原因を調べて評価してください。
> ※まだコードは修正しないでください。

## Symptom

TODO を1件完了状態にすると、フィルタボタンの併記件数で「完了」が実際の2倍（例: 完了1件なら `完了（2）`）として計上され、その結果「未完了」の件数が実際より少なく（登録1件・完了1件の場合は `未完了（-1）` に）表示される。期待される挙動は、登録1件・完了1件のときに `すべて（1）` / `未完了（0）` / `完了（1）` と表示され、常に実際の件数および `すべて = 未完了 + 完了` が一致すること。

## Reproduction

1. `localStorage` キー `speckit-todo-demo.todos` が空の状態で `index.html` をブラウザで開く（初期表示は `すべて（0）` / `未完了（0）` / `完了（0）`）。
2. TODO を1件追加する（`すべて（1）` / `未完了（1）` / `完了（0）`）。
3. 追加した TODO の完了チェックボックスをオンにする。
4. フィルタボタンの件数が `すべて（1）` / `未完了（-1）` / `完了（2）` になることを確認する（複数件登録時でも完了 `k` 件に対して `完了（2k）`、`未完了（N - 2k）` となる）。

## Suspected Code Paths

- `index.html:466-478` (`getCounts()`) — 全 `todos` からフィルタボタンへ併記する件数を算出している関数。
- `index.html:470` (`completed += 2;`) — 完了1件につき `completed` を `1` ではなく `2` 加算している直接原因。
- `index.html:475` (`active: todos.length - completed`) — 誤って2倍になった `completed` を `todos.length` から差し引くため、`active` が実際より少なくなり（`todos.length < 2 * completedCount` のとき負数）、報告症状そのままを引き起こす。
- `index.html:506-518` (`renderFilters()`) — `getCounts()` の戻り値をそのままボタン文言（`${FILTER_LABELS[filter]}（${counts[filter]}）`）へ反映する呼び出し元。

> 補足: `grep` で `index.html` 内の `+=` を確認したところ、該当箇所は `470行目` の1箇所のみで、類似箇所はない。

## Root Cause Hypothesis

`index.html:470` の `getCounts()` 内で、完了項目を数える処理が `completed += 1;` ではなく `completed += 2;` になっていることが直接原因である（`confidence: high`）。`git diff index.html` でも、`completed += 1;` が `completed += 2;` に変更されていることを確認済み。なお `localStorage` の保存データや一覧描画（`getFilteredTodos()`）には影響しておらず、件数サマリー算出ロジックのみの不具合である。

## Proposed Remediation

**Preferred**: `index.html:470` の `completed += 2;` を `completed += 1;` に戻す（1行の最小差分修正）。これにより `completed` が実際の完了件数と一致し、475行目の `active: todos.length - completed` も自動的に実際の未完了件数と一致する（`0 <= active <= todos.length`、`all === active + completed`）。

**Alternatives**:
- `getCounts()` 内で `active` と `completed` を別々に `+1` して数える方法。負数になりにくいが、原因は `completed += 2;` の1行であり、既存設計（最小差分）を保つ観点では Preferred の方がシンプルで妥当。

**Files likely to change**:
- `index.html`（470行目のみ）

**Tests to add or update**:
- 本プロジェクトは憲法原則 II・IV により自動テスト基盤を持たないため、テストファイルは追加しない。
- 代わりに `specs/002-filter-and-counts/quickstart.md`（特に `1-2`・`1-4`・`1-5`・`1-6`）に沿った手動確認で、0件・1件登録して完了（`1 / 0 / 1`）・複数件混在（`k` 件完了時に `N / N-k / k`）・リロード後の件数一致を確認する。

## Risks & Considerations

- `localStorage` の保存データ形式・既存データには一切影響しない（移行不要）。
- 1行修正のため、既存機能（`001-todo-memo`・`002-filter-and-counts`）への副作用リスクは極めて低い。
- 修正後に完了件数が2倍にならないこと、未完了件数が負数にならないこと、および各フィルタ選択時の実際の表示件数とボタン併記件数が一致することを必ず確認する。

## Open Questions

なし（原因・影響範囲・修正方針ともに特定済み）。
