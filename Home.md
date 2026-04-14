## 📝 このリポジトリで設定したことのメモ

### ブランチ
- [ ] 以下2つのブランチを作成した

1. `main` ブランチ（デフォルトの `master` ブランチを `main` ブランチに改名した）
2. `production` ブランチ（`main` ブランチから作成した）

### Settings
#### General
- Default branch
    - [ ] デフォルトブランチを `main` に変更した
- Releases
    - [ ] `Enable release immutability` のチェックボックスにチェックを入れ、この機能を有効化した（公開済みのリリースを変更不可にし、そのリリースが改ざんされていないことを保証するための機能）
- Pull Requests
    - [ ] `Allow squash merging` の `Default commit message` を `Pull request title` にした
    - [ ] `Always suggest updating pull request branches` にチェックを入れた（PR のブランチの最新化を常に促す。`Update branch` ボタンを使えるようにする。）
    - [ ] `Allow auto-merge` にチェックを入れた（Dependabot が自動生成した依存関係バージョンアップ PR を、 GitHub Actions を介して自動マージするため）
    - [ ] `Automatically delete head branches Loading` にチェックを入れた（マージされた PR のブランチをリモート上で自動削除するため）

#### Access
##### Collaborators and teams
###### Manage access

以下の表のとおり、各チームにこのリポジトリへのアクセス権限を設定した。

| Teams | Role |
| :--- | :---: |
| [admin-front](https://github.com/orgs/trustbank-inc/teams/admin-front) | admin |
| [admin-server](https://github.com/orgs/trustbank-inc/teams/admin-server) | admin |
| [admin-sre](https://github.com/orgs/trustbank-inc/teams/admin-sre) | admin |
| [bot](https://github.com/orgs/trustbank-inc/teams/bot) | read |
| [co-front](https://github.com/orgs/trustbank-inc/teams/co-front) | write |
| [co-server](https://github.com/orgs/trustbank-inc/teams/co-server) | admin |

#### Code and automation
##### Branches
- [ ] 設定した項目、なし
    - `Classic branch protections` は設定しない
    - `Rulesets` でブランチの保護ルール諸々を設定する

##### Tags
- [ ] 設定した項目、なし

##### Rules > Rulesets
- [ ] 4つの branch ルールセットを作成した（詳細は以下のスプシに記載）
    - [GitHubのブランチのRulesetsについて｜ふるさとチョイス（寄付フォーム） - Google スプレッドシート](https://docs.google.com/spreadsheets/d/1kdIaGNLOtQR3j8IV4zR3Zy-l8gYLiEgR-RttjF1U9dQ/edit?usp=sharing)

##### Rules > Insights
- [ ] 設定した項目、なし

##### Rules > Bypass Requests
- [ ] 設定した項目、なし

##### Actions > General
- [ ] Actions permissions
    - [ ] ラジオボタン `Allow enterprise, and select non-enterprise, actions and reusable workflows` を選択した（使用を許可するアクションを制限する設定）
    - [ ] テキストエリア `Allow or block specified actions and reusable workflows` に使用を許可するアクションのリストを設定した
    - [ ] `Require actions to be pinned to a full-length commit SHA` にチェックを入れた（サプライチェーン攻撃への対策。サードパーティアクションのバージョン指定は「コミットハッシュ」で書くことを必須とする。これにより依存しているサードパーティアクション側に悪意のあるコード変更が加わったとしても、そのサードパーティアクションの利用側は影響や被害を受けないようになる）
- [ ] `Workflow permissions`
    - [ ] `Read repository contents and packages permissions` を選択した（`GITHUB_TOKEN` に付与されるデフォルト権限の設定。セキュリティ面を考慮し、デフォルトでは最小権限の `Read` 権限のみとする。 `Write` 権限をデフォルトにしない。 `Read` より上の権限が必要な場合は、その GitHub Actions ワークフローの `yml` ファイルに直接定義する）
    - [ ] `Allow GitHub Actions to create and approve pull requests` にチェックを入れた（ `GITHUB_TOKEN` に付与されるデフォルト権限の設定。GitHub Actions による PR の作成を許可するかどうか。Dependabot が自動生成した依存関係バージョンアップPRを、 GitHub Actions を介して自動マージするため、チェックを入れて許可する）

##### Actions > Runners
- [ ] 設定した項目、なし

##### Webhooks
- [ ] 設定した項目、なし

##### Copilot (Content exclusion)
- [ ] ※ GitHub Copilot にアクセスさせないパスやファイルを指定することができる

##### Environments
- [ ] ※ GitHub Enterprise プランでのみ利用できる機能
- [ ] ※ 環境ごとに環境変数を設定したりできる
- [ ] ※ 必要に応じて Environment secrets （秘匿情報）や Environment variables （環境変数）を設定する

##### Pages (GitHub Pages)
- [ ] 設定した項目、なし

##### Custom properties
- [ ] 設定した項目、なし

#### Security
##### Advanced Security
- [ ] `Dependency graph` の `Enable` ボタンを押す（`Dependency graph` の有効化）
- [ ] `Dependabot`
    - [ ] `Dependabot alerts` の `Enable` ボタンを押す（`Dependabot alerts` の通知機能の有効化）
    - [ ] `Dependabot alerts` の `Dependabot rules` の設定
    - [ ] `Dependabot security updates` の `Enable` ボタンを押す（`Dependabot security updates` の通知機能の有効化）

##### Code security
- [ ] 設定した項目、なし

##### Deploy keys
- [ ] 設定した項目、なし

##### Secrets and variables > Actions
- [ ] ※ 必要に応じて Environment secrets （秘匿情報）や Environment variables （環境変数）を設定する

##### Secrets and variables > Codespaces
- [ ] 設定した項目、なし

##### Secrets and variables > Dependabot
- [ ] `secrets`
    - [ ] `Repository secrets`
        - [ ] 以下のシークレット情報を登録する
            - [ ] 1つ目
                - Name: `ACTIONS_STEP_DEBUG`
                - Secret: `true`
                - 用途: GitHub Actions 実行時、「詳細なログ」の出力機能を有効化するため
            - [ ] 2つ目
                - Name: `ACTIONS_RUNNER_DEBUG`
                - Secret: `true`
                - 用途: GitHub Actions 実行時、「詳細なログ」の出力機能を有効化するため
