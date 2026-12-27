# 実装計画書: フィルタ表示と件数表示

**Branch**: `002-filter-and-counts`（現在の作業ブランチ: `main`） | **Date**: 2026-12-28 | **Spec**: [spec.md](./spec.md)

**Note**: 本計画は既存の単一 `index.html`（`001-todo-memo`）を最小限の差分で拡張するための設計ドキュメントです。小規模な学習用アプリのため、余分な設計ドキュメント（`research.md`・`data-model.md`・`contracts/`）は作成せず、必要な設計判断を本ファイルに集約しています。

## Summary

既存のTODOメモアプリ（ルート直下の単一 `index.html`）に対し、「状態によるフィルタ切り替え（`すべて` / `未完了` / `完了`）」と「フィルタボタン自体への件数併記（例: `すべて（3）` / `未完了（2）` / `完了（1）`）」を追加する。`localStorage` の既存データ形式（`speckit-todo-demo.todos` / `version: 1`）は一切変更せず、フィルタ選択はメモリ上の状態変数のみ（再読み込み時は「すべて」に戻る）で管理する。既存ハンドラ（追加・切替・削除・保存・異常系・メッセージ非干渉・IME判定・200文字制限・安全DOM描画）は無変更で維持し、描画まわりへの最小追加のみで実装する。

## Technical Context

**Language/Version**: 標準 HTML5 / CSS3 / JavaScript（ES2020 以降、既存 `index.html` と同じ）

**Primary Dependencies**: なし（外部ライブラリ・CDN・Webフォント・アイコン・ビルドツール不使用）

**Storage**: 既存の `localStorage`（キー名: `speckit-todo-demo.todos`、`version: 1`）を**スキーマ変更なし**で継続利用。フィルタ選択状態は永続化しない。

**Testing**: 自動テスト基盤は設けない。`index.html` をブラウザで直接開いて行う手動確認（手順は [quickstart.md](./quickstart.md) を参照）

**Target Platform**: 最新の主要デスクトップブラウザ（Chrome、Safari、Edge、Firefox 等）、`file://` プロトコル直開き対応

**Project Type**: 既存単一ファイル Web ミニアプリの差分拡張

**Performance Goals**: フィルタ切り替え・追加・切替・削除に伴う一覧および併記件数の更新が1秒未満で反映されること（`SC-002`）

**Constraints**: 既存 `001-todo-memo` の全振る舞いと保存データ互換性を維持すること、全 UI・コメント・ドキュメントを日本語で記述すること、大規模リファクタリング・ファイル分割・設定ファイル追加の禁止

**Scale/Scope**: 個人1名の日常メモ（数十件〜百件程度を想定）、ルート直下 `index.html` のみへの最小差分拡張

## Constitution Check

*GATE: 設計前（Phase 0 相当）および設計後（Phase 1 相当）の両時点で確認。*

| 原則 | 設計前 | 設計後 | 確認内容 |
| --- | --- | --- | --- |
| I. 日本語ファースト | 合格 | 合格 | 計画書・手順書・追加UI文言（フィルタ・件数・空状態案内）・コードコメントをすべて日本語で記述（識別子・属性名は英語）。 |
| II. 標準技術のみ・外部依存ゼロ | 合格 | 合格 | 既存 `index.html` の標準 HTML/CSS/JS のみで拡張。外部依存・CDN・ビルドツールなし。 |
| III. LocalStorage完結・外部通信なし | 合格 | 合格 | 既存キー `speckit-todo-demo.todos` と `version: 1` JSON 構造を維持し、外部通信や新キー追加なし。 |
| IV. シンプルさ優先・過剰設計の禁止 | 合格 | 合格 | クラス分割やファイル分割を行わず、1変数と小関数数個の追加のみ。`research.md` / `data-model.md` / `contracts/` を省略。 |
| V. 初心者でも再現しやすい変更・確認手順 | 合格 | 合格 | 新機能確認と既存 `001-todo-memo` 回帰確認を [quickstart.md](./quickstart.md) に手順化。 |

## Project Structure

### Documentation (this feature)

```text
specs/002-filter-and-counts/
├── spec.md              # 機能仕様書（確定済み）
├── checklists/
│   └── requirements.md  # 仕様品質チェックリスト
├── plan.md              # 本ファイル（差分設計・文言定義・互換方針を統合）
├── quickstart.md        # 新機能確認＋既存001回帰確認の手動ガイド
└── tasks.md             # /speckit-tasks で作成予定（本コマンドでは未作成）
```

> 省略した成果物と理由:
> - `research.md`: 技術上の未解決事項（`NEEDS CLARIFICATION`）がなく、既存 `index.html` 上の最小拡張であるため省略。
> - `data-model.md`: 永続化データ形式の変更がなく、追加状態はメモリ上の `currentFilter` 1変数と派生件数のみであるため省略。
> - `contracts/`: 外部 API・CLI・通信インターフェースを持たないローカル完結アプリのため省略。

### Source Code (repository root)

```text
/
└── index.html           # 既存の単一アプリ本体（最小限の差分で拡張）
```

**Structure Decision**: 既存 `index.html` のみを編集対象とし、新規ソースファイル・設定ファイル・テストディレクトリは作成しない。

## Detailed Design（既存 `index.html` への最小差分）

### 1. 互換性・永続化方針（スキーマ変更なし）

- `localStorage` の保存キー名 `speckit-todo-demo.todos` および JSON 構造 `{ version: 1, items: [{ id, text, completed, createdAt }] }` は**一切変更しない**。
- `loadTodos()`・`saveTodos()`・`isValidTodoItem()`・`createId()`（`typeof crypto !== "undefined" && typeof crypto.randomUUID === "function"`）は無変更で維持する。
- フィルタ選択状態は永続化せず、メモリ上の変数 `let currentFilter = "all";` のみで管理する。ページを開き直した際は常に `"all"`（`すべて`）へ戻る（`FR-013`）。

### 2. 追加する UI・表記・空状態メッセージ仕様

- **配置**: `#validation-message` の直後、`#empty-state` の直前にフィルタ切り替えバーを配置する。独立した件数サマリー行は置かない（`FR-005`）。
- **HTML 構造**:
  ```html
  <div id="filter-bar" class="filter-bar" role="group" aria-label="表示フィルタ">
    <button type="button" class="filter-button is-active" data-filter="all" aria-pressed="true">すべて（0）</button>
    <button type="button" class="filter-button" data-filter="active" aria-pressed="false">未完了（0）</button>
    <button type="button" class="filter-button" data-filter="completed" aria-pressed="false">完了（0）</button>
  </div>
  ```
- **件数カッコの表記**: 日本語UIと `spec.md` の記載に合わせ、**全角カッコ `（` `）`（スペースなし）** で統一する。
  - `すべて（${counts.all}）`
  - `未完了（${counts.active}）`
  - `完了（${counts.completed}）`
- **選択状態の判別**:
  - 視覚表現: 選択中ボタンに `.is-active` クラスを付与し、背景色・文字色・枠線色で非選択ボタンとひと目で区別できるようにする。
  - 状態属性: 選択中は `aria-pressed="true"`、非選択は `aria-pressed="false"` を設定する。
- **空状態メッセージ3パターン**（`#empty-state` に `textContent` で描画、`FR-004`）:

| 条件 | 表示文言 |
| --- | --- |
| 登録済み TODO が0件（`todos.length === 0`、どのフィルタでも優先） | `まだTODOはありません。上の入力欄から追加してください。` |
| 登録済みが1件以上あり、`currentFilter === "active"` で表示対象が0件 | `未完了のTODOはありません。` |
| 登録済みが1件以上あり、`currentFilter === "completed"` で表示対象が0件 | `完了済みのTODOはありません。` |

> 補足: `完了` フィルタ表示中かつ登録済み0件の状態で新規TODO（未完了）を1件追加すると、`todos.length === 1`・表示対象0件となるため、空状態文言は `まだTODOはありません。…` から `完了済みのTODOはありません。` へ自然に切り替わる（併記件数は `すべて（1）` / `未完了（1）` / `完了（0）` へ即更新）。

### 3. JavaScript 最小差分設計

**既存から変更しない要素・関数**:
- 定数 `STORAGE_KEY` / `STORAGE_VERSION` / `MAX_LENGTH`
- 状態変数 `todos` / `isComposing` / `storageNotice` / `validationMessage`
- 関数 `createId()` / `isValidTodoItem()` / `loadTodos()` / `saveTodos()` / `renderMessages()` / `handleAddTodo()` / `handleToggleTodo()` / `handleDeleteTodo()`
- イベント処理 `compositionstart` / `compositionend` / `keydown`（3条件ガード `event.isComposing || isComposing || event.keyCode === 229`） / `input` / `submit`（`isComposing` ガード）
- `#storage-notice`（`role="status"` のみ）・`#validation-message`（`role="alert"` のみ）の独立表示・非干渉

**追加する要素**:

| 追加要素 | 種別 | 役割 |
| --- | --- | --- |
| `FILTER_LABELS` | 定数 | `{ all: "すべて", active: "未完了", completed: "完了" }` |
| `currentFilter` | 状態変数 | 選択中フィルタ（`"all"` / `"active"` / `"completed"`、初期値 `"all"`） |
| `filterButtonEls` | DOM参照 | `document.querySelectorAll("[data-filter]")` |
| `getCounts()` | 関数 | `todos` 全件から `{ all, active, completed }` を算出（常に `all = active + completed`） |
| `getFilteredTodos()` | 関数 | `currentFilter` に応じて表示対象の配列を返す（元配列の順序を維持） |
| `getEmptyMessage()` | 関数 | 上記3パターンの空状態文言を返す |
| `renderFilters()` | 関数 | 各ボタンの `textContent`（全角カッコ併記）、`.is-active`、`aria-pressed` を更新 |
| `handleFilterChange(filter)` | 関数 | `Object.prototype.hasOwnProperty.call(FILTER_LABELS, filter)` で値を確認し、`currentFilter` を更新して `render()` を呼ぶ（`saveTodos()` やメッセージ消去は行わない） |

**既存関数の最小変更（2関数のみ）**:
- `render()`: `renderMessages();` と `renderTodos();` の間に `renderFilters();` を1行追加する。
- `renderTodos()`:
  - `const visibleTodos = getFilteredTodos();` を描画対象にする。
  - `const hasVisibleTodos = visibleTodos.length > 0;` で `emptyStateEl.hidden` と `todoListEl.hidden` を切り替える。
  - `!hasVisibleTodos` のとき `emptyStateEl.textContent = getEmptyMessage();` を設定する。
  - 各 `<li>` 構築（`createElement` / `textContent` / `完了`・`未完了` 文字バッジ / チェックボックス / 削除ボタン）は既存のまま。

**初期化への追加**:
- `filterButtonEls` の各ボタンに `click` リスナーを登録し、`handleFilterChange(buttonEl.dataset.filter)` を呼ぶ。
- 既存の `loadTodos(); render();` はそのまま（`render()` がフィルタボタン件数・選択状態・空状態文言までまとめて初期描画する）。

### 4. CSS 最小追加方針

- `.filter-bar`: `display: flex; flex-wrap: wrap; gap: 8px; margin: 16px 0 0;`（狭い画面幅でも折り返して崩れない）
- `.filter-button`: 控えめな枠線・白背景・適切な余白・`cursor: pointer;`・`focus-visible` アウトライン
- `.filter-button.is-active`: 青系背景（既存追加ボタンとトーン統一）・白文字・太字で選択状態を明確に強調

### 5. 既存 `001-todo-memo` との振る舞い整理

- 「すべて」フィルタ選択中: 完了 / 未完了の切り替えで位置は変わらずその場に残る（`001-todo-memo` と完全一致）。
- 「未完了」/「完了」フィルタ選択中: 完了 / 未完了の切り替えで条件外になった項目は即座に表示中の一覧から外れる（データは保持され、件数と反対側・「すべて」への切替で確認可能）。
- 「完了」フィルタ選択中に新規TODOを追加: フィルタは `"completed"` のまま維持し、データは登録・保存され、`すべて` と `未完了` の併記件数のみ +1 される。
- フィルタ切り替えは `storageNotice`・`validationMessage` を変更・消去しない。

### 6. 手動動作確認の全体像

具体的な確認手順・開発者ツールでの異常系再現方法は [quickstart.md](./quickstart.md) にまとめています。

- 新機能（`002-filter-and-counts`）: 初期状態（`すべて（0）` 等・`aria-pressed`）、フィルタ切替と並び順維持、全3パターンの空状態案内、全操作に伴う併記件数リアルタイム更新（10件以上・20回以上操作で `すべて = 未完了 + 完了` と表示件数一致）、「完了」フィルタ中の新規追加とフィルタ維持、フィルタ中の完了切替・削除による即除外と0件案内、再読み込み時のフィルタ初期化（`すべて` へ戻る）、同名混在フィルタ、異常系時のフィルタ/件数継続
- 既存回帰（`001-todo-memo`）: 追加（ボタン・Enter・前後空白除去・先頭表示）、空/空白のみ案内と消去、日本語 IME 変換確定 Enter、200文字上限と折り返し、記号安全表示、「すべて」表示での位置維持と `完了` / `未完了` 文字表示、確認なし削除、破損データ未上書き・回復、`setItem` 失敗時の継続とメッセージ非干渉

## Complexity Tracking

憲法違反および例外承認事項はありません。
