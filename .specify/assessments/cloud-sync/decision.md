# 最終判定: スマホ・PC間でのTODO共有（`cloud-sync`）

- **Slug**: `cloud-sync`
- **Decided**: `2026-12-30`
- **Branch**: `try-extensions`（`assess` 拡張の動作確認中）
- **Verdict**: `go`（**`Option B: 手動エクスポート / インポート` に限定して採択**。本リポジトリでの自動クラウド同期は **見送り** とし、必要になった場合のみ別リポジトリで検討）
- **Artifacts reviewed**: `intake.md` | `research.md` | `problem.md` | `concept.md`

## Scorecard

| Criterion | Rating | Justification |
| --- | --- | --- |
| Problem validity | `adequate` | 端末・ブラウザ間で TODO が分断される事実は確認済みで動機も明確だが、本アプリをメイン管理ツールとして使う実測頻度・需要データがないため `adequate`（`problem.md`, `research.md`）。 |
| Evidence strength | `adequate` | `constitution.md`・`index.html`・`specs/001`・`specs/002` の制約・構造は `high` 信頼度で裏付け済み。一方、スマホ側での開き方・継続利用頻度は `ASSUMPTION` のため全体 `medium`（=`adequate`）。 |
| Value vs. inaction | `adequate` | 自動クラウド同期は負担が大きく不釣り合いだが、`Option B` に絞れば `small`・無料・低保守で「自分のアプリでデータを持ち運ぶ」価値と自動同期要否の実地検証を同時に得られる。 |
| Feasibility / appetite | `strong` | `Option B` は標準 HTML/JS・`localStorage` 完結・既存スキーマ不変のまま `small`（数時間〜数日）で収まる（一方、自動同期 `Option C` は `large` かつ継続保守が必要で不適合）。 |
| Strategic fit | `strong` | `Option B` は現行 `constitution.md`（v1.0.0 原則 I〜V）の `MAJOR` 改定なしで完全適合し、Spec Kit 学習用デモの次サイクル（`003`）としても見通しが良い。 |
| Risk posture | `adequate` | 誤上書き・破損データ混入・スコープ膨張・定着しないリスクはいずれも特定済みで、全体データの書き出し/読み込み＋安全策へ限定することで制御可能。ただしスマホでの開き方と手動運用の定着度は未検証。 |

## Verdict & Rationale

判定は **`go`（`Option B — 手動エクスポート / インポートによる端末間受け渡し` 限定）** とする。

当初の「自動クラウド同期」をそのまま本リポジトリに導入する案は、`constitution.md` の原則 II / III（外部依存ゼロ・外部通信/バックエンド/認証禁止）および非対象範囲に正面衝突し、無料・低保守の前提とも合わないため **見送り** とする。一方で、問題定義の本質である「開発者本人が PC とスマホで同じ TODO を確認・更新したい（かつ学習用デモのシンプルさを壊したくない）」という目的に対しては、`Option B` が `Problem validity: adequate`・`Evidence strength: adequate`・`Feasibility: strong`・`Strategic fit: strong` の全ゲート条件を満たす最小・低リスクの選択肢である。

`unknown` として残る「スマホ側での実際の開き方」と「手動受け渡しが日常利用で続くか」は、過大な実装投資の前に `Option B` を小さく作って検証する方が合理的である。もし実際に運用して手動の手間が障壁だと判明した場合のみ、別リポジトリで自動同期（`Option C`）を再検討する。

## If needs-clarification

該当なし（`go` 判定。残りの細部確認は下の「持ち越し事項」として `/speckit-specify` および `/speckit-clarify` へ引き継ぐ）。

## If go — Handoff to `/speckit-specify`

- **Problem**: 開発者本人が自宅 PC と外出先スマホの間で同じ TODO 内容を扱いたいが、現在は端末・ブラウザごとの `localStorage` に分断されている。
- **Chosen approach**: `Option B — 手動エクスポート / インポートによる端末間受け渡し`（外部通信・認証・バックエンド・`constitution.md` 改定なし）。
- **In scope（`003` として仕様化するなら絞る範囲）**:
  - 現在の全 TODO データを、ユーザーが手動で書き出し（エクスポート）できること。
  - 別端末で書き出したデータを手動で読み込み（インポート）できること。
  - 不正・破損データの読み込みを安全に拒否し、既存 TODO を破壊せず分かりやすい日本語メッセージで知らせること。
  - 有効なデータの読み込み時に、意図しない全件消失を防ぐ安全策（上書き前の確認など）を持つこと。
  - 既存機能（`001-todo-memo`・`002-filter-and-counts`）および日本語 UI・`localStorage` 互換性を維持すること。
- **Out of scope（`003` から明示的に外す範囲）**:
  - 自動クラウド同期・バックグラウンド同期・リアルタイム反映・外部サービス連携。
  - ユーザー登録・ログイン・認証・複数人共有・公開ホスティング運用。
  - 両端末の変更を自動で突き合わせる差分マージや高度な競合解決。
  - 自動定期バックアップ、暗号化/パスワード保護、共有 URL 生成。
  - `constitution.md` の `MAJOR` 改定。
- **Success metrics**:
  - 追加運用コスト 0 円（課金なし）、`constitution.md`（原則 I〜V）に適合。
  - PC で書き出したデータを別ブラウザ/別環境へ読み込み、内容・状態・並び順・件数表示が 100% 一致すること。
  - 破損・不正形式データを読み込んでも既存 TODO が消失せず、アプリが停止しないこと。
  - 既存 `001`・`002` の動作に退行がないこと。
- **Carried-forward open questions（`/speckit-specify` / `/speckit-clarify` で決める点）**:
  - 受け渡し形式の体験を「ファイル保存／選択」にするか「テキストコピー／貼り付け」にするか（または両対応にするか）。
  - インポート時の挙動を「全件置き換え（確認付き）」に絞るか。
  - 0件の状態でエクスポートを押したときの振る舞い（空データとして書き出すか、案内を出すか）。
  - スマホで実際にアプリを開く運用方法（確認しやすい手順の整理）。
  - 既存 `001`・`002` との連携（例: `完了` フィルタ表示中にインポートしたときの表示・件数更新）。
