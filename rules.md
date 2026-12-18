# Auto-Done Rules

Mark a notification as done if ANY of the following rules match.

## Draft PRs

If the notification is about a PullRequest that is currently in draft state, mark it as done — unless the reason is `mention` or `team_mention` (i.e., you were explicitly mentioned). To check draft status, fetch the PR details from `subject.url`.

## Deploy PRs

Routine automated deploy PRs — title starts with `deploy(`. Always mark as done.

## Dependency bump PRs

Automated dependency update PRs — title starts with `build(deps)` or `chore(deps)`. Always mark as done — unless the reason is `mention` or `team_mention` (i.e., explicitly asked to look).

## Merged PRs

If a PR has been merged (`merged` is true), mark the notification as done. Before marking, collect these PRs and show a summary with: repo, PR title, author, and a condensed description of what was done (extract from PR body — skip checklists, testing steps, screenshots, and boilerplate).

## PRs past review stage

If a PR has labels `testing:ready` or `integration-test:ready`, it has moved past code review. Mark the notification as done — unless the reason is `mention` (someone explicitly mentioned me). My review is already done on these; I don't care about further rebases, test results, or status changes.

## Integration batch PRs

Routine integration PRs — title starts with `Integration batch` or `Integration 20`. Always mark as done.

## Backport PRs

Backport PRs — title contains `(backport to`. Always mark as done.

## QuCloud repo notifications

Notifications from the `QualityUnit/QuCloud` repository — mark as done unless the reason is `mention` or `team_mention`.

## PostAffiliatePro repo notifications

Notifications from the `QualityUnit/PostAffiliatePro` repository — mark as done unless the reason is `mention` or `team_mention`.

## Review not requested from me directly

If the notification is about a PullRequest and I (`mbebjak`) am NOT individually listed in `requested_reviewers` (fetch the PR details from `subject.url`), mark it as done. A request to one of my teams (`requested_teams`) doesn't count. Exceptions: keep it if the reason is `mention` or `team_mention`, or if I am the PR author.

## CI activity notifications

Notifications with reason `ci_activity` (subject type `CheckSuite`, e.g. "CI workflow run failed for ... branch") — always mark as done.
