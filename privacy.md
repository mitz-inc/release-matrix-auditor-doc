---
title: Privacy policy
description: What data Release Matrix Auditor reads, stores and shares.
---
# Privacy policy

Effective date: {{ site.effective_date }}

This policy explains how Release Matrix Auditor for Jira Cloud and its GitHub App ("the app") handle data. The app is provided by {{ site.operator_name }} ("we").

This English version is a translation provided for reference. If it differs from the [Japanese version]({{ '/ja/privacy/' | relative_url }}), the Japanese version prevails.

## Summary

- The app runs on Atlassian Forge, and its stored data stays in Atlassian's hosted storage. We don't run our own servers.
- The only external service the app communicates with is GitHub.
- The app only reads from GitHub. It doesn't store your source code.
- We don't sell data, show ads, or use analytics in the app.

## Data the app stores

| Data | Purpose | Kept until |
| --- | --- | --- |
| GitHub connection: account name and type, installation ID, settings page URL, connection time | To access the repositories you allow | You disconnect the account |
| Followed repositories: owner, name, IDs, and branch names used as stages | To know what to audit | You unfollow the repository |
| Audit results: the Atlassian account ID of the person who ran the audit; fix version; work item keys, summaries and statuses; repository and branch names; pull request numbers, titles, states, branches, merge times and merge commit IDs | To show that person their latest result | Replaced by the next audit of the same fix version, or expires 90 days after it was saved |

Audit results are shown only to the person who ran the audit. Text written by your users, such as summaries, titles and branch names, may contain personal data.

Repositories chosen on work items are saved in Jira as field values.

## Where data is stored

The app's stored data is kept in Atlassian's storage, in the same location as your Jira data.

- If your organization has chosen a country or region for its Jira data, the app's data is stored there. If you move your Jira data, the app's data moves with it.
- If no location has been chosen, Atlassian assigns one from several countries and regions, and it may change.

Your organization's admin can see the current location and the available countries and regions in Atlassian Administration. See [Atlassian's explanation](https://support.atlassian.com/security-and-access-policies/docs/understand-data-residency/).

## Data the app reads but doesn't store

- **From Jira**: work item creation dates, fix versions, field definitions, and the user's permissions. Work items are read with the permissions of the person running the audit.
- **From GitHub**: the repositories you allow, their pull requests, and the differences between branches. GitHub's responses can include other details, such as authors, descriptions, commit messages and file changes. The app doesn't use or store them.

## GitHub authorization

When a Jira admin connects GitHub, they authorize the app with their GitHub account. Atlassian stores and manages the resulting token, together with the GitHub user ID, username and avatar URL. The app uses this authorization only to list the GitHub accounts that the admin can connect.

Audits use short-lived access tokens issued to the GitHub App. They are held in memory and aren't saved to storage.

## Data shared with others

- **Atlassian** hosts the app and its storage. See the [Atlassian privacy policy](https://www.atlassian.com/legal/privacy-policy).
- **GitHub** receives the requests needed to read your data, including installation IDs, repository names and branch names. The app doesn't send Jira work item content to GitHub. See the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

We don't share data with anyone else, unless the law requires it.

CSV files are created in your browser and saved to your device.

## Responsibility for data

We, not Atlassian, are responsible for how the app handles data. The providers of Jira and GitHub are responsible for how those services handle data.

## Logs

Atlassian's platform records technical logs, such as errors. We design the app not to write access tokens or work item content to logs.

## Deleting data

- Disconnect a GitHub account in the app's admin page, or unfollow a repository in the space settings, to delete that setting.
- Uninstall the app to remove all of its stored data. Atlassian keeps deleted data for a limited time before removing it permanently. See [Atlassian's data lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).
- Uninstall the GitHub App on GitHub to end its access to your repositories.
- Remove the GitHub authorization from the connected apps in your Atlassian account settings.

## Security

Data is sent over HTTPS. The GitHub App has read-only permissions, and its private key is kept as an encrypted Forge variable.

## Your rights

Depending on where you live, you may have the right to access, correct or delete your personal data. Contact your Jira administrator first, because your organization controls the data in its Jira site. You can also contact us.

## This website

This website is hosted on GitHub Pages. GitHub may log visitors' IP addresses for security. We don't add cookies or analytics.

## Changes

We will update this page and its effective date when this policy changes.

## Contact

{{ site.operator_name }}: [{{ site.support_email }}](mailto:{{ site.support_email }})
