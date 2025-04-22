# Overview

Purpose of this guide define the process of syncing this forked repository with that of the upstream project ([keycloak-2fa-email-authenticator](https://github.com/mesutpiskin/keycloak-2fa-email-authenticator))

- `main` branch is a **mirror of the upstream** and should never be directly modified.
- `development` branch is where **our changes** (customization, branding, updates) are made.
- When upstream introduces changes, we **sync `main`**, then merge those updates into `development`.

---

# One-Time Setup (if not already done)

Add the upstream remote to your local repo:

```bash
git remote add upstream https://github.com/mesutpiskin/keycloak-2fa-email-authenticator.git
git fetch upstream
```

Check that it worked:

```bash
git remote -v
```

You should see both `origin` (fork) and `upstream` (original repo).

---

# Syncing Workflow

```bash
# Fetch upstream changes
git fetch upstream

# Sync fork's main with upstream
git checkout main
git merge upstream/main
git push origin main

# Merge 'main' into 'development'
git checkout development
git merge main

# Resolve conflicts & push the updated 'development' branch
git push origin development

```
[Github Guide to Syncing a Fork](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)