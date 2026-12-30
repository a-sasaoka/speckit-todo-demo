# アイデアリサーチ: スマホ・PC間のクラウド同期

- **Slug**: `cloud-sync`
- **Created**: `2026-12-30`
- **Evidence confidence (overall)**: `medium`（リポジトリ内の制約・既存仕様・コード事実は `high`、実際の利用頻度・スマホ利用時の公開環境・各外部サービスの最新無料枠条件は未調査/`ASSUMPTION` のため全体は `medium`）

> 前提（ユーザー指定・仮置き）:
> - 利用者は開発者本人（個人1名・学習目的）のみ。複数人共有は対象外。
> - `.specify/memory/constitution.md` は現時点では改定しない前提で調査・整理する。
> - 運用コストは原則無料（課金なし）、保守負担も最小限に抑えたい。
> - 調査範囲はリポジトリ内（`index.html`・`specs/`・`.specify/memory/constitution.md`）を優先し、外部 URL へのアクセスは行っていない。

## Users & Demand

- 利用者は開発者本人（個人1名・学習目的）のみであり、「外出先のスマホ」と「自宅のPC」で同じ TODO データを閲覧・更新したいというニーズが表明されている — [source: `.specify/assessments/cloud-sync/intake.md`（ユーザー入力）] (confidence: `medium`)
- 表明された要望（stated want）と、実際に日常のTODO管理をこのアプリで継続しているかという利用実態（observed behavior）は区別して扱う必要があり、利用頻度や移行したいデータ件数の実測記録はリポジトリ内に存在しない — `ASSUMPTION`（根拠データなし） (confidence: `low`)
- 複数人共有や公開サービス化の需要は現時点の前提で対象外とされている — [source: ユーザー前提（2026-12-30）] (confidence: `high`)

## Prior Art

- **憲法での明示的な対象外設定（v1.0.0）**: 本プロジェクトの初回制定憲法において、外部依存・外部通信・バックエンド・認証・サーバー同期が明確に禁止／非対象とされている — [source: `.specify/memory/constitution.md:L30-L42,L63`] (confidence: `high`)
  - 原則 II「標準技術のみ・外部依存ゼロ」: 標準 HTML/CSS/JS のみ、外部ライブラリ・CDN・ビルドツール・`npm` 禁止、単一 HTML をブラウザで直接開いて動作することが MUST。
  - 原則 III「LocalStorage完結・外部通信なし」: `localStorage` のみで保存し、バックエンド API・DB・`fetch` / `XMLHttpRequest` / `WebSocket`・外部サービス連携・認証機能の追加禁止が MUST NOT。
  - 非対象範囲: 「ユーザー管理、サーバー同期、外部通信、自動デプロイ基盤、外部ライブラリに依存した自動テスト基盤」。
- **既存機能仕様での明示的な対象外設定**:
  - `001-todo-memo`: 「ユーザー登録・ログイン、複数人での共有、複数端末間でのデータ同期」を対象外に明記 — [source: `specs/001-todo-memo/spec.md:L147-L153`] (confidence: `high`)
  - `002-filter-and-counts`: 「複数人共有、アカウント管理、複数端末間でのデータ同期」を対象外に明記 — [source: `specs/002-filter-and-counts/spec.md:L126-L131`] (confidence: `high`)
- **現行アプリの実装実績（`index.html`）**:
  - 全 695 行の単一 HTML ファイル（外部参照・`fetch`・`XMLHttpRequest`・`WebSocket` なし） — [source: `index.html`, `specs/001-todo-memo/plan.md:L39`] (confidence: `high`)
  - 永続化はキー `speckit-todo-demo.todos` の `localStorage` のみ（`loadTodos` L389 / `saveTodos` L443、スキーマ `{ version: 1, items: [{ id, text, completed, createdAt }] }`） — [source: `index.html:L331-L332,L389-L455`, `specs/001-todo-memo/plan.md:L75-L100`] (confidence: `high`)
  - 項目ごとの `updatedAt`・削除履歴（トゥームストーン）・同期リビジョン・ユーザーID・認証状態はデータ構造に存在しない — [source: `index.html:L365-L386,L614-L620`, `specs/001-todo-memo/plan.md:L95-L100`] (confidence: `high`)
- **リポジトリ内での過去の同期実験**: `.specify/`・`specs/` 内にクラウド同期に関する過去の設計・検討履歴は存在しない — [source: `specs/` ディレクトリ確認] (confidence: `high`)

## Market & Context

現時点で「何もしない場合」を含め、本プロジェクトの前提のもとで比較対象となる主な選択肢の事実整理（判断・選定は後続ステージで行う）。

| 選択肢 | 現行 `constitution.md` との適合（改定なし前提） | 目的（スマホ・PC間の共有）への充足度 | 想定される運用・保守・コスト特性 |
| --- | --- | --- | --- |
| **現状維持（見送り）** | 適合（変更なし） | 未充足（端末ごとに独立した `localStorage` のまま） | コスト0・保守増加0。`ASSUMPTION`: 個人日常メモは既存の標準メモアプリ等で代替している可能性 (confidence: `low`) |
| **代替: 手動エクスポート / インポート（JSON ファイルやテキストコピー等）** | 原則 II / III / IV に適合可能（標準 API と `localStorage` 完結・外部通信なし・`file://` 維持） — [source: `.specify/memory/constitution.md:L30-L42`] | 部分的（自動同期ではなく、利用者が受け渡し操作を行う必要がある） | コスト0・外部障害/認証/鍵管理なし。ただしスマホでのファイル受け渡し手間と手動上書きミス余地は残る — `ASSUMPTION` (confidence: `medium`) |
| **本リポジトリに自動クラウド同期を追加** | **非適合**（原則 II / III・非対象範囲に正面衝突。憲法の `MAJOR` 改定が前提） — [source: `.specify/memory/constitution.md:L30-L42,L63,L79-L80`] | 充足見込み（設計・公開環境次第） | 無料枠利用でもホスティング（HTTPS）・認証・CORS/Origin 制約・セキュリティルール・鍵管理・障害/オフライン対応・定期仕様変更対応の保守負担が発生 — `ASSUMPTION` (confidence: `medium`) |
| **別プロジェクトとして切り出す** | 本リポジトリは適合維持（学習用ミニアプリのまま保護） | 別リポジトリ側で充足可能 | 本リポジトリのシンプルさを損なわず、クラウド・認証・ホスティング前提の新しい憲法と構成を独立管理できる — `ASSUMPTION` (confidence: `high`) |

## Data & Constraints

- **ガバナンス制約（最重要）**: `.specify/memory/constitution.md` は「本プロジェクトの他の開発慣行や一時的な実装方針に優先する」と明記されており、原則の削除や既存方針と互換性のない変更には `MAJOR` 改定が必要 — [source: `.specify/memory/constitution.md:L74-L80`] (confidence: `high`)
- **`file://` 実行制約とスマホ利用のギャップ**: 憲法は `file://` でブラウザ直開き動作を要求している — [source: `.specify/memory/constitution.md:L34,L61`]。一方、一般的なスマートフォン環境（iOS Safari / Android Chrome 等）では、ローカル `index.html` の直接配布・継続閲覧や `file://` オリジンからの `localStorage`・認証・外部API利用にプラットフォーム上の制約が生じるため、実運用では HTTPS ホスティング等が必要になりやすい — `ASSUMPTION`（端末OS別の最新挙動は未実測） (confidence: `medium`)
- **既存データモデルに同期用情報がない**: 現在の `TodoItem` は `{ id, text, completed, createdAt }` のみで、`updatedAt` や削除記録（トゥームストーン）を持たない — [source: `specs/001-todo-memo/plan.md:L95-L100`, `index.html:L614-L620`] (confidence: `high`)。そのため、双方向同期・オフライン編集・同時更新の競合解決を行う場合は、スキーマ変更（`version: 1` との互換・移行設計）が必要になる — `ASSUMPTION` (confidence: `high`)
- **ID 生成の環境差**: `createId()` は `crypto.randomUUID` がない環境で `Date.now() + 6文字ランダム` にフォールバックする — [source: `index.html:L357-L362`]。`file://` は非セキュアコンテキスト扱いとなる環境があり、複数端末生成時の衝突リスクやフォーマット差の確認が必要 — [source: `index.html:L357-L362`] + `ASSUMPTION` (confidence: `medium`)
- **セキュリティ・プライバシー制約**: 個人1名でもクラウド上にデータを置く以上、公開URLからの不正読み書き防止（認証・アクセス制御ルール）と秘密情報の取り扱いが必要になる — `ASSUMPTION`（現行アプリには認証・セキュリティルールの仕組みが皆無） (confidence: `high`)
- **外部サービスの無料枠・規約変動**: 本リポジトリ内に外部クラウドサービスの価格・無料枠・クオータ調査資料はない。各社の無料枠上限・休眠ポリシー・課金条件は改定され得るため、具体サービスを比較する場合は別途公式ドキュメントの調査が必要 — `[NEEDS CLARIFICATION: 候補サービスを比較する場合は最新公式情報の調査許可が必要]` (confidence: `low`)
- **Spec Kit 学習目的との整合**: 憲法は「コード全体を一目で追える大きさに保ち、Spec Kit の手順そのものの理解を妨げないため」と記載している — [source: `.specify/memory/constitution.md:L49`] (confidence: `high`)

## Evidence Against the Idea

- **現行プロジェクト憲法との直接衝突**: `.specify/memory/constitution.md` の原則 II（外部依存ゼロ）・原則 III（`localStorage` 完結・外部通信/バックエンド/認証禁止）・非対象範囲（サーバー同期・ユーザー管理・外部通信）に真っ向から反している — [source: `.specify/memory/constitution.md:L30-L42,L63`] (confidence: `high`)
- **既存仕様でも一貫して対象外と決定済み**: `001-todo-memo`・`002-filter-and-counts` の両方で、アカウント管理・複数端末同期を明確に対象外としている — [source: `specs/001-todo-memo/spec.md:L153`, `specs/002-filter-and-counts/spec.md:L131`] (confidence: `high`)
- **「原則無料・最小保守」前提との緊張関係**: 自動クラウド同期を導入すると、単一 HTML（695行）で保守・確認が完結していた状態から、認証・アクセス制御ルール・ホスティング（HTTPS）・同期競合処理・障害時挙動・外部サービス仕様変更への追随が恒常的に発生する — `ASSUMPTION` (confidence: `medium`)
- **現在のコード・データ構造が同期前提ではない**: `updatedAt`・削除済み記録・認証状態・非同期エラー状態（読み込み中/同期中/競合）が存在せず、`localStorage` 前提の同期関数（`loadTodos` / `saveTodos`）で全体が構成されているため、最小差分の延長では収まらない — [source: `index.html:L331-L455,L614-L645`] (confidence: `high`)
- **検証手順の複雑化（原則 V との衝突）**: 現在の `quickstart.md` は `index.html` をブラウザで直接開くだけで全件確認できる — [source: `specs/001-todo-memo/quickstart.md`, `specs/002-filter-and-counts/quickstart.md`]。クラウド同期では複数端末・複数セッション・アカウント設定・通信遮断が必要になり、初心者向けの再現性が大きく低下する — `ASSUMPTION` (confidence: `high`)
- **需要の裏付け不足**: 既存ツール（iOS/Android/PC 同期対応の標準メモ・リマインダー等）を使わず、学習用デモアプリで日常のクラウド同期を運用する実益の根拠データは現時点で存在しない — `ASSUMPTION` (confidence: `low`)

## Gaps & Open Questions

- `[NEEDS CLARIFICATION: 「外出先スマホ・自宅PCで同期したい」のは実用ニーズが主か、それとも Spec Kit でクラウド連携・認証を学ぶ学習ニーズが主か]`
- `[NEEDS CLARIFICATION: 手動エクスポート/インポート（外部通信なし・無料・憲法適合）は目的をどの程度満たせるか]`
- `[NEEDS CLARIFICATION: もし自動クラウド同期を試す場合、本リポジトリの憲法を MAJOR 改定して同居させたいか、それとも本リポジトリは凍結/維持して別リポジトリで作りたいか]`
- `[NEEDS CLARIFICATION: 「スマホで利用する」際の公開先（静的ホスティング等）やアカウントログインの手間をどこまで許容できるか]`
- `[NEEDS CLARIFICATION: 具体的なクラウド BaaS / 同期方式の無料枠・制約を比較する場合は、外部公式ドキュメントの調査を実施するか]`

## Sources

- リポジトリ内ファイル（ローカル読み取りのみ、外部URLフェッチなし）:
  - `.specify/assessments/cloud-sync/intake.md`
  - `.specify/memory/constitution.md`（v1.0.0）
  - `index.html`（695行）
  - `specs/001-todo-memo/spec.md`、`specs/001-todo-memo/plan.md`、`specs/001-todo-memo/quickstart.md`
  - `specs/002-filter-and-counts/spec.md`、`specs/002-filter-and-counts/quickstart.md`
- 外部 URL: なし（ユーザー方針によりリポジトリ内調査を優先）
