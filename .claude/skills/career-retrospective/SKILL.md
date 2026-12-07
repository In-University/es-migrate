---
name: career-retrospective
description: Use when the user is leaving a job or updating their CV and wants a detailed inventory of their work across git repos, Jira, Confluence and project folders, delivered as one detailed Markdown report ending with concise CV highlights. Triggers - "nghỉ việc", "viết CV", "tổng hợp những gì đã làm", "scan git/Jira/Confluence", quitting, resignation, performance review evidence, brag document, project scale for resume.
---

# Career Retrospective

## Overview

Reconstruct what **one person** did, the detailed work they performed, and its scale from git history, project folders, Jira and Confluence, then deliver **one detailed Markdown file** ending with a concise highlights summary.

**You are the investigator.** Pick the route that fits what you find (`references/playbook.md`); the scripts in `scripts/` are optional accelerators (`references/tools.md`). Every fact can be obtained with plain `git`, `grep`, `jq`, `gh`, `curl` and by reading files; when a script fails or does not fit, do it by hand and continue. Loop back to any step when new evidence changes the picture.

**Two tiers of data:**

| Tier | Where | Content | Audience |
|---|---|---|---|
| **Raw** | `W/raw/` | commit subjects, repo/ticket/page names, URLs, script output | you, to *understand* the work |
| **Final handoff** | `W/career-summary.md` | detailed project/work inventory, tasks, scale metrics, distinctive work, evidence limits, and highlights at the end | the user |

Raw is working material, not a second deliverable. The final Markdown should retain detailed, evidence-backed descriptions of the user's work while generalizing internal names and leaving out ticket keys, URLs and hostnames.

`W` = output folder: `<repo>/career-output/` in a project install, else `~/career-retrospective/<YYYY-MM-DD>/`. Raw holds internal details, so when `W` is inside a git repo add it to `.git/info/exclude` (local, touches no tracked file).

## The investigation loop

Each step has a goal, routes in the playbook (section numbers), and an exit check. Do them in order the first time; revisit freely.

### 1. Frame

**Goal:** know what exists and what the user wants. Ask once (AskUserQuestion, at most 2 questions): which folders hold work code (several allowed), and which sources are reachable (Jira/Confluence tokens, git host for PRs). The time window is the **last 15 months** (this user's tenure) unless they say otherwise. Write the complete Markdown report in English, including the final CV highlights. Create `W/raw` for working evidence.
**Routes:** playbook 1 (what can I reach?), 3 (window and terrain).
**Exit:** you know which repos/folders/sources you will use and which are unreachable.

### 2. Establish identity

**Goal:** the set of git identities that are the user. Never guess; show candidates and let the user choose; bots are not the user.
**Routes:** playbook 2. Accelerator: `scan_git.py discover` + `identity`.
**Exit:** the user confirmed the identities; third-party clones with other people's commits are recognised.

### 3. Map the terrain

**Goal:** a first picture: repos, size, activity by month, directories, what is imported or generated (it distorts every number), what the user's commits are about.
**Routes:** playbook 3, 4, 6 (pitfalls). Accelerators: `scan_git.py scan`, `scan_folder.py`, `scan_atlassian.py`, `digest.py`.
**Exit:** you can describe each repo in two sentences; bulk/imported islands are listed and shown to the user; failed or missing sources are noted.

### 4. Form work areas

**Goal:** identify all meaningful work areas and projects, then group them into 3-9 report sections where useful. Keep a detailed list of distinct tasks and deliverables inside each area; do not collapse separate work just to fit a CV bullet. Write areas as path globs (plus Jira epics / doc spaces if available).
**Routes:** playbook 5. Accelerator: `area_scale.py` (needs the globs in `raw/areas.json`).
**Exit:** little or no meaningful work left unassigned.

### 5. Measure each area (Scale card)

**Goal:** per area, every scale dimension you can evidence, each with a provenance tag. Walk the catalog in `references/scale-dimensions.md` (code, data volume and shape, workload, infrastructure, delivery, quality, integration, docs, security, process, reliability). Do not stop at lines of code and record counts.
**Routes:** playbook 6 (contribution), 7 (hunt for numbers; open the context of each and tag `measured | run-log | design | example | config | ask`), 8 (work that leaves little trace in git). Accelerators: `area_scale.py`, `scale_hunt.py`.
**Exit:** every area has a card; no `design`/`example` number is passed off as production; impact items are `ask`.

### 6. Verify and close gaps

**Goal:** make the numbers trustworthy and list what only the user knows.
**Routes:** playbook 9 (plausibility checks), 10 (when to ask). Recompute any suspicious number by a second route.
**Exit:** every number in your notes passes a check or is flagged; Open questions are specific (metric, where to find it, which bullet it upgrades).

### 7. Write the single final report: `W/career-summary.md`

**Goal:** create one readable, evidence-backed Markdown report using `references/summary-template.md` and `references/cv-highlights.md`. Lead with context, then summarize each project/work area through its problem, the user's contribution, scale, outcomes, and evidence. Include useful dimensions such as code/LOC, project and data scale, delivery, reliability, security, collaboration, and documentation where they strengthen the work summary. Describe work at a professional task/outcome level. Include implementation mechanics only when they explain a meaningful design choice, scale constraint, or verified result; omit low-level details such as variable names, code-line walkthroughs, and routine implementation steps. Put concise highlights/CV summary in the final section. Do not create a second final report or a separate JSON deliverable.

Read underlying raw JSON and source evidence when writing the report. `digest.md` is a convenience view and may truncate rankings or lists; do not omit records just because they are beyond a digest display limit. Every factual claim and metric must be supported, with provenance visible in the text or scale tables. Preserve units, time windows, denominator/population, and whether each figure is personal contribution, team output, current project size, or a design/test example. Keep internal names and URLs in `raw/`; use generic labels in the final report unless the user asks otherwise.

**Exit:** exactly one final handoff file exists at `W/career-summary.md`; it contains the detailed work inventory and metrics before the final highlights section; every number traces to evidence or the user; no useful evidence-backed work is lost due to digest truncation.

### 8. Hand off

Tell the user: where the single Markdown report is; what was excluded (bulk imports, unreachable sources); the Open questions only they can answer; and that `raw/` contains local working evidence they can keep or delete. Everything stays local: no Artifact, no upload.

## Accelerators (optional)

`scripts/` has helpers for identity discovery, git scanning with bulk-commit detection, folder scale, per-area scale, number hunting and Jira/Confluence pulls. Read `references/tools.md` for what each saves you, when to skip it and how to read its output critically. Prefer a one-line manual probe over a script when you need only one number.

## Hard rules

1. Every number in the report traces to a measurement or to something the user said. Nothing invented; an estimate carries an explicit "(estimate)".
2. Describe work by its nature ("internal data-migration platform"), not by repo, client, ticket or page names; no URLs or hostnames. Preserve useful technical detail and round numbers where appropriate (`~20k`, `300+`).
3. Read-only on company systems. No write calls; after a 401/403 do not try other credentials; tokens never go on a command line, into chat or into output.
4. The user confirms identity (step 2) and sees the bulk/imported list (step 3) before anything is written.
5. `design` and `example` figures are never presented as production results.
6. The report summarizes concrete tasks and deliverables through their purpose, contribution, scale, outcomes, and evidence. Keep meaningful work areas distinct, but avoid implementation-level detail unless it explains a significant decision or result. Keep unknowns, conflicts, estimates, and user-confirmation needs explicit.
7. The final section of the report is the highlights summary; do not put data notes or other sections after it.

## Common mistakes

| Mistake | Fix |
|---|---|
| Treating a tool's output as truth | check it against a second route (playbook 9) |
| Stopping when a script fails | take the manual route from the playbook |
| Treating every commit in a folder as the user's | confirm identities; third-party clones exist |
| Headline "wrote 500k lines" | LOC beside a capability; split by category; exclude imports |
| Quoting "codebase of N lines" without checking who wrote it | size today includes imports and teammates; compare with lines the user added |
| Copying a repo or epic name "because it sounds good" | describe what it is |
| Estimating impact ("reduced cost 30%") | Open question for the user, with the exact metric to look up |
| Scanning a shallow or single-branch clone | playbook 1: unshallow / fetch, or report partial history |
| Mixing earlier employers or hobby repos | the 15-month window; ask which roots belong to this job |
