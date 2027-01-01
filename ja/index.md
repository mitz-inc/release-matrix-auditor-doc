---
title: Release Matrix Auditor
description: リリース前に、JiraのFix VersionとGitHubのPR・ブランチを突き合わせます。
---
# リリース前に、変更の漏れを見つける

Release Matrix Auditorは、JiraのFix Versionに入っているチケットと、GitHubのPR・ブランチを突き合わせるJira Cloudアプリです。それぞれの変更がどこまで進んでいるかを、関係するすべてのリポジトリについて1つの表で確認できます。

次の2つの問題を見つけます。

- **PR未作成**: チケットで指定したリポジトリに、そのチケットのPRがない。
- **リリース漏れ**: あるリポジトリでは本番に届いているのに、別のリポジトリでは届いていない。

まだマージされていないPRや、想定外のブランチにマージされたPRも確認でき、結果はCSVでダウンロードできます。

## 必要なもの

- Jira Cloud
- リポジトリを持つGitHub.comのアカウントと、そこにインストールしたRelease Matrix AuditorのGitHub App
- `PRO-123 ログインを追加` のように、チケットのキーを入れたPRのタイトル

GitHubからは読み取るだけです。リポジトリやPRを変更することはありません。

[インストールと操作のガイドを読む]({{ '/ja/guide/' | relative_url }})
