# 非機能要件書: <system name>

> 不要なcategoryは`N/A`と理由を記載するか削除できる。不明な数値を捏造せず、測定方法とともに`TBD`へ置く。

- Status: Draft | In Review | Approved | Superseded
- Owner: <owner>
- Created: YYYY-MM-DD
- Updated: YYYY-MM-DD

## 品質目標と優先順位

## 非機能要件

IDは文書内で一意にし、categoryごとに連番を管理する。

| ID | Category | 要件 | 測定条件 | 合否基準 | 優先度 | 状態 |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-NFR-PERF-001` | performance | `<response / throughput goal>` | `<workload and environment>` | `<threshold>` | Must | Draft |
| `REQ-NFR-AVAIL-001` | availability | `<service window / SLO>` | `<period>` | `<threshold>` | Must | Draft |
| `REQ-NFR-REL-001` | reliability | `<reliability goal>` | `<conditions>` | `<threshold>` | Must | Draft |
| `REQ-NFR-SCALE-001` | scalability | `<growth goal>` | `<load pattern>` | `<threshold>` | Should | Draft |
| `REQ-NFR-SEC-001` | security | `<control / property>` | `<threat or standard>` | `<evidence>` | Must | Draft |
| `REQ-NFR-PRIV-001` | privacy | `<data handling goal>` | `<data class / jurisdiction>` | `<evidence>` | Must | Draft |
| `REQ-NFR-A11Y-001` | accessibility | `<accessibility goal>` | `<user / platform>` | `<standard or checks>` | Should | Draft |
| `REQ-NFR-MAINT-001` | maintainability | `<maintenance goal>` | `<change scenario>` | `<evidence>` | Should | Draft |
| `REQ-NFR-OBS-001` | observability | `<logs / metrics / traces goal>` | `<incident scenario>` | `<evidence>` | Must | Draft |
| `REQ-NFR-BR-001` | backup / recovery | `<RPO / RTO / restore goal>` | `<failure scenario>` | `<threshold / drill>` | Must | Draft |
| `REQ-NFR-COMP-001` | compatibility | `<supported environment>` | `<version / client>` | `<matrix result>` | Should | Draft |
| `REQ-NFR-OPS-001` | operational constraints | `<operation constraint>` | `<environment>` | `<evidence>` | Must | Draft |

## 合否基準の検証方法

| Requirement ID | Test level / method | Environment | Evidence | Owner |
| --- | --- | --- | --- | --- |
| `REQ-NFR-PERF-001` | `<performance test>` | `<environment>` | `<report path>` | `<owner>` |

## Trade-offと優先順位競合

## 未決事項

| ID | 内容 | 判断に必要な情報 | Owner | 影響 |
| --- | --- | --- | --- | --- |
| `OPEN-NFR-001` | `<TBD>` | `<evidence>` | `<owner>` | `<impact>` |

## 関連文書

## 更新履歴

| Date | Author | 変更内容 |
| --- | --- | --- |
| YYYY-MM-DD | `<name>` | 初版 |
