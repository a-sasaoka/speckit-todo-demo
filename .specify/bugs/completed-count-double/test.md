# バグ検証レポート: 完了件数が2倍になり未完了件数が負数になる

- **Slug**: `completed-count-double`
- **Tested**: `2026-12-30`
- **Assessment**: `./assessment.md`
- **Fix**: `./fix.md`
- **Result**: `verified`

## Summary

修正後の [index.html](../../../index.html)（470行目 `completed += 1;`）において、元の不具合（完了件数が2倍・未完了件数が負数になる現象）は再現せず、実ブラウザ（`file://` 直開き・ユーザー手動確認）とインメモリ検証の双方で件数表示・表示項目数・リロード復元が一致することを確認しました。

## Checks Performed

| Check | Command / Action | Result | Notes |
| --- | --- | --- | --- |
| Reproduction (post-fix / 実ブラウザ) | `file://` で `index.html` を直開きし、1件登録→完了、複数件混在でのフィルタ切替・追加・切替・削除・リロード確認（ユーザー手動確認） | `pass` | 1件完了で `すべて（1） / 未完了（0） / 完了（1）`、負数なし、コンソールエラーなし |
| Reproduction & regression (インメモリ) | `node -e`（実 `<script>` 抽出＋極小モック DOM / `localStorage` で再現・複数件混在・削除・空状態・リロードを検証） | `pass` | `VERIFICATION_OK`（`0/0/0` → `1/1/0` → `1/0/1` → `4/2/2` → `4/3/1` → `3/3/0` → リロード一致） |
| Code / diff check | `git diff index.html` および `grep -nE 'completed \+=|\bactive:' index.html` | `pass` | 余計な差分なし、`470: completed += 1;` / `475: active: todos.length - completed,` |
| Static safety check | `grep -niE 'innerhtml|insertadjacenthtml|document\.write|fetch\(|xmlhttprequest|websocket|https?://|aria-live|cdn' index.html` | `pass` | `STATIC_CHECK_OK`（禁止 API・外部 URL・`aria-live` 重複なし） |
| New / updated automated tests | なし（自動テスト基盤未導入） | `not-run` | 憲法原則 II・IV により自動テスト基盤は設けない方針のため |
| Lint / type-check | なし（設定・ツール未導入） | `not-run` | 憲法原則 II・IV によりリンター・型チェック基盤は設けない方針のため |

## Output Excerpts

```text
470:          completed += 1;
475:        active: todos.length - completed,
STATIC_CHECK_OK
VERIFICATION_OK
```

実ブラウザ手動確認（ユーザー報告）:
- 1件登録して完了にしたとき `すべて（1） / 未完了（0） / 完了（1）` と表示された
- 複数件（未完了・完了混在）でのフィルタ切替・追加・切替・削除・リロード後でも件数と表示が一致し、未完了件数が負数にならない
- コンソールエラーなし

## Residual Risks

- 憲法方針により自動テストがないため、将来 `getCounts()` を再度編集する際は同じ手動確認（1件完了・複数件混在・リロード後一致）が必要。
- ブラウザ種類別（Safari / Firefox / Edge 等）の網羅確認は本レポートでは未記録（ロジック起因の不具合でブラウザ依存はないが、`localStorage` や表示の微差は必要に応じて確認）。

## Recommendation

Close the bug — 実ブラウザでの再現確認およびコード・インメモリ検証の双方で修正が有効であり、回帰や副作用も見当たらないため、本バグ（`completed-count-double`）はクローズ可能です。
