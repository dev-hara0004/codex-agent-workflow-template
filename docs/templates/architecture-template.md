# Architecture: <document name>

> 不要な項目は`N/A`と明記するか削除できる。不明点は`TBD`として未決事項へ置く。図を作成できる場合はMermaidなどのtext-based diagramを優先する。

- Status: Draft | In Review | Approved | Superseded
- Owner: <owner>
- Created: YYYY-MM-DD
- Updated: YYYY-MM-DD

## 目的

## 対象範囲

## 要件との対応

| Requirement ID | Design section | 補足 |
| --- | --- | --- |
| `<REQ-ID>` | `<section>` | `<note>` |

## System Context

```mermaid
flowchart LR
  User["User"] --> System["System"]
  System --> External["External system"]
```

## Component構成

## Component責務

| Component | 責務 | 所有data | 提供interface | 依存先 |
| --- | --- | --- | --- | --- |
| `<component>` | `<responsibility>` | `<data>` | `<interface>` | `<dependency>` |

## Data Flow

## External Systems

## Interface / API

## Data Model

## State Management

## Validation

## Error Handling

## Authentication / Authorization

## Security

## Logging / Monitoring

## Deployment

## Scaling

## Failure Recovery

## Trade-off

## Risks

| Risk | 影響 | 可能性 | Mitigation | Owner |
| --- | --- | --- | --- | --- |
| `<risk>` | `<impact>` | `<likelihood>` | `<mitigation>` | `<owner>` |

## 未決事項

## 関連ADR

- `<docs/adr/...>`

## 関連文書

## 更新履歴

| Date | Author | 変更内容 |
| --- | --- | --- |
| YYYY-MM-DD | `<name>` | 初版 |
