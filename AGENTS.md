# Time to Go Android

Time to Go spans four repositories.

| Repository | Role |
| --- | --- |
| [747F00/time-to-go-android](https://github.com/747F00/time-to-go-android) | Android client |
| [747F00/time-to-go-api](https://github.com/747F00/time-to-go-api) | Backend API |
| [747F00/time-to-go-ios](https://github.com/747F00/time-to-go-ios) | iOS client |
| [747F00/time-to-go-web](https://github.com/747F00/time-to-go-web) | Web client |

Use [747F00 Project 1](https://github.com/orgs/747F00/projects/1) for shared planning. File each issue in the repository that owns the change.

## Agent skills

### Issue tracker

API, Web, iOS, and Android share GitHub Project 1 and track issues in their own repositories. Read `docs/agents/issue-tracker.md` when filing, linking, or coordinating issues across repositories.

### Branches and commits

Install the versioned hook in each clone with `git config --local core.hooksPath .githooks`.
Create the issue before branching. Use `<type>/<issue-number>/<kebab-case-title>`, for example `fix/21/handle-calculation-failure`. Use a positive issue number and a lowercase ASCII title with hyphens between words.

Use the Task subtypes from the issue tracker guide for branch prefixes and commit subjects. `feature/` is also accepted as a branch prefix for `feat`. Commit subjects follow `type(scope): subject`, with an optional scope and optional breaking-change marker (`!`) before the colon.

The hook checks destination branch names and newly introduced non-merge commit subjects. It skips direct updates to `main` and `develop`, tags, and deletions. An existing branch is checked against its remote tip. For both new and existing branches, the hook excludes commits already reachable from the named remote's local tracking refs. Fetch first to refresh those refs. The hook checks syntax locally. Link the actual issue when opening the PR.

### Triage workflow

Use the shared GitHub Project 1 Status for triage. Read `docs/agents/triage-labels.md` when filtering the queue or moving an issue.

### Domain docs

This repository uses a single domain context with a root `GLOSSARY.md` and decisions under `docs/adr/`. See `docs/agents/domain.md`.
