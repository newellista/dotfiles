---
name: start-issue
description: >-
  Gate for starting implementation work. Determines whether the repo is a
  LiveViewTech work project or a personal project. Work projects require an
  open Jira ticket; personal projects require an open GitHub issue. Derives
  the branch name, then creates a git worktree. Replaces
  superpowers:using-git-worktrees as the implementation entry point — use this
  skill whenever the user starts implementing a task.
---

# Start Issue Implementation

## Purpose

Enforces a 1:1 PR/tracking-item rule at the start of every implementation.
Work-project branches must correspond to exactly one open Jira ticket.
Personal-project branches must correspond to exactly one open GitHub issue.
This skill replaces `superpowers:using-git-worktrees` as the entry point for
any implementation task.

## Step 1 — Determine project type

A **personal project** is a repo that does not exist in the `LiveViewTech`
GitHub org. Everything else is a **work project**.

```bash
gh repo view --json owner --jq .owner.login
```

- If the login matches `liveviewtech` (case-insensitive): **work project** — go to Step 2.
- If the login is anything else: **personal project** — skip Step 2, go to Step 3.
- If this repo has no GitHub remote at all, or the command errors because the
  repo isn't pushed yet: don't guess. Ask the user — "This repo isn't on
  GitHub yet, so I can't tell if it's a LiveViewTech project. Is this work or
  personal?"

## Step 2 — Work project: identify and validate the Jira ticket

If the user has not named a Jira ticket in their message, ask:

> Which Jira ticket are we implementing? (e.g. `JET-12345`)

Do not proceed until you have a ticket key. Echo it back, then validate:

```
mcp__atlassian__getJiraIssue  (site: https://liveviewtech.atlassian.net)
```

- If the ticket does not exist or the lookup fails: stop and tell the user.
- If the ticket's status is a terminal/closed state (e.g. Done, Closed): stop
  and tell the user — "JET-NNNNN is already {status}. Reopen it or pick a
  different ticket before implementing."
- Otherwise proceed, with the ticket key and summary captured. A GitHub issue
  is not required for work projects. Go to Step 4.

## Step 3 — Personal project: identify and validate the GitHub issue

If the user has not named an issue number in their message, ask:

> Which GitHub issue are we implementing? (e.g. `42`)

Do not proceed until you have an issue number.

```bash
gh issue view NNN --json number,title,state
```

- If the issue does not exist or `gh` returns an error: stop and tell the user.
- If `state` is not `"OPEN"`: stop and tell the user — "Issue #NNN is not open. Reopen it or pick a different issue before implementing."
- If `state` is `"OPEN"`: proceed with the issue title captured. Go to Step 4.

## Step 4 — Derive the branch name

**Work project** (from the Jira ticket): `TICKETKEY-short-description`

- `TICKETKEY` = the Jira key as returned (e.g. `JET-75131`), preserve its case
- `short-description` = ticket summary lowercased, spaces and special characters replaced with hyphens, truncated to ~40 characters, no trailing hyphens
- Example: `JET-75131` "Update default sound levels" → `JET-75131-update-default-sound-levels`

**Personal project** (from the GitHub issue): `NNN-short-description`

- `NNN` = issue number (no leading zeros)
- `short-description` = issue title lowercased, spaces and special characters replaced with hyphens, truncated to ~40 characters, no trailing hyphens
- Example: issue #42 "Add seasonal offset preview to schedule detail page" → `42-add-seasonal-offset-preview`

Do not ask the user to confirm the branch name unless truncation produces something ambiguous.

## Step 5 — Create the worktree

Follow the `superpowers:using-git-worktrees` skill from this point, using the derived branch name. Specifically:

1. Check for `.worktrees/` or `worktrees/` directory (prefer `.worktrees/`)
2. Verify the directory is git-ignored: `git check-ignore -q .worktrees`
3. If not ignored: add it to `.gitignore` and commit before continuing
4. Create the worktree: `git worktree add .worktrees/BRANCH-NAME -b BRANCH-NAME`
5. Run project-appropriate setup (detect from `mix.exs`, `package.json`, `Cargo.toml`, `go.mod`, `requirements.txt`)
6. Run the test suite to verify a clean baseline; if tests fail, report and ask before continuing
7. Report: "Worktree ready at `.worktrees/BRANCH-NAME` — implementing [JET-NNNNN | issue #NNN]: [title]"

## Red flags

**Never:**
- Create a worktree or branch for a work project without a validated,
  non-closed Jira ticket
- Create a worktree or branch for a personal project without a validated
  open GitHub issue
- Require a GitHub issue for a work project, or a Jira ticket for a personal
  project — the two gates are mutually exclusive, chosen by project type
- Guess whether a repo is personal or work-project — check the GitHub org,
  and ask if it can't be determined
- Use a branch name that does not start with the ticket key or issue number
- Proceed if the issue or Jira ticket is closed or does not exist
- Skip the baseline test verification
