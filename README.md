# speckit-todo-demo（`try-extensions` ブランチ）

[GitHub Spec Kit](https://github.com/github/spec-kit) の **拡張機能（`assess` / `bug`）** を体験・検証した実験用ブランチです。
`main` ブランチの成果物（`001-todo-memo`・`002-filter-and-counts`）をきれいなまま保ちつつ、追加の2つのワークフローを実践しています。

- **関連解説記事（Qiita ストックリスト）**: [Spec Kit 実践まとめ（Qiita）](https://qiita.com/stocks?category=IlN0b2NrSXRlbUNhdGVnb3J5LTQ4NjMzMDgi--26766d72205bda1ce5cd87ed5f37a1a8aab6916aaa1cc3682379983f05a9ea92)

---

## ブランチ構成

| ブランチ | 内容 |
| --- | --- |
| **`main`** | 本編：1周目（`001-todo-memo`）と2周目（`002-filter-and-counts`）を完了した状態 |
| **`try-extensions`**（このブランチ） | 拡張機能の実験：`assess` 拡張（事前評価）と `bug` 拡張（バグ修正）を体験した記録 |

---

## このブランチで試した拡張機能

### 1. `assess` 拡張（事前評価：`cloud-sync`）

「この TODO メモアプリにスマホ・PC間のクラウド同期機能を追加したい」という提案を、**コード無変更のまま** 5段階で評価しました。

- **ワークフロー**: `/speckit-assess-intake` → `/speckit-assess-research` → `/speckit-assess-define` → `/speckit-assess-shape` → `/speckit-assess-decide`
- **記録場所**: `.specify/assessments/cloud-sync/`
  - `intake.md`（アイデア受付票）
  - `research.md`（既存コード・憲法との照合リサーチ）
  - `problem.md`（本来の課題と成功指標の定義）
  - `concept.md`（3案の比較と推奨案の選定）
- **最終判定**: **`go`（`Option B: 手動エクスポート / インポート` 限定採択）**
  - 自動クラウド同期は `constitution.md`（外部通信なし・`localStorage` 完結）と衝突するため見送りとし、憲法適合・無料・低保守な代替案に着地しました。

### 2. `bug` 拡張（バグ修正：`completed-count-double`）

`index.html` に意図的なバグ（`completed += 2;`）を混入させ、原因の診断から修正・検証までの3段階を体験しました。

- **ワークフロー**: `/speckit-bug-assess` → `/speckit-bug-fix` → `/speckit-bug-test`
- **記録場所**: `.specify/bugs/completed-count-double/`
  - `assessment.md`（原因診断・横展開チェック・修正方針）
  - `fix.md`（1行修正の記録とローカル検証）
  - 検証レポート（実ブラウザ手動確認・インメモリ検証・静的チェック）
- **最終判定**: **`Result: verified`**（`index.html` は元の `completed += 1;` に戻り、回帰なしを確認済み）

---

## 追加された主なディレクトリ・ファイル

```text
.
├── .agents/skills/
│   ├── speckit-assess-*             # assess 拡張の5スキル
│   └── speckit-bug-*                # bug 拡張の3スキル
├── .specify/
│   ├── extensions.yml               # 導入済み拡張の管理ファイル（installed: [assess, bug]）
│   ├── extensions/                  # 拡張機能の設定・テンプレート
│   ├── assessments/cloud-sync/      # assess 拡張の評価記録一式
│   └── bugs/completed-count-double/ # bug 拡張の診断・修正・検証記録一式
└── index.html                       # アプリ本体（bug 修正後・main と同一の正常状態）
```

---

## 検証環境

- macOS（Apple Silicon）
- Python `3.14.6` / uv `0.14.0` / Specify CLI `1.5.1`
- Antigravity（`agy`）