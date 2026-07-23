# System Build Workflow

## 目的

要件整理から新規システム全体を段階的に構築する。すべての文書を最初から完成版にせず、`Draft`から開始して設計・実装・検証に合わせて更新するliving documentationとして扱う。

## 適用条件

- 要件整理から新規システム全体を構築する
- repositoryにアプリケーション実装がほぼ存在しない
- 技術選定、architecture、data model、主要機能を新規に定義する
- 複数の主要機能をmilestone単位で実装する

## 開始時の報告

メインエージェントは、選択したmode、判定理由、予定成果物、主要工程、実装開始条件と現在の充足状況を日本語で報告する。ユーザー指定とrepository状態に重大な矛盾がある場合だけ停止し、軽微な曖昧さは仮定または`TBD`として明示する。

## 基本工程

1. 目的、対象利用者、解決する課題を整理する。
2. 機能要件をID付きで整理する。
3. 非機能要件と合否基準をID付きで整理する。
4. 対象範囲と対象外を定義する。
5. システム全体architectureを設計する。
6. componentを分割し、責務と境界を定義する。
7. data model、ownership、lifecycleを設計する。
8. APIおよびinterfaceを設計する。
9. authentication、authorization、securityを設計する。
10. deployment、operation、monitoringを設計する。
11. 重要な設計判断ごとにADRを作成する。
12. システム全体のテスト計画を作成する。
13. 主要機能を分割し、依存関係と実装優先順位を決める。
14. 主要機能ごとの設計書とテスト仕様書を作成する。
15. milestoneごとにExecPlanを作成する。
16. writer leaseの許可path内で段階的に実装する。
17. integration、system、acceptance testを実施する。
18. 要件、設計、テスト、実装の同期を確認する。
19. 成果、検証結果、未解決事項、運用上の注意を最終報告する。

## 原則必須の成果物

- `docs/requirements/system-requirements.md`
- `docs/requirements/non-functional-requirements.md`
- `docs/architecture/system-overview.md`
- `docs/architecture/component-architecture.md`
- `docs/architecture/data-architecture.md`
- `docs/test-plans/system-test-plan.md`
- 主要機能ごとの`docs/designs/<feature-name>.md`
- 主要機能ごとの`docs/test-specs/<feature-name>.md`
- 必要な`docs/adr/<decision-name>.md`
- milestoneごとの`docs/exec-plans/<milestone-name>.md`

文書は利用可能な情報で`Draft`として作成し、不明点を捏造しない。詳細は最も適切な正本文書に置き、他の文書からIDまたはlinkで参照する。

## 本格実装の開始条件

少なくとも次が`Draft`として存在し、重大な未決事項、仮定、approval待ちが整理されるまで、本格的な実装を開始しない。

- システムの目的
- 対象利用者
- 対象範囲と対象外
- 主要な機能要件
- 主要な非機能要件
- システムarchitecture
- component責務
- data model
- 主要なinterfaceまたはAPI
- error handling方針
- security方針
- 受け入れ条件
- システムテスト計画
- 未決事項と仮定
- 初回milestoneのExecPlan

ユーザーによる明示的approvalが必要な設計判断は、対象、選択肢、影響、推奨案をapproval待ちとして整理する。本格実装を保留しても、調査、要件整理、設計文書作成、risk低減のためのPoCは停止しない。PoCを本番実装として扱わない。

## Traceability

Markdownの要件ID、設計section、テストケースID、対応テスト、実行結果欄を使い、次を追跡する。

`Requirement ID → Design section → Test case ID → Automated test → Execution result`

文書とcodeの変更時はこの対応を更新し、完了時に孤立した要件、未検証の重要設計、対応不明の自動テストがないか確認する。
