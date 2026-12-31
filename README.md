# speckit-todo-demo

[GitHub Spec Kit](https://github.com/github/spec-kit) を使った **仕様駆動開発（SDD: Spec-Driven Development）** の学習・検証用リポジトリです。
依存ゼロの単一 `index.html`（`localStorage` 完結）のTODOメモアプリを題材に、新規開発（1周目）と機能追加（2周目）のワークフローを一通り実践しています。

- **関連解説記事（Qiita ストックリスト）**: [Spec Kit 実践まとめ（Qiita）](https://qiita.com/stocks?category=IlN0b2NrSXRlbUNhdGVnb3J5LTQ4NjMzMDgi--26766d72205bda1ce5cd87ed5f37a1a8aab6916aaa1cc3682379983f05a9ea92)

---

## ブランチ構成

| ブランチ | 内容 |
| --- | --- |
| **`main`**（このブランチ） | 本編：1周目（`001-todo-memo` 新規作成）と2周目（`002-filter-and-counts` 機能追加）を完了した状態 |
| **`try-extensions`** | 拡張機能の実験：`assess` 拡張（事前評価）と `bug` 拡張（バグ修正）を体験した記録 |

---

## アプリの概要と使い方

単一の HTML ファイル（`index.html`）だけで動作します。ビルドやインストールは不要です。

```bash
open index.html
```
（またはブラウザに `index.html` をドラッグ＆ドロップして開けます）

### 実装済みの機能

- **1周目（`001-todo-memo`）**: TODOの追加・完了切替・削除、`localStorage` への自動保存、日本語UI、IME入力対応、異常系メッセージ表示
- **2周目（`002-filter-and-counts`）**: 状態フィルタ（`すべて` / `未完了` / `完了`）、フィルタボタンへの件数併記（例: `すべて（3）`）、状態ごとの空メッセージ表示

---

## ディレクトリ構成

```text
.
├── .specify/
│   └── memory/
│       └── constitution.md          # プロジェクト憲法（技術制約・開発原則）
├── specs/
│   ├── 001-todo-memo/               # 1周目（新規）の仕様・計画・タスク・手動確認ガイド
│   └── 002-filter-and-counts/       # 2周目（増築）の仕様・計画・タスク・手動確認ガイド
└── index.html                       # アプリ本体（単一HTML・外部依存ゼロ）
```

---

## 検証環境

- macOS（Apple Silicon）
- Python `3.14.6` / uv `0.14.0` / Specify CLI `1.5.1`
- Antigravity（`agy`）

---

## 開発の履歴（`git log` の見どころ）

1周目（`001-todo-memo`）と2周目（`002-filter-and-counts`）のどちらも、以下の Spec Kit ワークフローに沿ってコミットを分けています。

```text
/speckit-specify → /speckit-clarify → /speckit-plan → /speckit-tasks → /speckit-analyze → /speckit-implement → /speckit-converge → 手動確認
```

特に2周目では、初版 `spec.md` と `/speckit-clarify` の変更を別コミットにしているため、対話で仕様がどう磨かれたかを `git diff` で追うことができます。