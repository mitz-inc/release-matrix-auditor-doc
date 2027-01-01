---
title: Release Matrix Auditor
description: Check a Jira fix version against GitHub pull requests and branches before you release.
---
# Find missing changes before you release

Release Matrix Auditor is a Jira Cloud app that compares the work items in a fix version with pull requests and branches on GitHub. One table shows how far each change has been promoted, in every repository it touches.

It points out two problems:

- **No pull request**: a work item names a repository, but that repository has no pull request for it.
- **Partial release**: a work item has reached production in one repository but not in another.

You can also see pull requests that are still open or were merged into an unexpected branch, and download the result as CSV.

## What you need

- Jira Cloud
- A GitHub account on GitHub.com that owns the repositories, and the Release Matrix Auditor GitHub App installed on it
- Pull request titles that include the work item key, such as `PRO-123 Add login`

The app only reads from GitHub. It never changes your repositories or pull requests.

[Read the installation and user guide]({{ '/guide/' | relative_url }})
