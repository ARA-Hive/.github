# How we work on GitHub (ARA)

## Two places
- **ARA-Resources** (production account): live apps only (ARA-Dashboard, ARA-AI-App, ARA-Business-Development, and ARA Circle once live). The server deploys from here. No experiments.
- **ARA-Hive** (development organisation): all building and testing happens here. Everyone can start and own their own projects.

## The flow
1. **Working on an existing live app:** fork its ARA-Resources repo into ARA-Hive (one fork per app). Never work directly in ARA-Resources.
2. **Make changes on a branch** in the ARA-Hive repo, e.g. `fix/job-dates` or `feature/leaderboard`. Never commit straight to `main`.
3. **Open a pull request into `main`** of the ARA-Hive repo. Fill in the template (what, why, how tested). Ask a reviewer. Merge only after review and green checks.
4. **Release to production:** open a pull request from the ARA-Hive repo to the ARA-Resources repo's `main`. An owner reviews and merges it; the server picks it up.

**A pull request is the only way to change `main`.** It is the permanent record of who changed what, why, and who approved it.

## What gets logged (automatically)
- Every push to `main` is recorded in the repo's **"Change log (automatic)"** issue: who pushed (their signed-in GitHub account), when, which commits and files, and which pull request it came from.
- A push to `main` **without** a pull request opens a **"Direct push"** issue tagging the person, with how to do it next time. This is a reminder, not a punishment; owners will help undo mistakes.
- GitHub also keeps the commit history and pull request history of every repo, and the organisation **audit log** (who joined, who was given access, settings changes), visible to owners under ARA-Hive â†’ Settings â†’ Audit log.

## Your account
- Use your **own** GitHub account (work email). No shared logins.
- Turn on **two-factor authentication** (Settings â†’ Password and authentication). A passkey alone still leaves your password as a way in.
- Never commit passwords, API keys, `.env` files, or candidate/client personal data. Use the app's settings or the hosting platform for secrets.

## Feedback and requests
Raise them as GitHub **Issues**, starting the title with your name, e.g. `[Sahil] Job page: add salary note`.

## Repo-specific rules
A repo can add its own CONTRIBUTING.md (for example ARA-Circle, where code changes are made by Harsh and others review). The repo's own file takes priority over this one.

## Adding the push log to a repo
In the repo: Actions -> New workflow -> 'Push log' (under 'By ARA-Hive') -> Commit. Every repo that will be used for real work should have it.

