# バグ修正レポート: 完了件数が2倍になり未完了件数が負数になる

- **Slug**: `completed-count-double`
- **Fixed**: `2026-12-30`
- **Assessment**: `./assessment.md`
- **Status**: `applied`

## Summary

[index.html](../../../index.html) の `getCounts()` 内（470行目）で完了件数を `completed += 2;` としていた誤りを `completed += 1;` に修正し、完了件数・未完了件数が実際の TODO 件数および `すべて = 未完了 + 完了` と一致するようにしました。

## Changes

| File | Change | Notes |
| --- | --- | --- |
| `index.html` | modified | 470行目の `completed += 2;` を `completed += 1;` に修正（1行のみ） |

## Diff Highlights

```diff
       for (const todo of todos) {
         if (todo.completed) {
-          completed += 2;
+          completed += 1;
         }
       }
```

## Tests Added or Updated

- 自動テストファイルの追加なし（憲法原則 II・IV および `assessment.md` の方針に従い、テスト基盤は追加せずインメモリ検証と手動確認で検証）。

## Local Verification

- Commands run:
  - `git diff index.html` → 出力なし（`completed += 2;` の差分が解消され、基準コミットと一致）
  - `node -e`（インライン `<script>` 構文チェック＋極小モック DOM / `localStorage` での検証）→ `COUNT FIX CHECK PASSED`
    - 0件時: `すべて（0） / 未完了（0） / 完了（0）`
    - 1件追加後: `すべて（1） / 未完了（1） / 完了（0）`
    - 1件完了後: `すべて（1） / 未完了（0） / 完了（1）`
    - 3件中2件完了時・リロード復元後: `すべて（3） / 未完了（1） / 完了（2）`
- Manual checks: 未実施（後続の `/speckit-bug-test` または実ブラウザで `specs/002-filter-and-counts/quickstart.md` を確認予定）

## Deviations from Assessment

なし（`assessment.md` の Preferred 修正方針通りに1行のみ修正）。

## Follow-ups

- `/speckit-bug-test slug=completed-count-double` を実行し、実ブラウザでの回帰確認を含めて修正完了を検証する。
