# 実装計画書: シンプルなTODOメモ

**Branch**: `001-todo-memo`（現在の作業ブランチ: `main`） | **Date**: 2026-12-27 | **Spec**: [spec.md](./spec.md)

**Note**: 本計画は `/speckit-plan` により作成した最小限の設計ドキュメントです。小規模な学習用アプリのため、余分な設計ドキュメント（`research.md`・`data-model.md`・`contracts/`）は作成せず、必要な設計判断とデータ定義を本ファイルに集約しています。

## Summary

普段のちょっとしたやることをサッと管理できる、個人向けのシンプルなTODOメモアプリを設計する。リポジトリルート直下に配置する単一の `index.html`（CSS・JavaScript をインライン記述）のみで構成し、外部ライブラリ・CDN・ビルドツール・設定ファイル・外部通信を一切使わない。データはブラウザの `localStorage` にスキーマバージョン付き JSON で自動保存し、破損データや保存不可時の安全処理、日本語 IME 変換確定 Enter の誤追加防止、最大200文字制限、安全な DOM 描画（`textContent`）をシンプルなフラット関数群で実装する。

## Technical Context

**Language/Version**: 標準 HTML5 / CSS3 / JavaScript（ES2020 以降、最新主要ブラウザ対応）

**Primary Dependencies**: なし（外部ライブラリ・CDN・Webフォント・アイコン・ビルドツール不使用）

**Storage**: ブラウザの `localStorage` のみ（キー名: `speckit-todo-demo.todos`）

**Testing**: 自動テスト基盤は設けない。`index.html` をブラウザで直接開いて行う手動確認（手順は [quickstart.md](./quickstart.md) を参照）

**Target Platform**: 最新の主要デスクトップブラウザ（Chrome、Safari、Edge、Firefox 等）、`file://` プロトコルで直接開いた状態を含む

**Project Type**: 単一ファイルのクライアントサイド Web ミニアプリ

**Performance Goals**: 追加・完了切替・削除の各操作が体感待ち時間なし（1秒未満）で画面反映されること（`SC-002`）

**Constraints**: オフライン・外部通信なしで完結すること、全 UI・コメント・ドキュメントを日本語で記述すること、最大200文字入力制限、XSS・表示崩れ防止、設定ファイル追加禁止

**Scale/Scope**: 個人1名の日常メモ（数十件〜百件程度を想定）、1画面・単一ファイル構成（`index.html` のみ）

## Constitution Check

*GATE: 設計前（Phase 0 相当）および設計後（Phase 1 相当）の両時点で確認。*

| 原則 | 設計前 | 設計後 | 確認内容 |
| --- | --- | --- | --- |
| I. 日本語ファースト | 合格 | 合格 | 計画書・手順書・画面UI・コードコメントを日本語で記述（識別子・API名・ファイル名は英語のまま）。 |
| II. 標準技術のみ・外部依存ゼロ | 合格 | 合格 | 単一 `index.html` に標準 HTML/CSS/JS をインライン配置。外部依存・CDN・`npm`・ビルドツールなし。 |
| III. LocalStorage完結・外部通信なし | 合格 | 合格 | `localStorage` のキー名と JSON 構造を下記に明記。外部通信・API・認証なし。破損データ・保存不可時も安全に継続。 |
| IV. シンプルさ優先・過剰設計の禁止 | 合格 | 合格 | クラス分割・モジュール分割・設定ファイルなし。`research.md` / `data-model.md` / `contracts/` を省略し本計画へ統合。 |
| V. 初心者でも再現しやすい変更・確認手順 | 合格 | 合格 | `index.html` をブラウザで直接開く手動確認手順（正常系・異常系・リロード確認）を [quickstart.md](./quickstart.md) に具体化。 |

## Project Structure

### Documentation (this feature)

```text
specs/001-todo-memo/
├── spec.md              # 機能仕様書（確定済み）
├── checklists/
│   └── requirements.md  # 仕様品質チェックリスト
├── plan.md              # 本ファイル（技術計画・データ設計・最小構成を統合）
├── quickstart.md        # ブラウザでの手動動作確認手順（正常系・異常系・リロード）
└── tasks.md             # 実装タスク一覧（作成済み）
```

> 省略した成果物と理由:
> - `research.md`: 技術上の未解決事項（`NEEDS CLARIFICATION`）がなく、主要判断を本ファイルに記載できるため省略。
> - `data-model.md`: エンティティが `TODO項目` の1種類のみであり、本ファイルの「データ設計（localStorage）」で完結するため省略。
> - `contracts/`: 外部 API・CLI・通信インターフェースを持たないローカル完結アプリのため省略。

### Source Code (repository root)

```text
/
└── index.html           # 唯一のアプリ本体（HTML構造・インラインCSS・インラインJS）
```

**Structure Decision**: 憲法原則 II・IV およびユーザー方針に従い、ルート直下の `index.html` 1ファイルのみを成果物とする。`src/`・`tests/`・設定ファイルは作成しない。

## Detailed Design

### 1. データ設計（`localStorage`）

- **保存キー名**: `speckit-todo-demo.todos`
- **保存タイミング**: TODOの追加・完了切替・削除を行うたびに全件を同期保存する（初期読み込み時に破損データやストレージを上書きしない）。
- **JSON 構造**:

```json
{
  "version": 1,
  "items": [
    {
      "id": "1766798000000-a1b2c3",
      "text": "牛乳を買う",
      "completed": false,
      "createdAt": "2026-12-27T01:13:20.000Z"
    }
  ]
}
```

| フィールド | 型 | 制約・用途 |
| --- | --- | --- |
| `version` | `number` | 固定値 `1`。将来の形式変更を識別するためのスキーマ番号。`1` 以外は破損データ扱い。 |
| `items` | `Array<TodoItem>` | 登録済みTODOの配列。**先頭要素が最新**（表示順と一致）。 |
| `items[].id` | `string` | 一意の識別子（空不可・重複不可）。同文言のTODOを個別操作するために使用。 |
| `items[].text` | `string` | 前後空白除去済みの内容（`trim()` 後 1〜200文字）。 |
| `items[].completed` | `boolean` | 完了状態（`true`: 完了、`false`: 未完了）。 |
| `items[].createdAt` | `string` | 作成日時（ISO 8601 文字列、`new Date().toISOString()`）。 |

- **ID 生成方法**: `typeof crypto !== "undefined" && typeof crypto.randomUUID === "function"` が真の環境では `crypto.randomUUID()` を使用し、非対応環境（古いブラウザや一部 `file://` 環境）では `` `${Date.now()}-${Math.random().toString(36).slice(2, 8)}` `` にフォールバックする。
- **読み込み時の検証（破損データ判定）**:
  - `getItem` の結果が `null` なら未保存の初期状態（`items = []`、注意メッセージなし）。
  - `JSON.parse` 例外、ルートが非オブジェクト、`version !== 1`、`items` が配列でない、いずれかの要素が型・必須制約違反、または `id` 重複がある場合は破損データと判定する。
  - 各要素の最小判定基準: `isValidTodoItem(item)` で `id` と `createdAt` が `trim()` 後1文字以上の文字列、`text` が `trim()` 後1〜200文字の文字列、`completed` が真偽値であることを確認し、`id` の重複チェックは `loadTodos()` 側で `Set` を使って行う。
  - 破損データと判定した場合、`todos = []` で操作を継続しつつ注意メッセージを表示する。読み込み時点では `localStorage` を上書きせず、次にユーザーが追加・切替・削除を行った時点で新しいデータを保存する（`FR-013`）。

### 2. 異常系ハンドリングとメッセージ分離

画面上のメッセージは、状態変数と表示 DOM 要素を**完全に分離**し、互いに上書き・誤消去しない構造とする。

| 種別 | 状態変数 | 表示要素 | 表示タイミング | 消去タイミング |
| --- | --- | --- | --- | --- |
| 保存・読み込み注意メッセージ | `storageNotice` | `#storage-notice`（フォーム上部、`role="status"` のみ） | 破損データ読み込み時、`localStorage` 利用不可時、書き込み失敗時 | 次の変更操作で `localStorage.setItem` が成功したときのみ |
| 入力案内・バリデーション | `validationMessage` | `#validation-message`（フォーム直下、`role="alert"` のみ） | 空／空白のみ入力で追加したとき、200文字超の入力が渡されたとき | 入力欄への入力再開時（`input`）、または有効なTODOの追加成功時 |

- `try/catch` による最小限の安全処理:
  - `loadTodos()`: `localStorage.getItem` と `JSON.parse` を `try/catch` で包む。読み取り自体がブロックされた環境（`SecurityError` 等）では、`todos = []` とし「保存機能を利用できないため、ページを閉じると変更が消えます。」を表示する。
  - `saveTodos()`: `localStorage.setItem` を `try/catch` で包む。容量超過（`QuotaExceededError`）や書き込みブロック時は、画面上の `todos` 状態は維持したまま「変更を保存できませんでした。ページを閉じると変更が消える場合があります。」を表示する。
  - 初期読み込み時にテスト用のダミー書き込みは行わず、読み込み時点で既存データを破壊しない。
- **非干渉の保証**: 空入力で `validationMessage` を表示・消去しても `storageNotice` は変更されない。同様に保存失敗や破損注意が発生しても `validationMessage` は独立して扱われる。

### 3. 安全な DOM 描画・表示崩れ対策

- ユーザー入力値（`text`）および各種メッセージの描画には `textContent` のみを使用し、`innerHTML`・`insertAdjacentHTML` は使用しない（`FR-012`、XSS 防止）。
- 一覧描画は `listElement.replaceChildren()` と `DocumentFragment` で行い、各 `<li>` の中身を `document.createElement` で組み立てる。
- 200文字の長文でも横はみ出しや操作ボタン消失を防ぐため、CSS で以下を適用する:
  - テキスト領域: `min-width: 0;`、`overflow-wrap: anywhere;`
  - 完了チェックボックス・状態ラベル・削除ボタン: `flex-shrink: 0;`
- 状態表示は「チェック状態・取り消し線・文字色低下」に加えて、文字でも `完了` / `未完了` の両方がひと目で判別できるようにする（`FR-005`）。

### 4. 日本語 IME 変換確定 Enter の判定（`FR-011`）

- 入力欄に `compositionstart` / `compositionend` リスナーを付けて補助フラグ `isComposing` を管理する。
- 入力欄の `keydown` で以下のガードを行う:
  - `event.key !== "Enter"` なら何もしない。
  - `event.isComposing || isComposing || event.keyCode === 229` のときは変換確定操作とみなし、`event.preventDefault()` はせず（IME確定を妨げない）、追加処理も呼ばない。
  - 非変換中の `Enter` のときは `event.preventDefault()` して `handleAddTodo()` を呼ぶ。
- `<form id="todo-form" novalidate>` の `submit` イベントでも、念のため `isComposing` が `true` の間は追加をスキップし、`false` なら `handleAddTodo()` を呼ぶ。追加ボタンクリック時は `submit` を経由して同じ `handleAddTodo()` が動く。
- 注意点: macOS Safari 等で変換確定直後に `keydown` の順序が前後するケースがあるため、`event.isComposing`・`isComposing`・`keyCode === 229` の3条件の OR で判定する。

### 5. 200文字上限と入力チェックの実装（`FR-002`・`FR-003`・`FR-015`）

- HTML 側: `<input id="todo-input" type="text" maxlength="200" placeholder="やることを入力（最大200文字）" autocomplete="off">` とし、通常のキー入力や貼り付けで200文字を超える分の入力をその場で制限する。
- JavaScript 側: 定数 `MAX_LENGTH = 200` を定義し、`handleAddTodo()` で以下を順にチェックする:
  1. `const text = inputEl.value.trim();`（半角・全角スペースを含む前後空白を除去）
  2. `text.length === 0` → 追加せず `validationMessage = "やることを入力してください。"` を表示（追加ボタンは常に有効のまま）
  3. `text.length > MAX_LENGTH` → 念のための保険（属性改変等への対策）として追加せず `validationMessage = "200文字以内で入力してください。"` を表示
  4. 正常時 → `{ id, text, completed: false, createdAt }` を配列先頭へ追加（`todos.unshift(...)`）、`saveTodos()`、入力欄クリア、`validationMessage = ""`、再描画
- 文字数単位の割り切り: HTML の `maxlength` と JS の `.length` はどちらも UTF-16 コード単位で一致する。学習用ミニアプリのシンプルさを保つため、絵文字等のサロゲートペア専用の特殊カウント処理は導入しない。

### 6. UI 要素とフラットな関数構成（クラス分割なし）

**主な HTML 要素（すべて日本語 UI）**:
- タイトル: `<h1>TODOメモ</h1>`
- 注意メッセージ: `<p id="storage-notice" role="status" hidden></p>`
- 入力フォーム: `<form id="todo-form" novalidate>`（`<label for="todo-input">やること</label>`、テキスト入力 `#todo-input`、`追加` ボタン `#add-button`）
- 入力案内: `<p id="validation-message" role="alert" hidden></p>`
- 空状態案内: `<p id="empty-state">まだTODOはありません。上の入力欄から追加してください。</p>`
- 一覧: `<ul id="todo-list"></ul>`（各 `<li>` に完了切替チェックボックス、状態表示、内容 `<span>`、削除ボタン）

**単一 `<script>` 内の関数構成**:

| 関数 / 定数 | 役割 |
| --- | --- |
| `STORAGE_KEY` / `STORAGE_VERSION` / `MAX_LENGTH` | 保存キー名（`speckit-todo-demo.todos`）、スキーマ番号（`1`）、文字数上限（`200`） |
| `todos` / `isComposing` / `storageNotice` / `validationMessage` | アプリ状態の4変数（クラスやストアは作らない） |
| `createId()` | `crypto.randomUUID` 優先＋簡易フォールバックの ID 生成 |
| `isValidTodoItem(item)` | 読み込み JSON 内の1項目の型・制約チェック（`id`・`createdAt`・`text`・`completed`） |
| `loadTodos()` | `localStorage` からの安全な読み込み・破損判定（`Set` による `id` 重複チェックを含む。未保存なら空・注意なし） |
| `saveTodos()` | `localStorage` への安全な保存（成功時は `storageNotice` クリア、失敗時は注意設定） |
| `renderMessages()` | `#storage-notice` と `#validation-message` を独立して描画 |
| `renderTodos()` | 空状態表示の切替と `#todo-list` の安全な DOM 構築 |
| `render()` | `renderMessages()` と `renderTodos()` の呼び出し |
| `handleAddTodo()` | 入力検証・先頭追加・保存・入力欄クリア・再描画 |
| `handleToggleTodo(id)` | 対象項目の `completed` をその場で反転（配列順不変）・保存・再描画 |
| `handleDeleteTodo(id)` | 対象項目のみを除外・保存・再描画 |

### 7. 手動動作確認の全体像

具体的な手順・開発者ツールでの異常系再現方法・期待結果は [quickstart.md](./quickstart.md) にまとめています。対象カバレッジは以下のとおりです。

- 正常系: 初回空状態、追加（先頭表示・前後空白除去・ボタン/Enter）、完了切替（位置維持・戻し可能）、削除（同名含む・全削除時の空状態）、リロード後の復元（10件以上）
- 入力・表示境界: 空／空白のみ案内表示と消去、日本語 IME 変換確定 Enter の非追加、200文字ちょうど登録と201文字目以降の入力不可・折り返し、記号（`<重要> 買い物 & 掃除`）の安全表示
- 異常系: 破損 JSON・不正 `version`・不正項目・重複 `id` の読み込み（注意表示＋初期読み込みで未上書き＋次回変更で保存回復）、保存不可・書き込み失敗のシミュレーション（操作継続＋注意表示）、注意メッセージと空入力案内の非干渉

## Complexity Tracking

憲法違反および例外承認事項はありません。
