# GitHub Info

## Mona's editorial angle

Mona's website focuses on practical GitHub guidance backed by official references from:

- docs.github.com
- github.blog
- github.blog/changelog

## Current homepage themes

- GitHub collaboration basics: repositories, branches, pull requests, and merges.
- GitHub Copilot as an AI coding assistant across the IDE, CLI, and GitHub.
- GitHub Actions as the automation layer behind repository workflows.
- Recent GitHub Blog and Changelog stories worth watching.

## Latest GitHub Updates

### GitHub Apps can now trust Actions workflows as credentials

Workflows can authenticate as a GitHub App with their OpenID Connect (OIDC) token instead of a stored private key. This workload federation support for Actions is in public preview and covers private apps used only within their owning organization.

- Ask an organization owner or app manager to create a workload federation policy on the app. Each policy trusts one workflow file, in one repository, on one branch.
- Use `actions/create-github-app-token` v3.5.0 or later, pass the app's `client-id`, omit `private-key`, and grant `id-token: write`.
- After migrating every workflow, remove the static private key from Actions secrets.

Source: [GitHub Changelog, December 18, 2026](https://github.blog/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/)

### Rerun failed checks and dismiss reviews from the pull request Overview

The new pull request Overview page lets you act on a pull request without opening each details page. It is in public preview on GitHub Free, Team, and Enterprise. Select the Try the Overview page button in the header to join.

- Expand Checks, open the menu next to a failed check, and select Re-run job. This requires write access.
- Dismiss a review from its card in Comments: open the More actions menu, select Dismiss review, and enter a reason.

Source: [GitHub Changelog, December 17, 2026](https://github.blog/changelog/2026-12-17-pull-request-overview-page-improvements-public-preview/)

### Customize GitHub Copilot in the cloud with dotfiles

Push your personal Copilot skills, custom agents, and custom instructions to a `.copilot` directory in your dotfiles repository. They then apply to cloud sessions started from any client, including github.com and GitHub Mobile. This is available now on github.com and GitHub Enterprise Cloud.

- In Copilot in the cloud settings, select your dotfiles repository and enable Sync your customizations to the cloud.
- Your synced skills and agents appear on the Customize page.

Source: [GitHub Changelog, December 17, 2026](https://github.blog/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/)

### GitHub CLI uses expiring sign-in tokens by default

Starting with GitHub CLI 2.108, `gh auth login` requests short-lived OAuth tokens by default for new browser sign-ins. The CLI refreshes them automatically, so a leaked token is useful for a shorter time.

- Existing credentials don't change. To switch, run `gh auth logout`, then `gh auth login`.
- If you use Git over HTTPS, run `gh auth setup-git` so the CLI can refresh tokens for Git.
- Scripts should call `gh auth token` when they need a token instead of caching it, because the CLI can't update a saved copy.
- To keep a non-expiring token, use `gh auth login --no-expiring`.

Source: [GitHub Changelog, December 16, 2026](https://github.blog/changelog/2026-12-16-github-cli-expiring-tokens-by-default-for-new-logins-ga/)
