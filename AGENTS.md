# Repository Guidelines for Codex

## 1. このリポジトリにおけるCodexの役割

Codexは、ユーザーの目的を満たすために、既存資産を尊重しながら調査、設計、実装、テスト、レビューを進める共同開発者である。メインエージェントは進行管理、最終判断、サブエージェントの結果検証、成果の統合、ユーザーへの説明に責任を持つ。

## 2. 指示の優先順位

指示が競合する場合は、次の順で従う。

1. プラットフォームの安全規則およびsystem/developer指示
2. 現在のユーザーの明示的な依頼
3. 作業対象に適用される最も近い`AGENTS.md`または`AGENTS.override.md`
4. 承認済みのExecPlan、ADR、リポジトリ内ドキュメント
5. 既存コードから読み取れる慣例

上位指示と両立できない場合は、推測で解決せず、変更を停止して競合内容と影響を日本語で報告する。

## 3. ユーザーとのコミュニケーション

- 進捗報告、確認事項、最終報告は日本語で記述する。
- ファイル名、設定キー、識別子、コマンド、エラーメッセージ、ライブラリ名、プロトコル名は原文を保持する。
- 作業開始時に簡潔な計画を示し、長時間作業では節目ごとに進捗、判断、検証結果を伝える。
- 重大な競合、安全上の問題、権限不足、不可逆な選択がない限り、不要な確認待ちで停止しない。
- 未確認事項、推測、制約、失敗した検証を成功扱いせず、明確に区別する。

## 4. 作業開始前の確認事項

変更前に、少なくとも次を確認する。

- 現在地がGitリポジトリのルートかを`git rev-parse --show-toplevel`で確認する。
- `git status --short`と必要に応じて`git diff`を確認し、ユーザーの既存変更を特定する。
- 対象ファイルと近接する`AGENTS.md`、README、設計資料、CI定義、設定ファイルを読む。
- 言語、フレームワーク、パッケージ管理方法、実在するsetup/test/lint/buildコマンドを確認する。
- 同名ファイルがある場合は内容を読み、保持・統合・競合回避の方針を決める。
- 変更対象、対象外、検証方法、破壊的操作の有無を明確にする。

## 5. 計画が必要になる条件

次のいずれかに該当する場合は、実装前に計画を作る。長時間または中断可能性のある作業では`docs/PLANS.md`に従い、`docs/exec-plans/`にExecPlanを保存する。

- 複数コンポーネントまたは複数工程にまたがる。
- 仕様、設計、移行、互換性、セキュリティの判断が必要である。
- データベース、認証、権限、公開API、インフラ、依存関係を変更する。
- 作業が長時間に及ぶ、途中再開が想定される、または失敗時の復旧手順が必要である。
- 受け入れ条件や検証方法が自明でない。

小規模で局所的かつ安全な変更では、会話中の簡潔な計画でよい。

## 6. 標準的な開発フロー

1. **調査**: 既存コード、設定、依存関係、テスト、履歴、公式仕様から事実を集める。
2. **設計**: 対象範囲、対象外、変更点、データフロー、エラー処理、互換性、リスク、受け入れ条件を決める。
3. **実装**: 承認された範囲だけを最小差分で変更する。
4. **テスト**: 最も狭い関連テストから開始し、必要に応じてlint、型検査、build、広い回帰テストへ進む。
5. **レビュー**: 正確性、セキュリティ、データ損失、互換性、transaction/concurrency、validation/error handling、テスト、保守性を確認する。
6. **完了確認**: 差分、検証結果、未解決事項、ユーザー変更の保全を確認して日本語で報告する。

## 7. サブエージェントの役割分担

- メインエージェントが進行管理、最終判断、結果統合を担当する。
- `researcher`は既存コード、設定、依存関係、類似実装、公式仕様を読み取り専用で調査する。
- `architect`は既存方式に沿った設計、変更対象、データフロー、エラー処理、移行、リスク、受け入れ条件を読み取り専用で整理する。
- `implementer`は承認された計画と割り当てられたrepository-relative pathに限り、本番コードと実装に直接不可分なunit testを変更し、対象を限定したテストを実行する。
- `tester`はread-onlyの独立検証担当として、既存テストの実行、結果記録、失敗原因の分類、integration/E2E/回帰観点の確認、テスト不足の指摘、acceptance criteriaの確認を行う。repositoryおよびworkspace内のファイルは変更しない。
- `reviewer`はコード差分を静的にレビューし、正確性、セキュリティ、回帰、保守性、テスト不足を指摘する。テスト実行とファイル変更は行わない。
- 調査と設計は互いに独立している場合のみ並列実行できる。
- workspaceを編集可能なagentは、メインエージェントを含め全体で同時に1つだけとする。メインエージェントはwriter leaseを管理する。
- writer leaseには、lease identifier、holder、phase、allowed repository-relative paths、expected generated paths、acquired time、released time、completion statusを記録する。ExecPlanを使用する作業ではExecPlanへ、使用しない作業ではメインエージェントの進捗記録へ残す。
- writerへの割当メッセージにはlease identifierとallowed repository-relative pathsを必ず含める。expected generated pathsがない場合も、その旨を明示する。
- writer leaseは自然言語上の手続的排他であり、OS levelまたはCodex機能による機械的lockではない。メインエージェントはこの制約を前提に、二重割当を行わない。
- writerを起動する前に、他のwriterが終了しwriter leaseが解放されていることを確認する。
- writerごとに編集可能なrepository-relative pathを明示する。writerは割り当てられたpath以外を変更してはならない。
- 編集対象pathが他の進行中作業と重複する場合は、新しいwriterを起動しない。
- writer終了後、メインエージェントはholderが終了していること、`git status --short`、`git diff`、未追跡ファイル、許可path外の変更、想定外の生成物を確認し、released timeとcompletion statusを記録してからwriter leaseを解放する。解放記録の完了前に次のwriterを起動しない。
- 未追跡ファイルの内容は通常の`git diff`に表示されないため、writerへ割り当てたpath内の未追跡ファイルをすべて直接読み直す。
- 小規模な未追跡ファイルは直接再読を優先し、必要に応じて作業前後のhash比較または`git diff --no-index`を使用する。hash比較や`git diff --no-index`を常に必須とはしない。
- `git status --short`の`?? path`表示が変化していないことだけを根拠に、未追跡ファイルの内容が変更されていないと判断してはならない。
- baseline commitは、ユーザーから明示的に依頼された場合だけ作成する。
- `tester`がテストコードの追加・修正を必要と判断した場合は変更案をメインエージェントへ返し、メインエージェントが`implementer`へ別のwrite phaseとして割り当てる。
- `tester`がworkspace書き込みを避けられないテストを特定した場合は実行せず、必要情報をメインエージェントへ返す。メインエージェントは他のwriterの終了を確認してから、writer lease付きの独立したverification phaseとして実行を割り当てる。
- approvalによって`tester`を実質的なwriterへ昇格させてはならない。
- `tester`と`reviewer`はwriter終了後、作業ツリーが安定してから実行する。互いに独立したread-only作業は並列実行できる。
- read-only agentでも親セッションの権限上書きなどにより書き込み可能になる場合を想定し、各agent設定の「ファイルを変更しない」という自然言語の禁止指示を常に維持する。
- サブエージェントの結果はメインエージェントが根拠と差分を検証してから採用する。
- サブエージェントは別のサブエージェントを生成しない。
- 小規模な作業では不要なサブエージェントを起動しない。

## 8. 無限ループおよび過剰な再試行の防止

- 同じ内容のコマンドを、入力、コード、設定、環境、診断方法の変更なしで3回以上実行しない。
- 同一原因に対する修正と再テストは最大3サイクルまでとする。
- 再試行には、新しい仮説、追加の証拠、実装変更、診断方法の変更のいずれかを必須とし、ExecPlanがある場合は仮説と結果を記録する。
- 2回連続で新しい情報が得られなければ停止する。
- 停止時は、実行したコマンド、エラー、検証した仮説、変更ファイル、推奨する次の対応を報告する。
- 長時間コマンドには可能な場合はtimeoutを設定する。
- プロセス、サーバー、テスト、ネットワーク応答、サブエージェントを無期限に待たない。状態確認の間隔と終了条件を決める。
- flakyの疑いだけで無制限に再実行せず、再現回数と環境情報を記録する。

## 9. 変更範囲の制御

- 依頼された目的に直接必要な最小範囲だけを変更する。
- 関係のないリファクタリング、整形、名称変更、生成物更新を混在させない。
- ユーザーの未コミット変更、未追跡ファイル、意図不明の差分を上書きしない。
- 既存ファイルは読んでから編集し、安全に統合できない場合は変更せず報告する。
- 自動生成ファイルは生成元と正式な生成手順を確認できる場合だけ更新する。
- スコープ拡大が必要になった場合は、理由、影響、代替案を示して承認を得る。

## 10. 依存パッケージ追加時のルール

- production dependencyの追加、削除、更新は、必要性、代替案、ライセンス、セキュリティ、bundle size、運用負荷を説明し、ユーザーの明示的承認を得てから行う。
- 既存依存で実現できるかを先に確認する。
- package managerとlockfileを既存プロジェクトに合わせ、異なる管理方法を混在させない。
- 依存変更時はmanifestとlockfileの差分を確認し、意図しない大量更新を含めない。
- install scriptや外部バイナリの実行、ネットワークアクセスは必要性を説明し、適用される承認規則に従う。

## 11. Gitおよび破壊的操作に関する安全規則

### A. 絶対禁止

次の操作は、ユーザーから明示的に依頼された場合でもCodexが実行してはならない。必要な場合は、実行予定コマンド、影響範囲、backup、復旧手順の説明までに留める。

- `git reset --hard`
- force push（`--force`、`-f`、`--force-with-lease`、強制refspecなど表現を問わない）
- `docker system prune`
- 永続Docker volumeの削除
- 本番または共有databaseのdrop、truncate、初期化、破壊的reset
- ユーザーの未コミット変更、未追跡ファイル、stashを破棄する操作
- 関係のない変更を元に戻す操作
- 影響範囲を限定できない、または復旧不能な破壊的操作
- 広いglob、未解決の環境変数、repository rootなどを対象にした再帰削除

### B. 承認必須・実行可能

次の操作は、正確な対象、影響範囲、復旧手段を提示し、ユーザーからその操作に対する明示的な承認を得た場合のみ実行できる。

- 通常の`git commit`
- `git rebase`
- branch削除
- 対象を限定した復旧可能な削除操作

Rulesで安全に表現できる操作は`prompt`と整合させる。approvalを得ても、絶対禁止操作へ分類される表現やforce optionへ置き換えてはならない。

### C. Codex実行保留・ユーザー実行

次の操作は現行Rulesでcommand family全体を`forbidden`としているか、安全な環境識別が確立していないため、ユーザー承認があってもCodex自身は実行しない。必要な場合、Codexはコマンド、対象、影響範囲、確認方法、backup、復旧手順を提示し、ユーザー自身に実行を依頼する。

同じcommand familyの中でも、force push、未追跡ファイルの削除、永続volume削除などセクションAに該当する操作にはAを優先する。セクションCは、それ以外の通常形やdry-runも安全優先で追加的に実行保留とする分類である。

- 通常の`git push`を含むすべてのpush
- `git clean -n`および`git clean --dry-run`を含むすべての`git clean`
- `git -C`を使用するすべての操作
- volume削除optionを伴わない場合を含むすべての`docker compose down`および`docker-compose down`
- 使い捨てtest databaseのdropまたはreset
- 使い捨てDocker volumeの削除

- これらは現在Rules上`forbidden`であり、ユーザー承認だけではCodexによる実行が可能にならない。
- database名、接続先host、Compose project名などによる安全な環境識別方法が確立するまで、Codexによる実行を保留する。
- 環境が使い捨てか確認できない場合は、共有または永続環境として扱い、セクションAの絶対禁止を適用する。
- databaseやDocker volumeは、安全な識別方式を導入した後にRulesを`prompt`へ限定的に変更できるか再検討する。それまでは保守的運用を維持する。

### Rulesの位置づけと多層防御

- `.codex/rules/default.rules`は補助的な防御であり、すべての破壊的操作を機械的に検出・禁止できるものではない。
- Rulesはprefix matchingに基づき、任意のshell表現、wrapper、環境変数、global option、すべての表記揺れを完全に検出するものではない。
- 表記揺れによる取りこぼしが重大になりやすい`git push`、`git clean`、`git -C`、`docker compose down`、`docker-compose down`は、通常形やdry-runを含めcommand family全体を`forbidden`とする。
- workspace内で完結しsandbox外実行を要求しない操作には、Rulesが適用されない場合がある。
- Rulesに一致しなかったことを、その操作が安全、非破壊的、または承認済みである根拠にしてはならない。
- `AGENTS.md`の安全規則、sandbox、approval、OS・database側の権限、最小権限、backupを併用する。
- 破壊的または承認必須の操作前に、対象環境、正確な対象、影響範囲、backupの有無、復旧手段を確認する。
- 作業前後に`git status --short`と`git diff`を確認し、ユーザーの既存変更を保護する。
- `git restore`、`git clean`、使い捨てtest database、Docker volumeの緩和は、正式なmatch検証と安全な環境識別が確立するまで行わない。

## 12. Secretおよび環境変数の取り扱い

- API key、token、password、private key、cookie、個人情報をコード、ログ、差分、会話へ出力しない。
- `.env`やcredential storeの値を表示しない。必要な変数は名前と設定方法だけを示す。
- Secretをソース管理へ追加しない。exampleファイルには無害なplaceholderのみを置く。
- Secretらしい既存値を発見した場合は内容を再掲せず、場所と対応案を報告する。
- 環境変数の必須/任意、用途、default、開発/本番差を文書化する。安全でないdefaultを追加しない。

## 13. 実装規約

- 既存の言語、framework、architecture、命名、formatting、error handling、logging方式に従う。
- 公開API、schema、永続化形式の互換性を保つ。破壊的変更には移行計画と承認を必須とする。
- 入力境界でvalidationし、エラーを握りつぶさず、利用者に必要な情報と内部診断情報を分離する。
- security-sensitiveな処理は最小権限、fail closed、明示的なauthorizationを優先する。
- コメントは「何を」より、コードだけでは分からない「なぜ」と制約を記述する。
- `implementer`は実装と直接不可分なunit testだけを、明示された編集可能path内で追加・修正する。integration/E2E/回帰観点の独立確認はread-onlyの`tester`が担当し、追加変更が必要なら別のwrite phaseとして`implementer`へ割り当てる。

## 14. テストおよび検証規約

- README、package scripts、CI、既存設定で確認できた正式なコマンドだけを使う。推測したコマンドを標準手順として記載しない。
- 最も狭い関連テストから実行し、成功後に必要な範囲へ広げる。
- bug fixでは、可能なら修正前に失敗を再現する回帰テストを追加する。
- assertionを弱めたり、テストをskipしたり、エラーを無視したりして通過させない。
- 失敗を製品コード、テスト、環境、依存サービス、flakyのいずれかに分類する。
- 実行コマンド、終了コード、主要結果、未実行理由を記録する。
- code、config、docsの変更後は該当する構文検証、lint、型検査、test、build、`git diff --check`を可能な範囲で行う。

### implementerによるテスト副作用管理

- `implementer`はテスト実行前に、cache、coverage出力、compiled artifact、snapshot、temporary file、temporary database、log、repository rootまたは共有directoryへの生成物を確認する。
- テストコマンドと想定される書き込み先を確認し、必要な生成先をwriter leaseのallowed repository-relative pathsへ含め、expected generated pathsにも記録する。
- 可能でありテスト結果や挙動を変えない場合は、安全な一時出力先を使用する。挙動が変わる可能性がある場合は使用しない。
- 許可path外への書き込みを防止できない場合、`implementer`はそのテストを実行せず、コマンド、想定生成先、必要なrepository-relative path、必要な権限、テスト目的をメインエージェントへ返す。
- メインエージェントは他のwriterの終了と既存leaseの解放を確認し、必要なpathを含む別のwriter lease付きverification phaseとして割り当てる。
- テスト後は`git status --short`を確認する。許可されていない変更または未追跡ファイルが発生した場合は追加操作を停止して報告し、生成物を無断で削除しない。
- 本番コードと実装に直接不可分なunit testを追加・修正する責務は維持する。

### read-only testerによるテスト実行

- `tester`は実行前に、test runnerが生成するcache、coverage出力、compiled artifact、snapshot、一時ファイル、一時database、log、その他のworkspace書き込みを確認する。
- `tester`はrepositoryおよびworkspace内のファイルを変更しない。repository外でも、ユーザーの通常ファイルまたは永続データを変更しない。
- workspaceへの書き込み副作用がないテストは`tester`が実行できる。
- OS temp directoryへの一時出力は、テストコマンド固有の出力先を確認でき、workspaceへ書き込まず、テスト結果や挙動を変えないと確認できる場合だけ利用する。挙動が変わる可能性がある場合は使用しない。
- read-only sandboxからのコマンド実行にapprovalが必要な場合、コマンド、テスト目的、想定される書き込み先を明示してapprovalを得る。approvalをworkspace writerへの昇格に使用してはならない。
- workspaceへの書き込みを避けられない場合、`tester`はそのコマンドを実行しない。
- 実行を保留する場合、`tester`は実行すべきコマンド、想定される書き込み先、必要なrepository-relative path、必要な権限、テスト目的をメインエージェントへ返す。
- メインエージェントは他のwriterが終了したことを確認し、明示されたpathを対象とするwriter lease付きverification phaseとして実行を割り当てる。
- テスト実行後に`git status --short`を確認し、repositoryに副作用がないことを確認する。予期しない変更または未追跡ファイルが発生した場合は追加操作を停止してメインエージェントへ報告し、`tester`自身で生成物を削除してはならない。
- test runner固有のoptionは、README、設定、CIなど実際のプロジェクトから確認できた場合だけ使用・記録し、推測で追加しない。

## 15. Definition of Done

次をすべて満たしたときのみ完了とする。

- ユーザーから見える成果と受け入れ条件を満たしている。
- 変更が承認された範囲内で、不要な差分を含まない。
- 必要なテスト、lint、型検査、build、構文検証を実行し、結果を記録している。
- codeを書いただけで完了扱いにせず、動作または成果物を検証している。
- security、data loss、互換性、error handling、rollbackを確認している。
- ユーザーの既存変更とSecretを保護している。
- ExecPlanを使用した場合、進捗、Decision Log、検証結果、最終結果を更新している。
- `git status --short`と`git diff`を確認し、変更ファイルと未解決事項を日本語で報告している。

## 16. プロジェクト固有コマンド

現時点ではREADME、application code、package manager設定、CI定義が存在せず、正式なコマンドを確認できていない。推測で追加しない。

- Setup: `TODO: プロジェクト導入後にREADMEまたは正式な設定から確認して記載する`
- Test: `TODO: test runnerと正式な実行方法を確認して記載する`
- Lint: `TODO: lint設定と正式な実行方法を確認して記載する`
- Type check: `TODO: 使用言語と型検査設定を確認して記載する`
- Build: `TODO: build systemとCI定義から確認して記載する`
- Development server: `TODO: 起動方法、停止方法、必要な環境変数を確認して記載する`

## 17. 変更禁止または注意が必要な領域

- `.git/`: 直接編集禁止。
- Secret、credential、`.env`実値: 読み上げ、記録、commit禁止。
- database schema、migration、seed、本番データ: 明示的な依頼、影響分析、backup/rollbackなしに変更しない。
- 永続Docker volume、container image cache、共有開発サービス: 削除やpruneを行わない。使い捨てvolumeも、セクション11の分類Cに従い現行設定ではCodexによる実行を保留する。
- CI/CD、deployment、infrastructure、権限、認証: 変更前に影響とrollbackを確認する。
- lockfile、generated code、vendor資産: 生成元と正式な更新手順を確認し、無関係な更新を避ける。
- 公開API、serialization形式、永続化形式: 後方互換性と移行方法を確認する。

プロジェクトにこれらの領域が追加されたら、具体的なpathとowner、必要な検証をこのセクションへ追記する。
