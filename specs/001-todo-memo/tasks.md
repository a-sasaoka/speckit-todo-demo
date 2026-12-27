---

description: "シンプルなTODOメモアプリ（単一 index.html）の実装タスク一覧"
---

# タスク一覧: シンプルなTODOメモ

**Input**: `/specs/001-todo-memo/` 配下の設計ドキュメント

**Prerequisites**: [plan.md](./plan.md)（必須）、[spec.md](./spec.md)（必須）、[quickstart.md](./quickstart.md)（手動確認手順）

**Tests**: 憲法および方針に従い、自動テスト基盤や設定ファイルの作成タスクは含めない。確認は [quickstart.md](./quickstart.md) に沿ったブラウザ手動確認で行う。

**Organization**: 成果物がルート直下の単一 `index.html` のみであるため、過剰に細分化せず見通しの良い最小限のタスク（全8件）をユーザーストーリー順（P1 → P2 → P3）に整理している。

## Format: `[ID] [P?] [Story] Description`

- **[P]**: 並列実行可能なタスク（別ファイルかつ未完了タスクに依存しない場合のみ付与）。本機能は全タスクが単一 `index.html` を対象とするため `[P]` タスクはない。
- **[Story]**: 対応するユーザーストーリー（`[US1]`〜`[US4]`）。Setup / Foundational / Polish フェーズには付与しない。
- 各タスクに対象ファイルパスを明記する。

## Path Conventions

- リポジトリルート直下の `index.html` のみ（`src/`・`tests/`・設定ファイルは作成しない）。

---

## Phase 1: Setup（基本構造の作成）

**目的**: 外部依存ゼロの単一 `index.html` の骨格・日本語UI構造・基本スタイルを作成する。

- [X] T001 ルート直下に `index.html` を作成し、`<html lang="ja">`・UTF-8・viewport、基本レイアウト用インライン `<style>`（長文200文字の折り返し `min-width: 0` / `overflow-wrap: anywhere`、操作要素の `flex-shrink: 0`、完了時の取り消し線・文字色低下スタイル、状態文字バッジのスタイル）、HTML骨格（`#storage-notice`［`role="status"` のみ・`hidden`］、`#todo-form`［`novalidate`・ラベル `やること`・`#todo-input` (`maxlength="200"`)・`#add-button`］、`#validation-message`［`role="alert"` のみで `aria-live` は重複させない・`hidden`］、`#empty-state`、`#todo-list`）、およびインライン `<script>` の骨格を日本語コメント付きで記述する (`index.html`)

---

## Phase 2: Foundational（共通基盤）

**目的**: 全ユーザーストーリーが共有する定数・状態変数・安全な ID 生成・メッセージ描画基盤を用意する。

**⚠️ CRITICAL**: Phase 3 以降のタスクはすべて本フェーズ完了後に着手する。

- [X] T002 `index.html` のインライン `<script>` に、定数（`STORAGE_KEY = "speckit-todo-demo.todos"`、`STORAGE_VERSION = 1`、`MAX_LENGTH = 200`）、状態変数4つ（`todos`・`isComposing`・`storageNotice`・`validationMessage`）、安全な ID 生成 `createId()`（`typeof crypto !== "undefined" && typeof crypto.randomUUID === "function"` で存在判定し非対応環境はフォールバック文字列を返す）、`#storage-notice` と `#validation-message` を独立して `textContent` 更新する `renderMessages()`、および共通の `render()`（初期空状態表示を含む）を実装する (`index.html`)

**Checkpoint**: ブラウザで `index.html` を開き、日本語UIと空状態が表示されコンソールエラーがないこと。

---

## Phase 3: User Story 1 - TODOを追加して一覧で確認する (Priority: P1) 🎯 MVP

**Goal**: 空状態案内、TODOの追加（ボタン・非変換 Enter・前後空白除去・先頭表示・入力欄クリア）、空入力案内表示、200文字上限、記号の安全表示を実現する。

**Independent Test**: 初期状態（0件）で開き、空入力・空白のみ・日本語 IME 変換確定 Enter・前後空白付き入力・複数件追加・200文字入力・記号入り文字列（`<重要> 買い物 & 掃除`）を試して、一覧表示と入力案内が期待通りに動作することを確認する（`quickstart.md` の 1-1・1-2・2-1〜2-4）。

### Implementation for User Story 1

- [X] T003 [US1] `index.html` に `renderTodos()` を実装し、`todos.length === 0` の空状態表示切替と、`replaceChildren()`・`DocumentFragment`・`document.createElement`・`textContent` のみによる安全な一覧描画（`innerHTML` 不使用）を追加する。各 `<li>` には完了切替チェックボックス、文字で判別できる状態表示（初期は `未完了`）、内容 `<span>`、削除ボタンのDOM構造を含める (`index.html`)
- [X] T004 [US1] `index.html` に `handleAddTodo()` とフォーム入力イベント（`compositionstart` / `compositionend`、`keydown` での `event.isComposing || isComposing || event.keyCode === 229` ガード、`submit` での `isComposing` ガード、`input` での `validationMessage` クリア）を実装する。`trim()` 後の空チェック（追加ボタンは常に有効、`#storage-notice` には干渉せず `validationMessage` のみ表示）、`MAX_LENGTH` 超過チェック、配列先頭追加（`todos.unshift(...)`）、入力欄クリア、および再描画を接続する (`index.html`)

**Checkpoint**: User Story 1 単体で MVP（追加と一覧表示）が動作し、ブラウザ上で独立して確認できる。

---

## Phase 4: User Story 2 - TODOの完了 / 未完了を切り替える (Priority: P2)

**Goal**: 任意のTODOを1操作で完了 / 未完了に切り替え、一覧内の位置を変えず見た目と文字の両方で状態を判別可能にする。

**Independent Test**: 2件以上のTODOを追加し、先頭の項目を完了 → 未完了へ切り替えて、位置が変わらずチェック状態・取り消し線・文字表示（「完了 / 未完了」）が正しく変化し他項目に影響がないことを確認する（`quickstart.md` の 1-3）。

### Implementation for User Story 2

- [X] T005 [US2] `index.html` に `handleToggleTodo(id)` と完了チェックボックスの `change` イベント連携（`aria-label` に項目内容と操作意図を反映）を実装し、配列の位置を変えずに対象項目の `completed` を反転し、視覚表現（チェック状態・取り消し線・文字色）に加えて文字でも `完了` / `未完了` の両方が判別できるように `renderTodos()` を仕上げる (`index.html`)

**Checkpoint**: User Story 1 と User Story 2 が独立して動作し、位置維持のまま完了 / 未完了の切り替えができる。

---

## Phase 5: User Story 3 - ページを開き直しても内容と状態が残る (Priority: P2)

**Goal**: `localStorage`（`speckit-todo-demo.todos`、`version: 1`）への自動保存・復元、破損データや保存不可・書き込み失敗時の安全な継続と `#storage-notice` 表示（`#validation-message` と非干渉）を実現する。

**Independent Test**: 10件以上のTODOで追加・切替を行ってリロード復元を確認し、さらに破損 JSON・不正 `version`・不正項目・重複 `id` の読み込み（初期未上書き＋次回変更で回復）、書き込み失敗シミュレーション、空入力案内との非干渉を確認する（`quickstart.md` の 1-5・3-1〜3-3）。

### Implementation for User Story 3

- [X] T006 [US3] `index.html` に `isValidTodoItem(item)`（型・必須制約・`text` 長・`id` 重複チェックを含む）、`loadTodos()`、`saveTodos()` を実装し、初期化処理（`loadTodos()` → `render()`）および `handleAddTodo()`・`handleToggleTodo(id)` の保存呼び出しへ接続する。`try/catch` で読み書きを保護し、破損データ読み込み時は `localStorage` を上書きせず `todos = []` と `storageNotice` を設定、書き込み成功時のみ `storageNotice` をクリア、書き込み失敗時は画面状態を維持したまま `storageNotice` を設定する (`index.html`)

**Checkpoint**: 追加・完了切替が再読み込み後に100%復元され、破損データや書き込み失敗時にも停止せず注意メッセージが独立して表示される。

---

## Phase 6: User Story 4 - 不要になったTODOを削除する (Priority: P3)

**Goal**: 任意のTODOを1操作・確認ダイアログなしで即座に削除し、同名TODOでも対象1件だけを除外・保存して全件削除時には空状態表示へ戻るようにする。

**Independent Test**: 同名TODO（うち1件完了）を含む複数件を登録して片方だけを削除し、対象のみが消えること・リロード後も復活しないこと・全件削除後に空状態表示になることを確認する（`quickstart.md` の 1-4・1-5）。

### Implementation for User Story 4

- [X] T007 [US4] `index.html` に `handleDeleteTodo(id)` と削除ボタンの `click` イベント連携（`aria-label` に項目内容を含める）を実装し、確認ダイアログなしで対象 `id` のみを `filter` で除外、`saveTodos()` で永続化、再描画（0件時は `#empty-state` 表示）する (`index.html`)

**Checkpoint**: 全ユーザーストーリー（US1〜US4）がすべて動作する。

---

## Phase 7: Polish & Cross-Cutting Concerns（仕上げ・手動確認）

**目的**: ブラウザ手動確認により全要件・エッジケース・異常系とコードのシンプルさを最終検証する。

- [X] T008 [quickstart.md](./quickstart.md) に沿って `index.html` をブラウザで直接開き（`file://`）、正常系（初回空状態・追加/先頭表示/前後空白除去・完了切替の位置維持と「完了 / 未完了」文字表示・同名削除・10件以上のリロード復元・全削除後リロード）、入力・表示境界（空入力案内と消去・IME変換確定 Enter・200文字上限と折り返し・記号の安全表示）、異常系（破損データ未上書きと次回変更での回復・書き込み失敗時の継続・`#storage-notice` と `#validation-message` の非干渉）、およびコンソールエラーなしを確認し、問題があれば `index.html` を修正して再確認する (`index.html`, `specs/001-todo-memo/quickstart.md`)

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: 依存なし → `T001` から開始
- **Phase 2 (Foundational)**: `T001` 完了後 → `T002`
- **Phase 3 (US1 / P1)**: `T002` 完了後 → `T003` → `T004`（MVP 完成）
- **Phase 4 (US2 / P2)**: `T004` 完了後 → `T005`
- **Phase 5 (US3 / P2)**: `T005` 完了後 → `T006`
- **Phase 6 (US4 / P3)**: `T006` 完了後 → `T007`（削除に `saveTodos()` を接続するため US3 後に配置）
- **Phase 7 (Polish)**: `T007` 完了後 → `T008`（最終手動確認）

### Parallel Opportunities

- 全タスクがルート直下の単一 `index.html` を編集するため、ファイル競合を避ける観点から並列実行（`[P]`）の機会はない。`T001` から `T008` まで順番に進めることで変更差分が追いやすくなる。

---

## Implementation Strategy

### MVP First（User Story 1 まで）

1. `T001`・`T002` で単一 `index.html` の骨格と共通基盤を作成する。
2. `T003`・`T004`（US1）を完了し、ブラウザで追加・一覧表示・入力制御を確認する（最小 MVP）。

### Incremental Delivery

3. `T005`（US2）で完了 / 未完了の切り替え（位置維持＋文字表示）を追加して確認する。
4. `T006`（US3）で `localStorage` 永続化・破損データ耐性・書き込み失敗時の注意表示を追加して確認する。
5. `T007`（US4）で削除機能を追加し、`T008` で [quickstart.md](./quickstart.md) の全項目を通して最終確認する。

## Notes

- 自動テスト基盤・ビルドツール・外部ライブラリ・設定ファイルは追加しない（憲法原則 II・IV）。
- `#validation-message` の aria 属性は重複を避け `role="alert"` のみとする（`#storage-notice` も `role="status"` のみ）。
- `createId()` は `typeof crypto !== "undefined" && typeof crypto.randomUUID === "function"` で安全に判定する。
- 状態表示はチェック状態・見た目だけでなく、`完了` / `未完了` の両方を文字で判別できるようにする。
- すべての UI 文言・コードコメント・ドキュメントは日本語で記述する（憲法原則 I）。
