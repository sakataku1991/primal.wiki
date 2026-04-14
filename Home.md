## この `frontend-playground` リポジトリで設定したことのメモ

### ブランチ
- [ ] とりあえずブランチ戦略「[Gitflow ワークフロー](https://www.atlassian.com/ja/git/tutorials/comparing-workflows/gitflow-workflow)」に則り、以下2つのブランチを作成した

1. `main` ブランチ（デフォルトの `master` ブランチを `main` ブランチに改名した）
2. `develop` ブランチ（`main` ブランチから作成した）

### Settings
#### General
- Default branch
    - [ ] デフォルトブランチを `develop` に変更した
- Pull Requests
    - [ ] `Always suggest updating pull request branches` にチェックを入れた（PRのブランチの最新化を常に促す。`Update branch` ボタンを使えるようにする。）
    - [ ] `Allow auto-merge` にチェックを入れた（Dependabotが自動生成した依存関係バージョンアップPRを、GitHub Actionsを介して自動マージするため）
    - [ ] `Automatically delete head branches Loading` にチェックを入れた（PRがマージされたら、そのPRのヘッドブランチを自動的に削除する）

#### Code and automation
##### Branches
- [ ] 設定することなし！
    - `Classic branch protections` は設定しない！
    - `Rulesets` でブランチの保護ルール諸々を設定する！』

##### Tags
- [ ] 設定することなし！
    - ※本来、リリースされているアプリなどではここで Release タグの設定をしたりする！

##### Rules > Rulesets
- [ ] 設定内容の詳細はこちら↓
    - [GitHubのブランチのRulesetsについて - Google スプレッドシート](https://docs.google.com/spreadsheets/d/18kb63AZt6BSi_wg1Ag5luPvemvhILDEfYN2MhMn5ReY/edit?usp=sharing)
    - 参考記事: [うん。これで事故るならしょうがない。GitHub ルールセットでGitの操作ミスと無縁になる - Zenn](https://zenn.dev/kuritify/articles/github-rulesets)

##### Rules > Insights
- [ ] 設定することなし！

##### Rules > Bypass Requests
- [ ] 設定することなし！

##### Actions > General
- [ ] Actions permissions
    - [ ] `Workflow permissions`
        - [ ] `Read repository contents and packages permissions` を選択した（`GITHUB_TOKEN` に付与されるデフォルト権限の設定。デフォルトでは `Read` 権限のみとする。`Write` 権限は付与しない）
        - [ ] `Allow GitHub Actions to create and approve pull requests` にチェックを入れた（`GITHUB_TOKEN` に付与されるデフォルト権限の設定。GitHub Actions による PR の作成を許可するかどうか。Dependabotが自動生成した依存関係バージョンアップPRを、GitHub Actionsを介して自動マージするため、チェックを入れて許可する）

##### Actions > Runners
- [ ] 設定することなし！

##### Webhooks
- [ ] 設定することなし！

##### Copilot (Content exclusion)
- [ ] ※ GitHub Copilot にアクセスさせないパスやファイルを指定することができる

##### Environments
- [ ] ※ GitHub Enterprise プランでのみ利用できる機能
- [ ] ※環境ごとに環境変数を設定したりできる

##### Pages (GitHub Pages)
- [ ] 設定することなし！

##### Custom properties
- [ ] ※ GitHub Enterprise プランでのみ利用できる機能
- [ ] 謎機能

#### Security
##### Code security
- [ ] `Dependency graph` の `Enable` ボタンを押す（`Dependency graph` の有効化）
- [ ] `Dependabot`
    - [ ] `Dependabot alerts` の `Enable` ボタンを押す（`Dependabot alerts` の通知機能の有効化）
    - [ ] `Dependabot alerts` の `Dependabot rules` の設定
    - [ ] `Dependabot security updates` の `Enable` ボタンを押す（`Dependabot security updates` の通知機能の有効化）

##### Deploy keys
- [ ] 設定することなし！

##### Secrets and variables > Actions
- [ ] 設定することなし！

##### Secrets and variables > Codespaces
- [ ] 設定することなし！

##### Secrets and variables > Dependabot
- [ ] `secrets`
    - [ ] `Repository secrets`
        - [ ] 以下のシークレット情報を登録する
            - [ ] 1つ目
                - Name: `ACTIONS_STEP_DEBUG`
                - Secret: `true`
                - 用途: GitHub Actions 実行時、「詳細なログ」の出力機能の有効化
            - [ ] 2つ目
                - Name: `ACTIONS_RUNNER_DEBUG`
                - Secret: `true`
                - 用途: GitHub Actions 実行時、「詳細なログ」の出力機能の有効化
