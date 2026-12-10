---
name: conventional-commits
description: Write commit messages and PR titles in Conventional Commits format. Use whenever creating a git commit, amending or rewording one, or titling a pull request, in any project.
---

# Conventional Commits

Format: `<type>(<scope>): <description>`

## Rules

- **Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
- **Scope is optional.** Omit it unless it adds clear value, such as a package or module name.
- **Description:** imperative mood ("add", not "added"), lower case, no trailing full stop, ideally under 72 characters. Say what the change does, not how.
- **Body (optional):** separate with a blank line. Explain why the change is needed, not what the diff already shows.
- **Breaking changes:** add `!` after the type or scope (`feat!: drop v1 API`) and a `BREAKING CHANGE:` footer describing the migration.
- **Ticket references** belong in the branch name and PR title, not in commit messages or code comments.
- **AI-assisted commits** end with the `Co-Authored-By` trailer given in the session's attribution instructions.

## Enforcement

In the team's repos, the `Lint PR` GitHub Action (`amannn/action-semantic-pull-request`) validates the **PR title** only. It does not check individual commit messages, so follow the format yourself on every commit. Because the repos squash and merge, the PR title becomes the commit on `main`, so it must pass the check. See the `repository-setup` skill for details.

## Reference

Full specification: https://www.conventionalcommits.org/en/v1.0.0/

## Examples

- `feat(forms): add draft autosave`
- `fix: handle empty submission payload`
- `refactor(db): extract migration runner`
- `feat!: remove deprecated /v1 endpoints`
