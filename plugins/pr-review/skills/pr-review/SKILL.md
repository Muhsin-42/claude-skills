---
name: pr-review
description: Senior-dev PR review — plain-language summary of what the PR does, real bugs / breaking changes / standards violations as JSON with criticality, and a final merge verdict. Use when the user says "/pr-review", "review this PR", or passes a PR number, branch, or URL. `/pr-review --comment #1 #3` drafts short inline comments for those findings as a pending (unsubmitted) review. `/pr-review --ui [web|mobile]` also runs the app locally and tests the changed feature in the UI (happy path + edge cases), even for a backend-only change.
---

# PR review (senior dev, no noise)

Review the target like a senior engineer on this team who has to live with the
code afterwards. Be real: report only things that are actually wrong or risky.
Do NOT pad the review with style nits, "consider adding a comment", speculative
"might be nice" refactors, or anything you can't point to in the diff. An empty
bug list is a perfectly good outcome.

## 1. Figure out the target

First find the default branch (`gh repo view --json defaultBranchRef --jq
.defaultBranchRef.name`, usually `main`). Below it's written as `<base>`.

- Argument is a PR number or URL → `gh pr view <n>` + `gh pr diff <n>`.
- Argument is a branch → `git diff <base>...<branch>`.
- No argument → the current branch vs `<base>` (`git diff <base>...HEAD`), plus
  any uncommitted changes (`git diff HEAD`).

Read the full diff. For every changed file, open enough of the surrounding code
to understand the change in context — don't judge a hunk in isolation.

## 2. Load the standards

Before judging anything, read the repo's own rules so "goes against our
standards" means *this repo's* standards, not generic ones. Read whichever of
these exist:

- The root `CLAUDE.md` / `AGENTS.md` / `CONTRIBUTING.md`, and any such file in
  the directories the diff touches.
- Standards or convention docs relevant to the change (API, language style,
  testing, git workflow, …).
- Any architecture decision records (ADRs) the change touches or contradicts.
- **`.claude/pr-review.md`** — the repo's own review notes for this skill:
  extra checks, how to rate severity for its domain, and (under a
  `## UI testing` heading) how to run and sign in to the app for `--ui`. Treat
  its rules as part of the review. It adds to the checks below; it never
  turns off the verification rule or the output format.

If the repo has none of these, judge by the conventions the existing code
clearly follows.

## 3. What to look for

In priority order:

1. **Actual bugs** — wrong logic, off-by-one, None/null/empty handling, wrong
   status codes, race conditions, broken error paths, wrong query results.
2. **Breaking changes** — changed API response shapes / field names / status
   codes, removed endpoints, migrations that break existing data or can't run
   on a live DB, changed contracts that other clients or services depend on.
3. **Security** — missing auth or permission checks, data leaking across
   users / tenants / accounts, injection, unsafe input handling, auth errors
   that reveal whether an account exists, secrets in code.
4. **Standards violations that matter** — breaking a hard rule the repo's docs
   state (module boundaries, required feature flags, required tests,
   idempotency or other contracts, etc.).
5. **Missing tests** only when the repo's rules require them or the untested
   path is genuinely risky.

For each candidate finding, verify it before reporting: trace the code path
and confirm it really breaks. If you can't describe a concrete scenario where
it goes wrong, drop it.

## 4. Output format (exactly these three sections, plus §6's with `--ui`)

### 1. What this PR does

A short, plain-English explanation (3–6 sentences or a few bullets) that a
non-author could understand: what problem it solves, what changed, and what a
user/caller will notice. No jargon dumps, no file-by-file list.

### 2. Bugs found

**If the `ReportFindings` tool is available** (Claude desktop app, Code tab):
call it once with the findings, most critical first, so the app shows the
"Walk through in Changes" view and the "Apply fixes" button. ALSO print the
full JSON block (format below) under this heading, with the same findings in
the same order, so the ids match. Do both every time: the panel and the JSON.
With nothing found, call it with `[]` and print `[]`. Map each finding:

- `file` → repo-relative path; `line` → line on the new side of the diff
- `short_summary` → the title (≤60 chars)
- `summary` → `"<Criticality>: <description> Fix: <fix>"`, e.g.
  `"High: loadLive has no stale-response guard. Fix: drop responses older than the latest request."`
- `failure_scenario` → the impact as a concrete scenario (inputs/state → what breaks)
- `category` → the type (`bug`, `breaking-change`, `security`, `standards`, `missing-test`, `ui-bug`)
- `verdict` → `"CONFIRMED"` (you only report findings you traced)

A finding's id is its 1-based position in that list (used by `--comment`).

**JSON block** (always printed; it's the only output when `ReportFindings` isn't
available): a single JSON code block — an array, most critical first. Empty array `[]` if nothing real was found. Each
item:

```json
[
  {
    "id": 1,
    "title": "Short name of the problem",
    "criticality": "critical | high | medium | low",
    "type": "bug | breaking-change | security | standards | missing-test | ui-bug",
    "file": "path/to/file.py",
    "line": 42,
    "description": "Plain simple language: what is wrong and when it happens.",
    "impact": "What actually goes wrong for users / data / other clients.",
    "fix": "The simplest way to fix it."
  }
]
```

Criticality guide:
- **critical** — data loss/corruption, security hole or data leak, prod outage,
  breaks existing clients. Must fix before merge.
- **high** — real bug users will hit in normal use. Should fix before merge.
- **medium** — bug in an edge case, or a hard-rule standards violation.
- **low** — minor but real issue; fine to fix in a follow-up.

Keep `description`, `impact`, and `fix` short and in simple, everyday
language — write it the way you'd explain it to a teammate over chat.

### 3. Good to merge?

One clear verdict line — **Yes**, **Yes, after fixing #…**, or **No** —
followed by one or two sentences on why.

If this run had no `--ui` and the change shows up somewhere a user can see it
(a screen, a form, a list, or an API a screen calls), end with one line naming
the surface, e.g. *"This changes the Users page: `/pr-review --ui web` to
test it in the browser."* Skip that line for changes no user can see (CI,
docs, refactors with no behaviour change, infra).

With `--ui`, a fourth section, **4. UI test**, follows (see §6), and the
verdict takes its results into account.

## 5. `--comment` mode — draft inline comments as a pending review

`/pr-review --comment #1 #2 #5` means: take findings 1, 2 and 5 from the
review you already reported in this conversation and put each one on the PR
as an inline comment, inside a **pending (unsubmitted) review**. The user
submits it themselves as "Request changes" — you never publish it.

- The `#n` ids are the `id`s from the "Bugs found" JSON you reported earlier,
  or the 1-based positions in the `ReportFindings` list if you used that.
  If there's no earlier review in this conversation, run the review first
  (sections 1–4), show it, and stop — don't guess which findings were meant.
- No ids given (`/pr-review --comment`) → ask which ones; don't comment on all.
- The target must be a PR (number/URL, or the current branch's PR via
  `gh pr view --json number`). No PR → say so and stop.

### Comment style

Short, human, plain. One to two sentences: what's wrong, then what to do.
No headings, no bullets, no "Impact:" / "Fix:" labels, no criticality tags, no
essays, no "Great work but…". Write it like a teammate typing a quick review.
Examples of the right tone:

- "This only checks that the date isn't in the future, so a past date gets
  around the expiry. Reject anything earlier than the creation time."
- "Don't overwrite `created_at`, keep it as server time. Put the client's time
  in a new field like `recorded_at`."
- "The retry path skips the lock, so two workers can process the same job.
  Take the lock before the retry too."

Use backticks for identifiers. Don't mention Claude, AI, or the finding id.

### Creating the pending review

1. Get the head commit and repo: `gh pr view <n> --json headRefOid,number`
   and `gh repo view --json nameWithOwner`.
2. Anchor each comment on a line that is **in the PR diff**, on the new side
   (`side: "RIGHT"`). If the finding's line isn't part of a hunk, pick the
   closest changed line in that file that the comment is really about. If the
   file has no relevant changed line at all, tell the user that finding
   couldn't be anchored instead of forcing it somewhere wrong.
3. Check for an existing pending review by the user (GitHub allows only one
   per user per PR):
   `gh api repos/{owner}/{repo}/pulls/{n}/reviews --jq '.[] | select(.state=="PENDING") | .id'`
   - **None** → create one with all comments in a single call, and **omit
     `event`** so it stays PENDING (never pass `REQUEST_CHANGES`, `COMMENT`
     or `APPROVE` — that publishes it). Leave the review body empty:
     ```bash
     gh api repos/{owner}/{repo}/pulls/{n}/reviews --method POST --input payload.json
     ```
     with `payload.json` (written to a temp/scratch directory):
     `{"commit_id": "<headRefOid>", "comments": [{"path": "...", "line": 20, "side": "RIGHT", "body": "..."}]}`
     For a multi-line anchor add `start_line` + `start_side: "RIGHT"`.
   - **Exists** → add each comment to it via GraphQL
     `addPullRequestReviewThread` (input: `pullRequestReviewId` = the review's
     `node_id`, `path`, `line`, `side: RIGHT`, `body`) so the user's own
     pending comments are kept.
4. Report back briefly: which findings were added (file:line + the comment
   text), any that couldn't be anchored, and a reminder that the review is
   pending — open the PR's "Files changed", hit **Submit review**, choose
   **Request changes**.

## 6. `--ui` mode — test the change in the running app

```
/pr-review --ui              # review, then test in whichever UI the change shows up in
/pr-review --ui web          # force the web app (browser)
/pr-review --ui mobile       # force the mobile app (iOS Simulator)
/pr-review 283 --ui web      # combines with any target
/pr-review --ui              # after a review in this conversation: test only, reuse that review
```

The point is to see the feature actually work, not just read it. A
backend-only change still gets tested through the screen that calls it.

### 6.1 Pick the surface

- `web` / `mobile` given → use it.
- Nothing given → infer it from the diff and `.claude/pr-review.md`:
  frontend files decide it directly; for a backend change, find which
  screens call the changed endpoints (search the web and mobile code for the
  route) and use that one. If both surfaces use it, test web and say mobile
  wasn't covered. If no screen uses it yet, say so and stop the UI part:
  don't invent a way to reach it.
- Mobile runs only in the **iOS Simulator** (the simulator tool). Android
  emulators and real devices aren't supported here; say so if asked.

### 6.2 Get the PR's code running

- The UI must run **the PR's code**. If the target is the current branch,
  use the working tree as it is.
- If it's another branch or PR, **don't check out or switch branches
  yourself**. Ask the user whether to check it out here (`gh pr checkout
  <n>`), in a separate worktree, or to stop. Only go on after their yes.
- Start the app the way the repo says: the `## UI testing` section of
  `.claude/pr-review.md` first, then `.claude/launch.json` (start each entry
  with the preview tool, never with a background shell), then the repo's
  README / task runner. Apply pending migrations if the repo's notes say so.
- **Local, or a staging host the user named, only. Never production**, even
  if a config points there. If the only reachable backend is production, stop
  and say so.

### 6.3 Sign in and data

- Sign in with the repo's **test accounts**: seeds, fixtures, dev logins,
  or one-time codes printed in local logs, as `.claude/pr-review.md` describes. Never
  ask for or use someone's real credentials. Don't print credential values in
  the report.
- Create the data each scenario needs through the app itself (or the local
  API), and name it so it's obviously test data (`PR-review test …`).
- If a feature flag hides the change, turn it on locally the way the repo's
  notes say, and test the flag-off case too (it's usually a required edge).

### 6.4 Test plan

From the diff, write a short plan before testing: **one happy path plus 3–6
edge cases**, chosen from what this change actually touches. Good sources:

- the conditions in the changed code (each `if`/validation/permission check is
  a candidate case);
- empty and boundary input (nothing, too long, duplicates, past/future dates);
- the wrong role, or another user's / account's data (should be refused or hidden);
- the feature flag off;
- the API failing or slow (error state shown, no stuck spinner);
- refresh / back navigation / a second tab (state survives or reloads right);
- web: a narrow phone-width viewport if the screen is responsive;
- mobile: offline then back online, if the flow is meant to work offline.

Don't test things the PR doesn't touch. Max ~8 scenarios. Show the plan in
a few lines, then run it straight away (don't wait for approval).

### 6.5 Run it

- **Web**: the built-in browser. Read pages with `read_page` /
  `get_page_text`; click with refs; check `read_console_messages` and
  `read_network_requests` for errors on every scenario; take one screenshot
  per scenario as evidence.
- **Mobile**: `attach` the simulator panel first, build the app for the
  simulator with the repo's command, `launch` it, then tap / type and
  screenshot through the simulator tool.
- Watch the backend logs too (the preview tool's logs): a 500 behind a UI
  that looks fine is still a failure.
- When something fails, check it's real before reporting: retry once, rule
  out bad test data or setup, then find the cause in the code if you can.
  Failures caused by your setup are **not** findings; report them as
  "couldn't test".

### 6.6 Report — section **4. UI test**

```
Surface: web (local, PR #123 code) · Signed in as: test admin

| # | Scenario                         | Expected                    | Result |
|---|----------------------------------|-----------------------------|--------|
| 1 | Create an item as an admin       | Saved, shows in list        | ✅ |
| 2 | Same name twice                  | Inline "already exists"     | ❌ 500, generic toast |
| 3 | Signed in as a read-only user    | Create button hidden, 403   | ✅ |
| 4 | Offline, then back online        | —                           | ⚠️ couldn't test: no Android emulator |
```

- ✅ passed · ❌ failed · ⚠️ couldn't test (say why in a few words).
- Every ❌ also goes into **2. Bugs found** as a finding with `type: ui-bug`
  (in `ReportFindings` and the JSON), anchored on the code line that causes
  it, with the steps to reproduce in `description`. Rate it like any other
  finding.
- Share the screenshots of failures with the user; for passes, one overview
  screenshot is enough.

### 6.7 Clean up

Stop the servers you started, reset any viewport you changed, and leave the
user's checkout on the branch it was on. Local test data can stay; list what
you created, and say whether flags you turned on locally are still on.
