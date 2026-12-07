# Single report template - `W/career-summary.md`

This is the **only final handoff file**. Make it a detailed evidence-based record first and a concise career summary second. Put the highlights/CV summary in the final section; nothing follows it. Keep script output and source-level details in `W/raw/` as working material, not as additional deliverables.

## Writing rules

- Write all report prose in English, including detailed task descriptions and the final CV highlights. Translate or paraphrase non-English source material; keep public technology names unchanged.
- Summarize the work at a professional task/outcome level: explain the problem, the user's contribution, scale, outcomes, and supporting evidence. Keep meaningful tasks and deliverables distinct without turning the report into a code walkthrough.
- Include implementation mechanics only when they explain a meaningful design choice, scale constraint, or verified result. Omit low-level details such as variable names, line-by-line logic, and routine implementation steps.
- Group related tasks into meaningful work areas/projects, but keep separate deliverables and contributions visible inside each group.
- Generalize employer, client, repository, ticket and page names. Keep public technology names. Never include URLs, hostnames, tokens or secrets.
- Every number must be traceable to a measurement or user confirmation. Mark estimates, design targets, examples and test-only figures clearly. Keep personal contribution, team output and current system/project size separate.
- Include evidence/source basis beside metrics and important claims. Do not copy raw commit subjects, issue titles or document titles; paraphrase them.
- Use all relevant evidence from the raw source files; `digest.md` may truncate tables and rankings.
- If a dimension has no evidence, omit it or state that it was not collected. Put questions only the user can answer in Open questions.

## Report structure

```markdown
# Career retrospective - <role/domain> (<period>)

## 1. Snapshot
- **Role / scope:** ...
- **Domain and systems:** ...
- **Period:** ...
- **Ownership:** ...
- **Team context:** ...

## 2. Project and work-area inventory

### 2.1 <Generic project or work-area name>
- **Context / problem:** What system or need existed, and why this work mattered.
- **Objective:** Intended capability or change; distinguish stated goals from achieved outcomes.
- **My role and ownership:** Specific responsibilities, ownership boundary and contribution share when measurable.
- **Work performed:** Summarize the distinct tasks and deliverables, the user's contribution, and their purpose or result. Mention relevant methods/technologies where they help explain the work; avoid code-level mechanics unless they clarify a significant decision or outcome.
- **Deliverables:** Tools, services, migrations, pipelines, tests, runbooks, designs, operational procedures, or other concrete artifacts.
- **Distinctive work / decisions:** Notable technical choices, constraints, trade-offs, edge cases, and what made the work non-trivial.
- **Scale card:** Include every applicable dimension from `scale-dimensions.md`; distinguish personal contribution, work-area footprint, and whole-system size. Each row has a value and provenance.

  | Dimension | Value | Scope / basis |
  |---|---|---|
  | Code and files | ... | measured; user's contribution |
  | Project/system size | ... | measured / design / run-log; whole system |
  | Data and workload | ... | unit, time window, dataset/run context |
  | Infrastructure and delivery | ... | measured / config |
  | Quality and reliability | ... | tests, checks, safeguards, run results |
  | Integration and security | ... | systems, APIs, versions, controls |
  | Process and documentation | ... | tickets, reviews, docs, runbooks |

- **Quality, reliability and safety:** Tests, validation, rollback, idempotency, recovery, monitoring or operational safeguards actually implemented.
- **Collaboration:** Teams/stakeholders, reviews, mentoring, coordination or on-call work when evidenced.
- **Outcomes:** Verified technical or business result. If business impact is not available, say so and add a specific Open question.
- **Evidence notes:** Source categories and any scope/attribution caveats, without internal identifiers.

Repeat for every meaningful area. Add task-level detail even when several tasks roll up to one CV highlight.

## 3. Cross-project metrics
| Metric | Value | Scope / basis |
|---|---|---|
| Code/test/config/docs lines added | ... | personal contribution; bulk/generated exclusions |
| Current codebase/project size | ... | current snapshot; not personal contribution |
| Commits, active months, repositories | ... | identity and time window |
| Projects, services, versions, environments | ... | define what was counted |
| Tickets, story points, PRs/reviews | ... | source and attribution |
| Tests, checks, coverage, operational metrics | ... | source and run context |
| Documentation and knowledge sharing | ... | pages/files/words, if collected |

## 4. Technology and demonstrated skills
Group by language, platform/infrastructure, data/search, delivery, quality/operations, security and collaboration. Tie each skill to the work area and concrete use; do not assign proficiency levels without evidence.

## 5. Ownership and collaboration
Summarize independently evidenced ownership, review, mentoring, cross-team work, planning, support and operational responsibility. Distinguish individual work from team delivery.

## 6. Timeline
By month or quarter: focus, tasks/deliveries, transitions and milestones. Use the granularity supported by source dates.

## 7. Open questions
For each item, state the missing metric/fact, where the user can find it, and which outcome or highlight it could strengthen.

## 8. Data notes and limitations
- Sources inspected and time window
- Sources not available or not collected
- Bulk imports/generated/vendor content excluded from metrics
- Identity/attribution and partial-history caveats
- Conflicting numbers and how they were handled

## 9. Highlights summary
Place this last. Give a concise overall positioning statement, 2 headline lines, 5-8 strongest CV bullets in English, and a technology line. Add a paste-ready Work Experience entry only if useful. Every highlight must be supported in the detailed sections above; no new facts or numbers here.
```

The project/work area section is the core of the report. Retain evidence-backed detail about the work, scale, and outcomes, while keeping the account at a useful career-summary level. Do not add low-level implementation detail solely because it is available in source files.
