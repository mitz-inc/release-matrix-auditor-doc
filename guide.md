---
title: Installation and user guide
description: Connect GitHub, follow repositories, and audit a fix version.
---
# Installation and user guide

Setup is done once by three roles. One person can hold more than one of them.

| Step | Who |
| --- | --- |
| 1. Connect GitHub | Jira admin, with a GitHub organization owner |
| 2. Add the Repositories field | Jira admin |
| 3. Follow repositories and set stages | Space admin |
| 4. Fill in work items and run audits | Anyone who can browse the space |

## Installation

### 1. Connect GitHub

1. Install Release Matrix Auditor on your Jira site.
2. In Jira's admin settings, open **Apps** and select **Release Matrix Auditor**.
3. Jira asks you to allow access to your GitHub account. Allow it, and authorize the app on GitHub. This is used to confirm which GitHub accounts you can connect.
4. If your GitHub account isn't listed, select **Install the GitHub App**, choose the account and the repositories the app can read, then return to Jira and select **Reload**.
5. Choose the account and select **Connect**.

To change which repositories the app can read later, select **Change repository access** next to the account.

### 2. Add the Repositories field

The app adds a field named **Repositories** to Jira. People use it to say which repositories a work item changes.

In a **company-managed space**, the field stays hidden until a Jira admin adds it to a screen:

1. Select the gear icon, then **Work items**.
2. Select **Screens** in the sidebar.
3. Find the screen your space uses, and select **More actions**, then **Configure**.
4. Choose **Repositories** in **Select field** at the bottom of the list.

If your site has **Field schemes** in the same sidebar, also check that the scheme your space uses includes the field.

In a **team-managed space**, add the field to each work type in the space settings.

### 3. Follow repositories and set stages

1. Open the space settings, and select **Release Matrix Auditor** under **Apps**.
2. Select **Follow** for each repository you want to audit.
3. Select **Edit stages**, and list your branches in the order changes are promoted. The last stage is production. The default is `main`, `stage`, `release`.

Each repository can have different stages.

## Using the app

### Prepare work items and pull requests

- Set the work item's **Fix version**.
- Choose the repositories it changes in **Repositories**. Only repositories followed in the space are listed.
- Include the work item key in the pull request title, in capital letters. `PRO-123 Add login`, `[PRO-123] Add login` and `feat(PRO-123): add login` all work.

### Run an audit

1. Open the space, and select **Release Matrix Auditor**.
2. Select a fix version, and then **Run audit**.

Your result is kept until you close the browser tab, and only you can see it. To keep it longer, download it as CSV. Run the audit again to get the current state.

### Read the table

Each row is a work item. Columns are the followed repositories, divided into stages. A bar shows how far a pull request has been promoted, with its number at the end.

| What you see | Meaning |
| --- | --- |
| Purple | Merged. The bar ends at the last stage that contains the change |
| Green | Open |
| Red | Closed without merging. It doesn't count as a pull request for the work item |
| **No pull request** | The repository is set on the work item, but it has no open or merged pull request |
| **Partial release (not in production)** | The change is in production in another repository, but not in this one |
| **Unexpected branch** | Merged into a branch that isn't one of the stages |
| **Not in the Repositories field** column | Pull requests in followed repositories that aren't set on the work item |
| Warning icon next to a stage | The stage couldn't be compared. Point to the icon to see why |

Point to a pull request number for details. Select a work item to open it. Select **Download CSV** to save the result.

## Limits

- One audit covers up to 1,000 work items, and must finish within 25 seconds. Split very large fix versions.
- The app checks up to 1,000 recently updated pull requests in each repository.
- Two stages that differ by more than 1,000 commits can't be compared.
- Promote changes between stages with a merge commit or a fast-forward. If you squash or rebase them, the app can't tell that the change reached the next stage.
- GitHub Enterprise Server isn't supported.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The GitHub account isn't listed | Install the GitHub App on that account, then select **Reload**. Your GitHub user needs access to the account |
| A repository isn't listed | Ask an owner of the GitHub organization to allow it in the GitHub App's settings |
| The Repositories field doesn't appear on work items | Add it to the screen (see step 2) |
| A repository you just followed isn't in the Repositories field | Wait a moment, then reload the page |
| A pull request is missing from the table | Check that its title includes the key in capital letters, and that the space follows its repository |
| The audit fails for one repository | The app may have lost access. Restore access on GitHub, or unfollow it in the space settings |

If this doesn't help, see [Support]({{ '/support/' | relative_url }}).

## Uninstalling

1. Uninstall Release Matrix Auditor from your Jira site.
2. On GitHub, uninstall the GitHub App from your account. Uninstalling the Jira app doesn't remove it.

See the [privacy policy]({{ '/privacy/' | relative_url }}) for what happens to stored data.
