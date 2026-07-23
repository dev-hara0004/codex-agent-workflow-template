# ExecPlan Guidelines

## 目的

ExecPlanは、長時間、複数工程、中断可能、または復旧計画を必要とする作業について、目的、判断、進捗、検証結果を永続化するための実行計画である。別の担当者または将来のCodexが、会話履歴に依存せず安全に作業を再開できる状態を作る。

ExecPlanは`docs/exec-plans/`にMarkdownで保存する。推奨ファイル名は`YYYY-MM-DD-short-topic.md`とする。実装中も更新するliving documentであり、着手前だけの計画書にしない。

ExecPlanは今回の作業手順、進捗、判断、検証結果を管理する文書であり、恒久的な要件書、architecture設計書、機能設計書、テスト計画書、テスト仕様書、ADRの代替ではない。設計や検証条件の詳細は対応する正本文書へ記載し、ExecPlanからpath、section、IDで参照する。文書ごとの役割と作業モード別の要否は`AGENTS.md`と`docs/workflows/`に従う。

## ExecPlanが必要な作業

- 複数コンポーネント、複数マイルストーン、または複数担当にまたがる作業
- database migration、認証、権限、公開API、infra、dependency変更を含む作業
- 中断、引き継ぎ、長時間コマンド、外部サービス待ちが想定される作業
- 設計上の選択、互換性、rollback、安全上の判断を記録する必要がある作業

局所的で短時間かつ容易にrollbackできる変更では、会話内の簡潔な計画で代替できる。

## 状態表記

マイルストーンと作業項目には、次のいずれかを明記する。

- `completed`: 実装だけでなく、定義した検証まで完了した。
- `in_progress`: 現在作業中。完了部分と残作業を記載する。
- `blocked`: 継続を妨げるblockerがある。原因、必要な判断・権限・外部状態、再開条件を記載する。
- `pending`: 未着手。

曖昧な「ほぼ完了」は使用しない。

## 必須セクション

すべてのExecPlanに、少なくとも次を含める。

### 1. 目的とユーザーから見える成果

解決する問題、期待される利用者の体験、完了後に観察できる変化を記載する。内部実装だけを目的にしない。

### 2. 対象範囲

変更するcomponent、file、interface、data、documentを列挙し、なぜ必要かを示す。

### 3. 対象外

関連するが今回変更しない事項を明記し、無意識なscope拡大を防ぐ。

### 4. 現在の構成と関連ファイル

変更前のarchitecture、重要なdata flow、entry point、関連test/config、既存の類似実装をpath付きで説明する。

### 5. 前提条件

必要なtool、version、環境変数名、service、権限、project stateを記載する。Secretの値は記載しない。

### 6. 受け入れ条件

検証可能な箇条書きにする。正常系、重要な異常系、互換性、security、data preservationを必要に応じて含める。

### 7. マイルストーン

順序、依存関係、各マイルストーンの成果物と検証方法を記載する。大きすぎる工程は、独立に確認できる単位へ分割する。

### 8. 進捗

各項目へ`completed`、`in_progress`、`blocked`、`pending`と更新日時を付ける。各マイルストーン後に必ず更新する。

### 9. 発見事項

作業中に分かった既存仕様、予想外の制約、再現条件、performance/security上の知見を、根拠となるfileやcommandとともに追記する。

### 10. Decision Log

重要な判断ごとに日付、決定、理由、検討した代替案、trade-off、影響範囲を記録する。後から結果が変わった場合は消さずに、新しい決定として追記する。

### 11. 検証結果

実行した正確なcommand、実行場所、終了コード、結果要約を記録する。未実行項目は理由と残るriskを記載し、成功扱いにしない。

### 12. 復旧およびrollback手順

安全な中断方法、部分変更の識別方法、rollback順序、backup/restore、互換性維持手順を記載する。ユーザーの既存変更を巻き戻す手順を含めない。

### 13. 最終結果と振り返り

実現した成果、受け入れ条件の達成状況、変更file、残課題、運用上の注意、次回改善点を記載する。

## 更新規則

- 各マイルストーン後に進捗、発見事項、Decision Log、検証結果を更新する。
- codeを書いただけでは`completed`にしない。受け入れ条件に対応する検証が必要である。
- 実行した検証commandと結果を、そのまま再実行できる粒度で記録する。
- 再試行時は、前回と異なる新しい仮説、追加証拠、実装変更、診断方法変更のいずれかを記録する。
- 同一原因の修正と再テストは最大3サイクル、同じcommandの変更なし再実行は3回未満、2回連続で新情報がなければ停止する。
- 作業停止時は`blocked`として、blocker、影響、試したこと、必要な入力、推奨する次の対応、再開条件を記録する。
- 部分完了時は、現在のGit差分、変更file、最後に成功した検証、次に実行する具体的な1手を残す。
- 計画から逸脱した場合は、古い記述を黙って削除せずDecision Logへ理由を記載して計画を更新する。

## Writer Lease記録

workspaceを編集するphaseがあるExecPlanでは、同時writerを1つに制限するため、writer leaseを次の形式で記録する。これは自然言語上の手続的排他であり、OS levelまたはCodex機能による機械的lockではない。

| Lease ID | Holder | Phase | Allowed repository-relative paths | Expected generated paths | Acquired | Released | Completion status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `<lease-id>` | `<agent or main>` | `<phase>` | `<paths>` | `<paths or none>` | `YYYY-MM-DD HH:MM TZ` | `-` | `active` |

- writerへの割当メッセージには、lease identifierとallowed repository-relative pathsを必ず含める。
- lease取得前に他のwriterが終了し、先行leaseのreleased timeとcompletion statusが記録済みであることを確認する。
- writer終了時はholderの終了、Git差分、未追跡ファイル、許可path外の変更、想定外の生成物を確認し、released timeと`completed`、`incomplete`、`blocked`のいずれかを記録する。
- release確認が完了するまで、次のwriterへleaseを割り当てない。

## ExecPlan Template

```markdown
# <作業名>

- Owner: <main agent / user>
- Created: YYYY-MM-DD
- Updated: YYYY-MM-DD HH:MM TZ
- Overall status: pending | in_progress | blocked | completed

## 1. 目的とユーザーから見える成果

## 2. 対象範囲

## 3. 対象外

## 4. 現在の構成と関連ファイル

## 5. 前提条件

## 6. 受け入れ条件

- [ ] <検証可能な条件>

## 7. マイルストーン

1. [pending] <成果物と検証方法>

## 8. 進捗

- YYYY-MM-DD HH:MM TZ [pending] <項目>

### Writer Lease

| Lease ID | Holder | Phase | Allowed repository-relative paths | Expected generated paths | Acquired | Released | Completion status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `<lease-id>` | `<agent or main>` | `<phase>` | `<paths>` | `<paths or none>` | `YYYY-MM-DD HH:MM TZ` | `-` | `active` |

## 9. 発見事項

- <事実、根拠、影響>

## 10. Decision Log

- YYYY-MM-DD: <決定> — <理由、代替案、trade-off>

## 11. 検証結果

| Date | Command | Exit | Result |
| --- | --- | ---: | --- |
| YYYY-MM-DD | `<command>` | - | 未実行 |

## 12. 復旧およびrollback手順

## 13. 最終結果と振り返り
```
