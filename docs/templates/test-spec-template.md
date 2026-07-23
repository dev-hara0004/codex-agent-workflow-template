# 機能テスト仕様書: <feature name>

> 機能別の検証条件とtest caseを記載する。不要な項目は`N/A`と理由を記載するか削除できる。不明点は`TBD`として未実施項目または未決事項へ置く。

- Status: Draft | In Review | Approved | Superseded
- Owner: <owner>
- Created: YYYY-MM-DD
- Updated: YYYY-MM-DD

## 対象機能

## 関連要件ID

## 関連設計書

- `<docs/designs/...#section>`

## 目的

## 対象範囲

## 対象外

## 前提条件

## Test Environment

## Test Data

## テスト観点

### 正常系

### 異常系

### 境界値

### Validation

### Authorization

### Security

### Concurrency

### Failure Recovery

### Compatibility

### Regression

## テストケース

test case IDは文書内で一意にし、削除したIDを別caseへ再利用しない。例: `TEST-<FEATURE>-001`。

| ID | 要件ID | 種別 | 前提条件 | 操作・入力 | 期待結果 | 自動/手動 | 対応テスト | 状態 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TEST-<FEATURE>-001` | `<REQ-ID>` | 正常系 | `<precondition>` | `<action / input>` | `<expected result>` | 自動 | `<test path / name>` | Draft |

## 合否基準

## 未実施項目

| Test ID / 観点 | 理由 | Risk | 代替evidence | 実施予定 |
| --- | --- | --- | --- | --- |
| `<ID>` | `<reason>` | `<risk>` | `<evidence or N/A>` | `<date / milestone>` |

## 実行結果

| Date | Test ID / command | Environment | Result | Evidence | Defect |
| --- | --- | --- | --- | --- | --- |
| YYYY-MM-DD | `<ID / command>` | `<environment>` | Not Run | `<path>` | `N/A` |

## 更新履歴

| Date | Author | 変更内容 |
| --- | --- | --- |
| YYYY-MM-DD | `<name>` | 初版 |
