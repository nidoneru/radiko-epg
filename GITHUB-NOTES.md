# GitHub 公式情報メモ

時刻はすべて日本時間（UTC+9）。

### 2026-12-19 04:55 – 05:13
**Incident with GitHub services**
- 種別：障害（GitHub Status、対象：Git Operations）
- 原文抜粋: "On December 18, starting around 19:55 UTC, some users may have encountered errors when pushing commits or using Git Large File Storage (LFS). The errors followed a network infrastructure change we made to curb abusive traffic. Error rates fell as we rolled back the change, and the rollback was complete at approximately 20:13 UTC."
- 訳：コミットの push や Git LFS でエラーが発生した可能性がある。ネットワーク基盤変更のロールバックで解消し、05:13 に解決済み（発生から約18分）。影響度 none。
- 公式：https://www.githubstatus.com/incidents/clgx3d626whl

### 2026-12-19 04:13
**GitHub Apps now trust Actions workflows as credentials**
- 種別：更新（GitHub Changelog、対象：Actions）
- 原文抜粋: "GitHub Apps introduced workload federation support for GitHub Actions workflows, now in public preview. A trusted workflow can use its OpenID Connect (OIDC) token as a federated credential to authenticate as an app, reducing the need to store and rotate static GitHub credentials in Actions secrets."
- 訳：GitHub Apps が Actions ワークフロー向け workload federation に対応し、パブリックプレビューになった。信頼されたワークフローは OIDC トークンをフェデレーション資格情報としてアプリとして認証でき、静的な資格情報を Actions secrets に保存・ローテーションする必要が減る。対象は所有組織にのみインストールできるプライベートな GitHub Apps と同一組織のワークフロー。
- 公式：https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/

### 2026-12-18 00:58 – 01:06
**Incident with GitHub Services**
- 種別：障害（GitHub Status、対象：API Requests）
- 原文抜粋: "On December 17, 2026, between 15:58 and 16:06 UTC, a transient database infrastructure failure caused elevated error rates on github.com. During this time, users may have seen failed API requests, Git LFS errors, and failures on github.com."
- 訳：一時的なデータベース基盤の障害で github.com のエラー率が上昇し、API リクエストの失敗、Git LFS のエラー、github.com の障害が発生した可能性がある。01:06 に解決済み（発生から約8分）。影響度 none。
- 公式：https://www.githubstatus.com/incidents/0vblkkm11jp4

### 2026-12-17 06:05 – 06:48
**Disruption with some GitHub services due to Docker outage**
- 種別：障害（GitHub Status、対象：Actions）
- 原文抜粋: "We are investigating reports of users encountering errors doing Docker downloads using Actions Runners."
- 訳：Actions Runners を使った Docker ダウンロードでエラーが発生する報告があった。06:48 に解決済み（発生から約43分）。影響度 minor。
- 公式：https://www.githubstatus.com/incidents/d3qyz0m9fr1n

### 2026-12-11 02:16 – 02:32
**Disruption with some GitHub services**
- 種別：障害（GitHub Status、対象：Actions / Issues / Pull Requests）
- 原文抜粋: "We are investigating reports of impacted performance for some GitHub services." / "Actions is experiencing degraded performance. We are continuing to investigate."
- 訳：GitHub の一部サービスで性能への影響が報告され、調査が行われた。Pull Requests は可用性低下（後に major_outage）、Issues は可用性低下から性能低下へ、Actions は性能低下。02:32 に解決済み（発生から約16分）。
- 公式：https://www.githubstatus.com/incidents/07jlls0lbzmr

### 2026-12-11 00:47 – 00:50
**Incident with Multiple GitHub Services**
- 種別：障害（GitHub Status、対象：GitHub.com / Actions / APIs）
- 原文抜粋: "user may have experienced errors across many of our services including GitHub.com, Actions, APIs"
- 訳：00:47〜00:50 の短時間、GitHub.com・Actions・APIs を含む複数サービスでエラーが発生し得た。事後報告型のエントリで、詳細な根本原因分析は後日共有とされている。00:50 に解決済み（発生から約3分）。
- 公式：https://www.githubstatus.com/incidents/b88q5hs9vljn

### 2026-12-08 04:29 – 05:09
**Disruption with GitHub Actions**
- 種別：障害（GitHub Status、対象：Actions / Pages）
- 原文抜粋: "We are investigating reports of degraded availability for Actions"
- 訳：GitHub Actions の可用性低下と Pages の性能低下。ワークフローのキューイングや実行に失敗や遅延が出る場合があった。04:42 に対策を適用し、05:09 に解決済み（発生から約40分）。
- 公式：https://www.githubstatus.com/incidents/53t083fsgv4t

### 2026-12-04 10:00 – 11:30
**Incident with Actions**
- 種別：障害（GitHub Status、対象：Actions）
- 原文抜粋: "We are observing sporadic errors and timeouts accessing some GitHub services. We are also observing delays starting about 2% of Actions runs. We are investigating." / "This incident has been resolved. Thank you for your patience and understanding as we addressed this issue. A detailed root cause analysis will be shared as soon as it is available."
- 訳：一部の GitHub サービスへのアクセスで散発的なエラーとタイムアウトが見られ、Actions の実行の約2%で開始の遅延が見られる。11:30 に解決済み（発生から約90分）。
- 公式：https://www.githubstatus.com/incidents/v78mpshn6902

### 2026-12-03 01:26 – 05:51
**Incident with Webhooks and Actions**
- 種別：障害（GitHub Status、対象：Actions / Webhooks / Issues）
- 原文抜粋: "We are experiencing degraded performance for GitHub Actions and Notifications, and delays for webhooks, code scanning, Projects, and fine-grained personal access token creation. Some Actions workflow runs may be delayed or fail to start. We have identified a database-related cause and are working on mitigation." / "This incident has been resolved. Thank you for your patience and understanding as we addressed this issue. A detailed root cause analysis will be shared as soon as it is available."
- 訳：GitHub Actions と通知の性能が低下し、webhook・コードスキャン・Projects・きめ細かい個人アクセストークンの作成に遅延が出ている。一部の Actions ワークフロー実行が遅延したり開始できなかったりする可能性がある。障害中に処理されなかった一部のワークフロー・トリガーイベントは自動では再送されず、手動での繰り返しが必要な場合がある。05:51 に解決済み（発生から約4時間25分）。
- 公式：https://www.githubstatus.com/incidents/121bhnw0ptrb

### 2026-12-02 22:44
**pull_request_target enforcement begins December 2**
- 種別：更新（GitHub Changelog、対象：Actions）
- 原文抜粋: "Starting Wednesday, December 2, 2026, GitHub Actions will block `pull_request_target` workflows by default in affected public repositories unless an applicable GitHub Actions event policy explicitly allows them."
- 訳：2026年12月2日（水）から、GitHub Actions は対象の公開リポジトリで pull_request_target ワークフローを既定でブロックする（適用可能な GitHub Actions イベントポリシーで明示的に許可した場合を除く）。
- 公式：https://github.blog/changelog/2026-12-02-github-actions-will-block-pull-request-target-by-default-in-affected-public-repo/

### 2026-11-29 12:22 – 12:48
**Incident with Actions**
- 種別：障害（GitHub Status、対象：Actions）
- 原文抜粋: "We are investigating reports of degraded performance for Actions"
- 訳：Actions のパフォーマンス低下の報告を調査中です。ジョブの遅延や失敗が起きる可能性があります。12:48 に解決済み（発生から約26分）。
- 公式：https://www.githubstatus.com/incidents/0fj57jwq889s

### 2026-11-26 00:55 – 01:52
**Investigating degraded experiences across GitHub products**
- 種別：障害（GitHub Status、対象：Actions / Pages / API Requests）
- 原文抜粋: "We are investigating reports of degraded performance for Actions and Webhooks" / "This incident has been resolved. Thank you for your patience and understanding as we addressed this issue. A detailed root cause analysis will be shared as soon as it is available."
- 訳：Actions と Webhooks のパフォーマンス低下の報告を調査中です。データベースの高負荷による失敗増加が原因で、負荷分散の対応により回復が見られ始めています。01:52 に解決済み（発生から約57分）。
- 公式：https://www.githubstatus.com/incidents/qn8mfv6q5hlx

### 2026-11-24 00:28
**Code coverage uploads now flag invalid report formats**
- 種別：更新（GitHub Changelog、対象：Actions）
- 原文抜粋: "The GitHub Code Quality upload-code-coverage action now checks that your coverage report is in Cobertura XML format. If it isn't in a supported format, the upload step fails and the…"
- 訳：GitHub Code Quality の upload-code-coverage アクションが、カバレッジレポートが Cobertura XML 形式かどうかをチェックするようになりました。対応していない形式の場合、アップロードのステップが失敗します。
- 公式：https://github.blog/changelog/2026-11-23-code-coverage-uploads-now-flag-invalid-report-formats

### 2026-11-20 03:48
**Red Hat Enterprise Linux runner images now generally available**
- 種別：更新（GitHub Changelog、対象：Actions）
- 原文抜粋: "Red Hat Enterprise Linux (RHEL) 9 and RHEL 10 images for GitHub-hosted larger runners are now generally available."
- 訳：GitHub-hosted larger runner 向けの Red Hat Enterprise Linux (RHEL) 9 / 10 イメージが一般提供開始。2026年6月のパブリックプレビューを経て、GitHub Actions の本番ワークフローで正式に利用可能になった。
- 公式：https://github.blog/changelog/2026-11-19-red-hat-enterprise-linux-runner-images-now-generally-available

### 2026-11-16 20:59 – 2026-11-17 01:26
**Incident with Pull Requests**
- 種別：障害（GitHub Status、対象：Pull Requests / Actions）
- 原文抜粋: "We've mitigated the issue affecting pull request merges and Actions workflow start times by reducing load on affected systems. Pull Requests and Actions have recovered, and we're continuing to monitor their performance." / "This incident has been resolved."
- 訳：Pull Requests のマージのタイムアウトと Actions のワークフロー開始遅延を、対象システムの負荷軽減により緩和した。Pull Requests と Actions は回復し、性能の監視を継続中。解決済み。
- 公式：https://www.githubstatus.com/incidents/2zfqmghmg3s3

### 2026-11-13 05:59
**Actions for ARM32 Linux & Windows retirement**
- 種別：更新（GitHub Changelog、対象：Actions）
- 原文抜粋: "GitHub Actions hosted runners will be ending support for ARM32 job execution on Windows and Linux by 8th Dec 2026."
- 訳：GitHub Actions のホストランナーは、2026年12月8日までに Windows/Linux での ARM32 ジョブ実行のサポートを終了する。Node 24 が ARM32 に対応していないため。このリポジトリは x86_64 環境で動くため実害なし。
- 公式：https://github.blog/changelog/2026-11-12-actions-for-arm32-linux-windows-retirement

### 2026-11-12（pages build and deployment の注釈で表示）
**Node.js 20 の廃止に伴う強制移行**
- 種別：更新（対象：Actions / Pages）
- 原文（注釈の抜粋）: "Node.js 20 is deprecated."（actions/upload-artifact@v4 が Node.js 24 で実行される旨の警告）
- 訳：Node.js 20 は廃止予定となり、対象のアクションは Node.js 24 で強制実行される。GitHub 側の Pages 公開まわりの仕組みの話で、このリポジトリのワークフローの問題ではない。

### 2026-11-12（pages build and deployment の注釈で表示）
**ubuntu-latest の移行予告**
- 種別：更新（対象：Actions）
- 原文（注釈の抜粋）: "The ubuntu-latest label will migrate to Ubuntu 26 beginning October 19, 2026"
- 訳：ubuntu-latest ラベルは 2026 年 10 月 19 日から Ubuntu 26 へ移行する、という案内。generate.py は標準ライブラリのみで動くため、このリポジトリへの実害は小さい。

### 2026-11-12 05:48 – 06:21
**Impact across multiple GitHub products including Actions, Pages, and Copilot products.**
- 種別：障害（GitHub Status / critical、対象：Webhooks, Actions, Pages, Copilot）
- 原文抜粋: "The backlog of Actions jobs has been fully processed. We're observing full recovery across all impacted services."
- 訳：Actions、Pages、Copilot など複数製品に影響する障害。Actions ジョブの滞留が発生し、すべて処理されて復旧が確認された。
- 公式：https://www.githubstatus.com/incidents/dvy0t3mvh1lg

### 2026-11-11 01:10 – 02:55
**Incident with Git Operations and Pull Requests**
- 種別：障害（GitHub Status / critical、対象：Pull Requests, Actions）
- 原文抜粋: "We continue to investigate elevated response times for Git operations and pull requests. Actions workflows are recovering."
- 訳：Git 操作とプルリクエストの応答時間が悪化した障害。Actions のワークフローは回復に向かった。
- 公式：https://www.githubstatus.com/incidents/hnf21m9jkl3c

### 2026-11-10 03:12 – 03:59
**Incident with Actions and Checks API**
- 種別：障害（GitHub Status / critical、対象：Webhooks, Actions, Pages）
- 原文抜粋: "Pages is experiencing degraded performance. We are continuing to investigate."
- 訳：Actions と Checks API の障害。Pages も性能低下の対象になった。
- 公式：https://www.githubstatus.com/incidents/tp8cghg7tlc4

### 2026-11-09 19:00 – 20:50
**Incident with Webhooks and Actions**
- 種別：障害（GitHub Status / major、対象：Webhooks, Actions）
- 原文抜粋: "Webhooks is experiencing degraded performance. We are continuing to investigate."
- 訳：Webhooks と Actions の障害。
- 公式：https://www.githubstatus.com/incidents/xxb3l2bm76dr

### 2026-11-09 18:01
**Secret scanning detects secrets in GitHub Actions workflow logs**
- 種別：更新（GitHub Changelog、対象：Actions）
- 原文抜粋: "GitHub secret scanning now detects secrets in GitHub Actions workflow logs, in addition to issues, wikis, discussions, and pull requests."
- 訳：GitHub のシークレットスキャンが、Issues・Wiki・Discussions・プルリクエストに加えて、Actions のワークフローログ内のシークレットも検出するようになった。パブリックプレビュー。
- 公式：https://github.blog/changelog/2026-11-09-secret-scanning-detects-secrets-in-github-actions-workflow-logs/

### 2026-11-09 14:59 – 18:09
**Increased timeouts due to surge in anonymous users**
- 種別：障害（GitHub Status / minor、対象：API Requests）
- 原文抜粋: "CI jobs and release downloads may fail with a 504 Gateway Timeout status if they make anonymous calls."
- 訳：匿名ユーザーの急増でタイムアウトが増えた障害。匿名での呼び出しでは CI ジョブやリリースのダウンロードが 504 Gateway Timeout で失敗する場合があった。
- 公式：https://www.githubstatus.com/incidents/c9px7cw2ghrs

### 2026-11-08 19:36 – 21:32
**Increase in timeouts for some unauthenticated users**
- 種別：障害（GitHub Status / minor、対象：API Requests）
- 原文抜粋: "The degradation affecting API Requests has been mitigated. We are monitoring to ensure stability."
- 訳：一部の未認証ユーザーでタイムアウトが増えた障害（API Requests）。
- 公式：https://www.githubstatus.com/incidents/pyynvrm1vskw

### 2026-11-06 08:36 – 09:20
**Degraded performance for multiple GitHub services**
- 種別：障害（GitHub Status / minor、対象：Git Operations, Issues, Actions, Pages）
- 原文抜粋: "All affected services, including Git operations, Issues, Actions, and API access, have recovered and remained stable."
- 訳：複数サービスの性能低下。Actions と Pages も対象に含まれた。
- 公式：https://www.githubstatus.com/incidents/pfbmpxxfq1cy

### 2026-11-06 01:50 – 02:42
**Incident with Actions**
- 種別：障害（GitHub Status / minor、対象：Actions）
- 原文抜粋: "Some GitHub Actions workflow runs may experience delays or errors when starting. We're investigating and preparing a mitigation."
- 訳：Actions のワークフロー実行の開始に、遅延やエラーが出る場合がある障害。
- 公式：https://www.githubstatus.com/incidents/t89g2q1800fr

### 2026-11-05 02:40 – 03:16
**Incident with Actions**
- 種別：障害（GitHub Status / major、対象：Actions）
- 原文抜粋: "We have identified an issue with events that might trigger Actions. We have applied mitigations and are monitoring for recovery at this point."
- 訳：Actions を起動するイベント側に問題があった障害。
- 公式：https://www.githubstatus.com/incidents/h02n9572mx9y

### 2026-11-05 01:05 – 02:01
**Incident with Actions and Pages**
- 種別：障害（GitHub Status / major、対象：Webhooks, Actions, Pages）
- 原文抜粋: "On November 4, 2026, between 15:49 UTC and 16:48 UTC, and again between 17:20 UTC and 17:55 UTC, GitHub Actions, Pages, Webhooks, Code Scanning, and Copilot code…"（解決後のまとめ文より）
- 訳：Actions と Pages の障害。別のインシデントと合わせた総括がこちらにまとめられた。
- 公式：https://www.githubstatus.com/incidents/xr3myzj7ms51

### 2026-11-04 18:49 – 20:50
**Incident with Pull Requests, Git Operations and Issues**
- 種別：障害（GitHub Status / major、対象：Git Operations, API Requests, Issues, Pull Requests, Actions）
- 原文抜粋: "The degradation affecting Actions has been mitigated. We are monitoring to ensure stability."
- 訳：プルリクエスト、Git 操作、Issues の障害。Actions と API Requests も対象に含まれた。
- 公式：https://www.githubstatus.com/incidents/smtdswd1h2w4

### 2026-11-03 22:25 – 22:56
**Incident with API, Git, and Copilot requests**
- 種別：障害（GitHub Status / minor、対象：API Requests, Issues, Copilot）
- 原文抜粋: "API Requests is operating normally."
- 訳：API、Git、Copilot へのリクエストに関する障害。
- 公式：https://www.githubstatus.com/incidents/rxlj89wpk7px

