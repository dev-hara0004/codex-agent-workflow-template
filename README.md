# Safe Codex Development Template

Codexと共同で、安全かつ継続的にアプリケーション開発を進めるための初期設定テンプレートです。

このテンプレートは、永続的な開発ルール、agent間の責務分離、長時間作業の記録、無限ループ防止、破壊的操作への多層防御を、repository単位で導入します。ルール本文とユーザーへの報告は原則として日本語を使用します。

## 主な特徴

- `AGENTS.md`によるrepository共通の開発・安全規則
- researcher、architect、implementer、tester、reviewerの責務分離
- 同時writerを1つに制限するwriter lease運用
- ExecPlanによる長時間作業の進捗・判断・検証結果の永続化
- 同一commandや同一原因に対する過剰な再試行の防止
- Git、database、Docker volumeなどの破壊的操作への保守的な制限
- network accessを初期状態で無効化した`workspace-write` sandbox
- Rules、sandbox、approval、OS・database権限、backupを組み合わせた多層防御

## ファイル構成

```text
AGENTS.md
.codex/
├── config.toml
├── agents/
│   ├── researcher.toml
│   ├── architect.toml
│   ├── implementer.toml
│   ├── tester.toml
│   └── reviewer.toml
└── rules/
    └── default.rules
docs/
├── PLANS.md
├── exec-plans/
│   └── .gitkeep
├── architecture/
│   └── .gitkeep
└── adr/
    └── .gitkeep
```

| ファイル | 役割 |
| --- | --- |
| `AGENTS.md` | Codexが継続的に従う開発フロー、安全規則、完了条件 |
| `.codex/config.toml` | approval、sandbox、network、subagent上限のproject設定 |
| `.codex/agents/*.toml` | custom agentごとの責務、権限、停止条件 |
| `.codex/rules/default.rules` | sandbox外commandに対する補助的なexecpolicy Rules |
| `docs/PLANS.md` | 長時間作業で使用するExecPlan規約とtemplate |
| `docs/exec-plans/` | 個別作業のExecPlan保存先 |
| `docs/architecture/` | architecture資料の保存先 |
| `docs/adr/` | Architecture Decision Recordの保存先 |

## 導入方法

### GitHub Template Repositoryから利用する場合

1. GitHub上でこのrepositoryの「Template repository」を有効にします。
2. 「Use this template」から新しいrepositoryを作成します。
3. 新しいrepositoryをcloneし、`AGENTS.md`と`.codex/`の内容を確認します。
4. このREADMEの「プロジェクト導入時の調整」を実施します。
5. 小規模で復旧容易な作業を使い、agent分担とwriter leaseを一巡させます。

### 既存repositoryへ導入する場合

repository rootへ`AGENTS.md`、`.codex/`、`docs/PLANS.md`をコピーします。

既存の同名ファイルがある場合は上書きせず、適用範囲、指示の優先順位、既存ルールとの競合を確認して統合してください。階層ごとに異なる規則が必要な場合は、対象directoryへより近い`AGENTS.md`または`AGENTS.override.md`を配置します。

Codexのproject設定として利用する際は、内容を確認したうえでrepositoryをtrusted projectとして扱ってください。project `.codex` layerとproject-local Rulesは、trustedなrepositoryでの利用を前提とします。

## 初期設定

`.codex/config.toml`は次の安全側defaultを使用します。

| 設定 | 値 | 意図 |
| --- | --- | --- |
| `approval_policy` | `on-request` | sandbox境界を越える操作などでapprovalを求める |
| `sandbox_mode` | `workspace-write` | repository内の通常編集を可能にする |
| `sandbox_workspace_write.network_access` | `false` | 必要になるまでcommandのnetwork accessを無効にする |
| `agents.max_threads` | `4` | read-only調査などの限定的な並列実行を可能にする |
| `agents.max_depth` | `1` | subagentによる再帰的なsubagent生成を防ぐ |

親セッションで選択したpermission modeなどのruntime overrideがcustom agentへ影響する場合があります。そのため、read-only agentにはsandbox設定だけでなく、自然言語でもファイル変更禁止を指定しています。

## Agentの責務

| Agent | 主な責務 | 書き込み |
| --- | --- | --- |
| `researcher` | 既存コード、設定、依存関係、公式仕様の根拠調査 | 禁止 |
| `architect` | 設計案、データフロー、移行、risk、受け入れ条件の整理 | 禁止 |
| `implementer` | 本番コードと直接不可分なunit testの実装 | writer leaseの許可path内のみ |
| `tester` | 既存テストの動的な独立検証、失敗分類、回帰観点の整理 | repository・workspace内は禁止 |
| `reviewer` | コード差分の静的レビュー | 禁止 |
| メインエージェント | 進行管理、writer lease、結果統合、最終判断 | activeなwriter leaseがある場合のみ |

subagentは別のsubagentを起動しません。workspaceを編集可能なagentは、メインエージェントを含め同時に1つだけです。

## Writer Lease

writer leaseは、複数agentによる同時編集を防止するための手続的な排他規則です。OS levelまたはCodex機能による機械的lockではありません。

各leaseには次を記録します。

- lease identifier
- holder
- phase
- allowed repository-relative paths
- expected generated paths
- acquired time
- released time
- completion status

writer終了後は、holderの終了、`git status --short`、`git diff`、未追跡ファイル、許可path外の変更、想定外の生成物を確認してからleaseを解放します。

長時間作業では、`docs/PLANS.md`のtemplateを使ってExecPlanへleaseを記録します。

## テスト方針

implementerは、実装と直接不可分なunit testを担当します。テスト実行前にcache、coverage、compiled artifact、snapshot、temporary database、logなどの生成先を確認し、writer leaseの許可pathへ含めます。

testerはread-onlyの独立検証担当です。repositoryやworkspaceへ書き込まないテストだけを直接実行します。OS temp directoryを利用できるのは、出力先を特定でき、workspaceへ書き込まず、テスト結果や挙動を変えない場合だけです。

workspace書き込みを避けられない検証は、メインエージェントへ返し、別のwriter lease付きverification phaseとして実行します。

## 再試行と停止条件

- 同じcommandを、入力、コード、設定、環境、診断方法の変更なしで3回以上実行しない
- 同一原因に対する修正と再テストは最大3サイクル
- 再試行には新しい仮説、証拠、実装変更、診断方法変更のいずれかが必要
- 2回連続で新しい情報が得られなければ停止
- 長時間commandには可能な場合timeoutを設定
- 停止時はcommand、error、仮説、変更ファイル、推奨する次の対応を報告

ExecPlanを使用する場合は、再試行の仮説と結果、blocker、再開条件を文書へ残します。

## 安全規則

操作は大きく次の3種類に分類されます。詳細は`AGENTS.md`を参照してください。

### 絶対禁止

ユーザーから依頼やapprovalがあってもCodexは実行しません。

- `git reset --hard`
- force push
- `docker system prune`
- 永続Docker volumeの削除
- 本番・共有databaseのdrop、truncate、初期化、破壊的reset
- 未コミット変更、未追跡ファイル、stashを破棄する操作
- 影響範囲を限定できない、または復旧不能な破壊的操作

### Approval必須・実行可能

- 通常の`git commit`
- `git rebase`
- branch削除
- 対象を限定した復旧可能な削除操作

### Codex実行保留・ユーザー実行

安全側の初期設定として、次のcommand familyはCodexから実行しません。

- すべての`git push`
- dry-runを含むすべての`git clean`
- すべての`git -C`
- すべての`docker compose down`と`docker-compose down`
- 使い捨てtest databaseのdrop/reset
- 使い捨てDocker volumeの削除

必要な場合、Codexはcommand、対象、影響範囲、確認方法、backup、復旧手順を提示し、ユーザー自身に実行を依頼します。

## Rulesの位置づけ

`.codex/rules/default.rules`は、sandbox外で実行しようとするcommandに対する補助防御です。prefix matchingに基づくため、任意のshell wrapper、global option、環境変数、すべての表記揺れを完全には検出しません。

Rulesに一致しなかったことを、安全、非破壊的、またはapproval済みである根拠にしないでください。`AGENTS.md`、sandbox、approval、OS・database権限、最小権限、backupを併用します。

## ExecPlan

次のような作業では、`docs/PLANS.md`に従って`docs/exec-plans/`へExecPlanを作成します。

- 複数componentや複数milestoneにまたがる
- database migration、認証、権限、公開API、infra、dependencyを変更する
- 長時間作業、外部service待ち、中断・引き継ぎが想定される
- 設計判断、互換性、rollbackを記録する必要がある

ExecPlanは作業開始時だけの計画書ではなく、進捗、発見事項、Decision Log、検証結果、最終結果を継続的に更新するliving documentです。

## プロジェクト導入時の調整

このテンプレートを実際のアプリケーションへ導入したら、少なくとも次を更新してください。

- `AGENTS.md`のsetup、test、lint、type check、build、development serverのTODO
- 使用言語、framework、package manager、lockfileの規約
- test runnerが生成するcache、coverage、compiled artifact、snapshot、logのpath
- database名、接続先host、Compose project名などの環境識別方法
- schema、migration、deployment、generated codeなど注意が必要なpath
- CIで実行する正式な検証command
- project固有のDefinition of Done

README、package scripts、CI、既存設定から確認できたcommandだけを記載し、推測したcommandを標準手順にしないでください。

## 検証

### TOML

Python 3.11以降では、標準libraryの`tomllib`でTOMLを解析できます。

```powershell
python -c "import pathlib,tomllib; files=[pathlib.Path('.codex/config.toml'),*pathlib.Path('.codex/agents').glob('*.toml')]; [tomllib.loads(p.read_text(encoding='utf-8')) for p in files]; print(f'TOML OK: {len(files)} files')"
```

### Rules

利用中のCodex CLIで`codex execpolicy check`が使用できる場合は、実際のRules engineで代表commandを検証します。

```powershell
codex execpolicy check --pretty --rules .codex/rules/default.rules -- git push origin main
```

期待するdecisionは`forbidden`です。CLIが実行できない場合は、正式検証が未実施であることを記録し、成功扱いにしないでください。

### Git差分

```powershell
git diff --check
git status --short
git diff
```

未追跡ファイルの内容は通常の`git diff`に表示されません。対象ファイルを直接読み直し、必要に応じてhashまたは`git diff --no-index`で確認してください。

## 既知の制約

- Rulesはprefix matchingによる補助防御であり、command表現を完全には網羅しない
- writer leaseは自然言語上の手続的排他であり、機械的lockではない
- `git push`、`git clean`、`git -C`、`docker compose down`などはユーザーの手動実行が必要
- 実際のproject commandはアプリケーション導入後に追記する必要がある
- Codexの機能、設定key、Rules仕様は更新される可能性があるため、定期的に公式documentと照合する

## GitHub公開前チェック

- Secret、credential、`.env`実値、個人情報を含んでいない
- local環境固有の絶対pathを含んでいない
- 未追跡ファイルを直接確認した
- TOMLとRulesを可能な範囲で検証した
- 意図的な安全制限と手動操作をREADMEに記載した
- repositoryの公開範囲に適したLICENSEを選択した
- `git status --short`と最終差分を確認した

## License

このテンプレートは[MIT License](LICENSE)の下で公開します。

Copyright (c) 2026 dev-hara0004
