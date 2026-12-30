# アイデア受付メモ: スマホ・PC間のクラウド同期

- **Slug**: `cloud-sync`
- **Created**: `2026-12-30`
- **Source**: pasted text / リポジトリ参照（`index.html`, `.specify/memory/constitution.md`）
- **Type**: `new-capability`

## Idea (as captured)

> この TODO メモアプリ（speckit-todo-demo）に、スマホとPCでデータを同期できるクラウド保存機能を追加したいです。
>
> 背景・目的：
> - 外出先ではスマホから、家ではPCから同じTODOを確認・更新したい
> - 今はブラウザごとの localStorage だけで動いているため、端末を変えるとデータが見られない
>
> ※まだコードは変更しないでください。constitution.md や現在の index.html を踏まえて評価を進めてください。

## Restated

現在ブラウザごとの `localStorage` のみで動作している `speckit-todo-demo`（単一 `index.html`）に、スマートフォンと PC の間で同じ TODO データを閲覧・更新できるクラウド保存・同期機能を追加する提案。

## Origin & Context

- **Raised by**: `[NEEDS CLARIFICATION: 提案者・想定利用者は開発者本人（学習目的・個人利用）のみか、他の利用者もいるか]`
- **Trigger**: 現在は端末・ブラウザごとの `localStorage` 完結で動作しているため、外出先のスマホと自宅の PC の間で TODO を共有・更新できないこと。

## First-Glance Unknowns

- `[NEEDS CLARIFICATION: .specify/memory/constitution.md の原則 II（標準技術のみ・外部依存ゼロ）および原則 III（LocalStorage 完結・外部通信/バックエンド/認証禁止）と直接抵触する提案だが、本プロジェクトの憲法を改定して進める想定か、別プロジェクトとして切り出す想定か、評価結果次第で見送る想定か]`
- `[NEEDS CLARIFICATION: 対象となる利用者は個人1名の複数端末のみか、複数人での共有も想定するか]`
- `[NEEDS CLARIFICATION: 「外出先のスマホ・自宅のPC」で利用するための公開形態（ホスティング有無、ログイン要否、単一 HTML / file:// 運用維持の希望有無）をどこまで許容できるか]`
- `[NEEDS CLARIFICATION: 通信・認証・バックエンド運用に伴うコスト（無料枠/課金）、セキュリティ、プライバシー、保守負担の上限はどの程度か]`
- `[NEEDS CLARIFICATION: オフライン時の操作や、複数端末から同時に更新した場合の競合の扱いにどこまでの要件が必要か]`
- `[NEEDS CLARIFICATION: 目的（スマホとPCで同じTODOを扱うこと）に対して、自動クラウド同期以外の代替手段（手動エクスポート/インポート等）も選択肢に含めるか]`
