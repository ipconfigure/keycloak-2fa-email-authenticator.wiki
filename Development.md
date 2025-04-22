# Branching Strategy

## `main`
- Mirrors the upstream repository.
- Do **not** commit directly to this branch.
- Only updated via sync with upstream.

## `development`
- The main working branch for ongoing feature development and updates.
- Tracks upstream changes via the `main` branch.
- All feature branches must be based on this branch.

## Feature branches
- Short-lived branches for individual features or fixes.
- Always branch off `development`.
- Merge back into `development` via pull request.

## Summary

| Branch Type       | Base Branch | Purpose                                                                 | Naming Convention                 |
|-------------------|-------------|-------------------------------------------------------------------------|-----------------------------------|
| `main`            | upstream    | Mirror of the upstream repo; used only for syncing                      | `main`                            |
| feature         | development | Branches for adding features or fixes                       | `{dev_name}-{jira_number}-*`      |
| `{kc_version}-ipc`| development | Snapshot of the repo when building an official JAR for our Keycloak use | `25.0.0-ipc`, `24.0.0-ipc`, etc.  |

