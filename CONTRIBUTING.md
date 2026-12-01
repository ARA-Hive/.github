# How we work on GitHub (ARA)

## Two places
- **ARA-Resources** (production account): live apps only (ARA-Dashboard, ARA-AI-App, ARA-Business-Development, and ARA Circle once live). The server deploys from here. No experiments.
- **ARA-Hive** (development organisation): all building and testing happens here. Everyone can start and own their own projects.

## The flow
1. **Working on an existing live app:** fork its ARA-Resources repo into ARA-Hive (one fork per app). Never work directly in ARA-Resources.
2. **Make changes on a branch** in the ARA-Hive repo, e.g. `fix/job-dates` or `feature/leaderboard`. Never commit straight to `main`.
3. **Open a pull request into `main`** of the ARA-Hive repo. Fill in the template (what, why, how tested). Run the **security self-review** below and post its result on the pull request. Then Sahil (@sahilrodge8), Harsh (@akkived) or Anurag (@anuragara) may merge it, **without waiting for anyone else's approval**, once:
   - the automatic checks (CI) are green, or, in a repo that doesn't have CI yet, typecheck, lint, test and build results are pasted into the pull request;
   - the security self-review is posted, and every high and medium finding is fixed. Low findings go in a linked follow-up issue;
   - the description is accurate.

   Ask Harsh or Anurag to review first if the change touches money (rewards, payouts), personal-data exports, login and access, or deploy scripts.
4. **Release to production:** open a pull request from the ARA-Hive repo to the ARA-Resources repo's `main`. Sahil, Harsh or Anurag may review and merge it, under the same conditions as step 3. The server then picks it up.

**A pull request is the only way to change `main`.** It is the permanent record of who changed what, why, and who approved it.

## What gets logged (automatically)
- Every push to `main` is recorded in the repo's **"Change log (automatic)"** issue: who pushed (their signed-in GitHub account), when, which commits and files, and which pull request it came from.
- A push to `main` **without** a pull request opens a **"Direct push"** issue tagging the person, with how to do it next time. This is a reminder, not a punishment; owners will help undo mistakes.
- GitHub also keeps the commit history and pull request history of every repo, and the organisation **audit log** (who joined, who was given access, settings changes), visible to owners under ARA-Hive → Settings → Audit log.

## Your account
- Use your **own** GitHub account (work email). No shared logins.
- Turn on **two-factor authentication** (Settings → Password and authentication). A passkey alone still leaves your password as a way in.
- Never commit passwords, API keys, `.env` files, or candidate/client personal data. Use the app's settings or the hosting platform for secrets.

## Feedback and requests
Raise them as GitHub **Issues**, starting the title with your name, e.g. `[Sahil] Job page: add salary note`.

## Security self-review (every pull request)
Ask a reviewer that did **not** write the code to review the full change: a separate Claude subagent, a new Claude session, or a person. It ranks its findings by severity (high, medium, low) with file:line and a concrete fix. It checks:
- **Secrets:**
  - no keys, passwords, tokens, `.env` files or personal data are committed;
  - keys are stored encrypted and shown masked;
  - keys never appear in logs, errors, URLs or replies, in any form (raw, prefixed, URL-encoded).
- **Outbound requests:**
  - any web address a user or admin can set must be https and resolve to a public address;
  - the connection is pinned to the checked address (no DNS rebinding);
  - private and IPv6 addresses are handled;
  - a saved key is only ever sent to the host it was saved for.
- **Access:**
  - every new route checks the user's role on the server;
  - public routes are deliberate and protected (signed links, rate limits).
- **Input:**
  - parameterised SQL only;
  - all input is validated;
  - user data is never rendered as raw HTML.
- **Limits and cost:**
  - every outside call has a timeout and a response-size limit;
  - caps and quotas are enforced atomically (no check-then-act);
  - slow work runs in the background worker.
- **Privacy:**
  - personal data goes only where it must, and third parties that receive it are documented;
  - consent rules are respected;
  - no client names or salaries on public pages.
- **Database:**
  - migrations are numbered and additive where possible;
  - anything destructive needs a backup step and sign-off;
  - never reset a shared database.
- **Failure paths:**
  - jobs that die midway, providers that time out and double clicks must not leave stuck states or double charges.
- **Tests:**
  - new behaviour and the rules above are covered.

Never disable, skip or weaken a test or check to get a green result.

## Repo-specific rules
A repo can add its own CONTRIBUTING.md, and the repo's own file takes priority over this one. **ARA-Circle** is one: Harsh and Anurag merge there, and a merge by anyone else is flagged automatically.

## Adding the push log to a repo
In the repo: Actions -> New workflow -> 'Push log' (under 'By ARA-Hive') -> Commit. Every repo that will be used for real work should have it.

