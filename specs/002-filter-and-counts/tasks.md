---

description: "フィルタ表示と件数表示（002-filter-and-counts）の最小差分タスク一覧"
---

# タスク一覧: フィルタ表示と件数表示

**Input**: `/specs/002-filter-and-counts/` 配下の設計ドキュメント

**Prerequisites**: [plan.md](./plan.md)（必須）、[spec.md](./spec.md)（必須）、[quickstart.md](./quickstart.md)（手動確認手順）、既存 [index.html](../../index.html)（`001-todo-memo`）

**Tests**: 憲法および方針に従い、自動テスト基盤や設定ファイルの作成タスクは含めない。確認は [quickstart.md](./quickstart.md) に沿った実ブラウザでの手動確認（新機能＋既存 `001-todo-memo` 回帰確認）で行う。

**Organization**: 既存の単一 `index.html` への最小限の差分のみとし、過剰に細分化せず見通しの良い全4タスクで構成する。`localStorage` スキーマ（`speckit-todo-demo.todos` / `version: 1`）や変更不要な既存関数（`loadTodos`・`saveTodos`・`createId`・`isValidTodoItem`・`renderMessages`・`handleAddTodo`・`handleToggleTodo`・`handleDeleteTodo`）は書き換えない。

## Format: `[ID] [P?] [Story] Description`

- **[P]**: 並列実行可能なタスク（別ファイルかつ未完了タスクに依存しない場合のみ付与）。本機能は全タスクが単一 `index.html` を対象とするため `[P]` タスクはない。
- **[Story]**: 対応するユーザーストーリー（`[US1]`・`[US2]`）。Foundational / Polish フェーズには付与しない。
- 各タスクに対象ファイルパスを明記する。

## Path Conventions

- リポジトリルート直下の既存 `index.html` のみ（新規ファイル・`src/`・`tests/`・設定ファイルは作成しない）。

---

## Phase 1: Foundational（フィルタUI骨格・スタイル・状態変数）

**目的**: 既存 `index.html` に、フィルタ切り替えバーのHTML骨格・最小CSS・一時状態変数を追加する。

- [ ] T001 既存 `index.html` の `#validation-message` 直後・`#empty-state` 直前にフィルタバー（`<div id="filter-bar" class="filter-bar" role="group" aria-label="表示フィルタ">` と `type="button"`・`data-filter="all|active|completed"`・`aria-pressed` を持つ3ボタン `すべて（0）` / `未完了（0）` / `完了（0）`）を追加し、最小限のインライン CSS（`.filter-bar`・`.filter-button`・`.filter-button.is-active`、折り返し `flex-wrap: wrap`、`focus-visible`）およびインライン `<script>` の定数 `FILTER_LABELS`、状態変数 `currentFilter = "all"`（永続化しない）、DOM 参照 `filterButtonEls` を日本語コメント付きで追加する (`index.html`)

**Checkpoint**: ブラウザで `index.html` を開き、既存画面の下に3つのフィルタボタンが表示されコンソールエラーがないこと。

---

## Phase 2: User Story 1 - 状態によるフィルタ表示を切り替える (Priority: P1) 🎯 MVP

**Goal**: 「すべて」「未完了」「完了」の切り替え、選択中状態の視覚・`aria-pressed` 表示、並び順の維持、および空状態メッセージ3パターンの出し分けを実現する。

**Independent Test**: 未完了と完了が混在するTODOを登録し、3つのフィルタを切り替えて表示対象・並び順・選択状態の見た目と `aria-pressed`・空状態メッセージ3パターンが期待通りに動作することを確認する（`quickstart.md` の `1-1`〜`1-3`）。

### Implementation for User Story 1

- [ ] T002 [US1] `index.html` に `getFilteredTodos()`、`getEmptyMessage()`（登録済み0件: `まだTODOはありません。上の入力欄から追加してください。`、登録あり・未完了0件: `未完了のTODOはありません。`、登録あり・完了0件: `完了済みのTODOはありません。`）、`renderFilters()`（まずは選択状態の `.is-active` と `aria-pressed` のみ更新）、`handleFilterChange(filter)`（`Object.prototype.hasOwnProperty.call(FILTER_LABELS, filter)` で検証し `currentFilter` 更新と `render()` のみ実行、`saveTodos()` やメッセージ消去は行わない）を追加する。さらに `render()` に `renderFilters();` を1行追加し、`renderTodos()` を `getFilteredTodos()` 基準の表示切替と `!hasVisibleTodos` 時の `emptyStateEl.textContent = getEmptyMessage()` へ最小変更し、`filterButtonEls` へ `click` リスナーを登録する (`index.html`)

**Checkpoint**: User Story 1 単体（フィルタ切り替えと空状態3パターン）が動作し、既存 `001-todo-memo` の操作を壊さずに確認できる。

---

## Phase 3: User Story 2 - 現在のTODO件数をひと目で確認する (Priority: P2)

**Goal**: 独立した件数行を置かず、フィルタ切り替えボタン自体に全角カッコ（スペースなし）で全TODO基準の件数（`すべて（N）` / `未完了（N）` / `完了（N）`）を即時表示する。

**Independent Test**: 0件状態から追加・完了切替・削除・フィルタ切替・再読み込みを行い、常に全TODO基準の併記件数が更新され `すべて = 未完了 + 完了` が一致することを確認する（`quickstart.md` の `1-1`・`1-2`・`1-4`〜`1-6`）。

### Implementation for User Story 2

- [ ] T003 [US2] `index.html` に `getCounts()`（全 `todos` から `{ all, active, completed }` を算出）を追加し、`renderFilters()` 内で各ボタンの `textContent` を全角カッコ（スペースなし）の `${FILTER_LABELS[filter]}（${counts[filter]}）` に更新するよう拡張する（既存ハンドラは書き換えず、`render()` 経由で初期表示および追加・切替・削除時に自動反映する） (`index.html`)

**Checkpoint**: フィルタ切り替え（US1）・併記件数（US2）に加え、既存ハンドラが `render()` を呼ぶことでフィルタ適用中の操作（US3）も自動的に整合して動作する。

---

## Phase 4: Polish & Manual Verification（実ブラウザ確認・回帰確認）

**目的**: 新機能（US1・US2・US3）と既存 `001-todo-memo` の回帰がないことを実ブラウザで確認する。

- [ ] T004 [quickstart.md](./quickstart.md) に沿って `index.html` をブラウザで直接開き（`file://`）、新機能（`1-1`〜`1-6`: 初期 `すべて（0）` と `aria-pressed`、フィルタ切替と並び順維持、空状態メッセージ3パターン、「完了」フィルタ中の新規追加とフィルタ維持［US3］、フィルタ中の完了切替・削除による即除外と同名混在［US3］、10件以上・20回以上操作での件数一致、リロード時のフィルタ初期化と `localStorage` スキーマ不変）および既存 `001-todo-memo` の回帰（`2-1`・`2-2`: 追加/空白除去/空案内/IME 3条件ガード/200文字制限/記号安全表示/「すべて」での位置維持と `完了`・`未完了` 文字表示/確認なし削除/破損データ未上書きと回復/`setItem` 失敗時の継続と `#storage-notice`・`#validation-message` 非干渉/フィルタ・件数継続）、コンソールエラーなしを確認し、問題があれば `index.html` を最小限修正して再確認する (`index.html`, `specs/002-filter-and-counts/quickstart.md`)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Foundational)**: 依存なし → `T001` から開始
- **Phase 2 (US1 / P1)**: `T001` 完了後 → `T002`（MVP 完成）
- **Phase 3 (US2 / P2)**: `T002` 完了後 → `T003`（US3 のフィルタ中操作整合は既存ハンドラの `render()` 呼び出しにより同時に成立）
- **Phase 4 (Polish)**: `T003` 完了後 → `T004`（新機能＋既存 `001` 回帰の手動確認）

### Parallel Opportunities

- 全タスクが単一 `index.html` への差分変更であるため、並列実行（`[P]`）の機会はない。`T001` → `T004` の順に実施する。

---

## Implementation Strategy

### MVP First（User Story 1 まで）

1. `T001` でフィルタバーの骨格・最小CSS・状態変数を追加する。
2. `T002`（US1）でフィルタ切り替えと空状態3パターンを完成させ、単体動作確認する。

### Incremental Delivery

3. `T003`（US2）でフィルタボタンへの全角カッコ併記件数を追加する（既存ハンドラの書き換えゼロで US3 も連携完了）。
4. `T004` で [quickstart.md](./quickstart.md) の新機能確認＋既存 `001-todo-memo` 回帰確認をすべて実施する。

## Notes

- 既存 `localStorage` スキーマ（`speckit-todo-demo.todos` / `version: 1`）および `loadTodos`・`saveTodos`・`createId`・`isValidTodoItem`・`renderMessages`・`handleAddTodo`・`handleToggleTodo`・`handleDeleteTodo` は変更しない。
- `#storage-notice` は `role="status"` のみ、`#validation-message` は `role="alert"` のみを維持し、`aria-live` は重複させない。
- フィルタ切り替えで `storageNotice`・`validationMessage` を変更・消去しない。
- 自動テスト基盤・ビルドツール・外部ライブラリ・設定ファイルは追加しない（憲法原則 II・IV）。
