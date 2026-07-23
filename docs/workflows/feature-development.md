# Feature Development Workflow

## 目的

既存システムへ新しいユーザー価値を追加し、既存architecture、互換性、運用、安全性を保ちながら機能を実装する。

## 適用条件

- 既存システムへの新機能追加
- 複数layerにまたがる変更
- 新しいAPI、database変更、認証、外部連携などを含む変更
- システム全体の新規構築ではない作業

## 開始時の報告

メインエージェントは、選択したmode、判定理由、予定成果物、主要工程、実装開始条件を日本語で報告する。重大な矛盾だけで停止し、軽微な曖昧さは仮定と未決事項に分けて進める。

## 基本工程

1. 既存実装と関連文書を調査する。
2. 機能要件、対象範囲、対象外を整理する。
3. code、data、interface、security、operationへの影響を分析する。
4. 機能設計を作成する。
5. テスト観点と検証可能な受け入れ条件を整理する。
6. 作業規模と`docs/PLANS.md`に従い、必要なExecPlanを作成する。
7. 承認済み範囲をwriter leaseの許可path内で実装する。
8. unit、integration、回帰など必要なテストを実行する。
9. reviewerがcodeと文書の整合をread-onlyで確認する。
10. 設計書、テスト仕様書、ExecPlanを実態に合わせて更新する。
11. 成果、検証結果、未解決事項を最終報告する。

## 標準成果物

中規模以上では、原則として次を作成する。

- `docs/designs/<feature-name>.md`
- `docs/test-specs/<feature-name>.md`
- `docs/exec-plans/<feature-name>.md`

局所的、低リスク、短時間で、既存architecture・公開interface・data・security・operationへ影響せず、受け入れ条件と検証方法が単純な場合は独立文書を省略できる。省略理由を開始時の報告またはExecPlanに記録し、影響を受ける既存文書は更新する。条件を満たさなくなった時点で文書を追加する。

## 全体文書の更新

次へ影響する場合は、機能別文書だけでなく関連する全体文書も更新する。

- architecture
- API
- database
- security
- deployment
- non-functional requirements

同じ詳細を複数文書へ複製せず、正本となる文書へ記載して他から参照する。

## 実装開始条件

要件、対象外、影響範囲、主要設計、受け入れ条件、テスト観点、必要なapproval、必要なExecPlanが実装可能な粒度で整理されていること。重大な未決事項が機能の安全性や互換性を左右する場合は本格実装を開始せず、調査・設計・PoCを進める。

## Traceability

中規模以上では、MarkdownのIDと関連文書欄を使い、可能な範囲で次を追跡する。

`Requirement ID → Design section → Test case ID → Automated test → Execution result`
