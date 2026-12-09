---
name: pr-history
description: After opening a PR in any machina-sports repo, make sure the description links the ClickUp card and write the `history` (what changed, where, how, why, verification, rollback) and attach it to the card.
user_invocable: true
---

# PR history

Run right after opening a pull request (or before, with the PR body drafted). Team agreement of 2026-12-09 (#development): every PR links its ClickUp card, and the card gets a `history` file.

## Steps

1. **Card.** The PR description must contain `task: https://app.clickup.com/t/<id>` (the same line the org PR template asks for). If it is missing, ask the user for the card URL. Never invent one. Add the line with `gh pr edit`.
2. **Facts (read-only).** `gh pr view --json number,title,url,baseRefName,headRefName,author,createdAt`; `git log <base>..HEAD --oneline`; `git diff <base>...HEAD --stat`; read the diff itself.
3. **Write `history.md`** with these sections, first line `repo#number` + PR URL:
   - **What changed**: one sentence per change, at the behavior level.
   - **Where**: repository, branch, real paths from the diff, affected environment (staging, production, both, none yet).
   - **How**: the approach and the reasons for non-obvious decisions; what was discarded and why.
   - **Why**: the problem behind the change, with a link to the card, incident or conversation.
   - **Verification**: what was actually run and the result (command, version, URL). Say plainly what was NOT run (for example, not run against a cluster).
   - **Rollback**: the exact way back (image tag to redeploy, revert, flag to flip).
   - **Impact and follow-ups**: what changes for users, merge order and dependencies on other PRs, what was left out.
4. **No secrets.** Never write credential values, tokens or keys. Name the secret, never its value. For a security item, write what the diff already shows and leave the rest to the lead.
5. **Attach to the card** as `history.md`. If the card already has a history file (another PR of the same card), name this one `history-<repo>-<number>.md`. If the available tools cannot attach files, save the file and tell the user to upload it by hand.
6. **Report** the card URL and the attached file name. Do not merge, push or deploy.

## Waiving

A PR that truly needs no history carries `history: n/a — <reason, 20+ characters>` in its description instead. The card link is never waived.

## How it is checked

The routine `pr-history-audit` reads the PRs of the period from GitHub and the attachments of each card, and publishes the result in the weekly's doc. A card attachment whose name starts with `history` counts.
