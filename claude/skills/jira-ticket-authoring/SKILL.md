---
name: jira-ticket-authoring
description: Author a Jira ticket, grounded in the current codebase and scoped to a minimal, independently testable and deployable unit of work. Use when the user asks to write, draft, raise or create a ticket/story/task/bug in Jira, or to break down a feature, finding or idea into tickets.
---

# Jira Ticket Authoring

Write Jira tickets (site `nandosuk.atlassian.net`) in the author's established house style. Every ticket must be grounded in the real codebase and be the smallest piece of work that can be tested and deployed on its own.

## Process

1. **Understand the ask.** Restate the goal in one sentence. Ask one focused question only if the outcome is genuinely ambiguous.
2. **Ground it in the codebase.** Search the repo before writing (Grep/Glob/Read, or an Explore agent for broad sweeps) to find the files, modules, routes, schemas, pipelines or configs involved, the current behaviour, and existing patterns and tests. Put real identifiers in the ticket: routes (`PUT /forms/:id/:submissionId`), paths (`packages/db`), commands (`db:migrate`), env/branch names (`main`, `prod`). Never name something you haven't verified exists; if it's missing, say so.
3. **Check Jira.** Search the target project (`project = <KEY> AND text ~ "<keywords>"`) for duplicates and related work, and find the right parent epic. Link tickets by key (`[<KEY>-123](https://nandosuk.atlassian.net/browse/<KEY>-123)`) rather than restating them.
4. **Slice it.** Apply the sizing rules below. If it's too big, write the first slice and list the others as follow-ups; don't create them unless asked.
5. **Draft in chat and wait for approval.**
6. **Create only after approval** with the Atlassian MCP tools (`getJiraProjectIssueTypesMetadata` for the project, then `createJiraIssue` with the `needs-refinement` label and the product label). Return the key and URL. Never create or edit a ticket without a go-ahead.

## Sizing: minimal, testable, independently deployable

- **One outcome**: a single observable behaviour change.
- **Testable alone**: every AC can be verified without other unmerged work.
- **Deployable alone**: merging leaves the system working. Use a flag, additive migration or backwards-compatible change if the full feature isn't ready.
- **No hidden ordering**: dependencies are merged or stated.
- **Small**: a few days at most. If it needs "and also", split it.
- Prefer vertical slices over layers, unless a layer ships safely by itself.
- Note where one slice deliberately leaves something non-functional (e.g. "these links won't work until the form pages are updated").

## Issue types

- **Story**: user-visible or system behaviour change (the default, including infra and security fixes).
- **Bug**: something broken; describe the problem to be fixed (what is wrong, and what should happen instead) in the opening paragraph. No Acceptance Criteria section.
- **Task**: discovery ticket, analysis or chores with no code change.
- **Epic**: a theme only. Background, a high-level AC, and ordered child tasks with their dependencies.

Always add the `needs-refinement` label to every ticket (a team process requirement), including when editing an existing ticket that lacks it.

Also label every ticket with the product or repo it relates to, so work can be filtered by product. Use exactly these labels (lower case, hyphenated):

| Label | Product or repo |
| --- | --- |
| `forms` | The Forms repo |
| `safety-platform` | The Safety Platform repo (Safety UI, Safety API, Checklist API and `packages/*`) |
| `notifications-service` | The Notifications service |

Pick the label from the code the ticket changes, which step 2 already identifies. A ticket that genuinely spans two products gets both labels. If none fits, or you can't tell, leave the product label off and say so in the draft rather than guessing. Don't invent new product labels without asking. When editing an existing ticket, add the label alongside the labels already there and never replace them. Add the product label to epics too, where a single product owns the epic.

Set a **parent epic** where one fits. Leave priority at the project default. Don't set estimates, sprints or assignees unless asked.

## Format

Title: imperative, plain, specific, describing the outcome ("Stop restaurant managers from changing a submission's restaurant", "Run database migrations in the safety-api Cloud Build pipeline"). Use Title Case only for page/feature names ("Checklists Landing Page"). No severity prefixes unless the ticket is a security finding.

Body, in this order, in markdown (Bugs are just the opening paragraph, with no Acceptance Criteria):

1. **Opening paragraph (no heading)**: what happens today and why it's a problem, citing the code (routes, paths, commands) in 2-4 sentences. For UI work, say what to build and where it lives.
2. **`## Acceptance Criteria`**: numbered list. Each item is one observable, verifiable outcome, naming routes/paths/status codes/branches exactly (404 vs 403 vs 409, `/n123/checklists`). Include the key edge case ("still works as before when X is absent"). Don't write ACs about writing or passing tests (unit, e2e or otherwise): engineers include testing as a matter of course, so it's implicit. Put the behaviour worth testing, such as an edge case or failure path, in the AC that describes it. Nest sub-points for caveats or links to design docs, ADRs, Confluence and attached designs ("treat the design as a wireframe for now", "ignore the History CTA for now").
3. **`## Decisions`** (only when a choice was made that a reader might question): numbered, with the rule and the reason.

Do not add an `## Out of scope` section to any ticket. Keep scope minimal through the AC and sizing instead.

Larger specs (new services, tables, endpoints) use sub-headings under AC (Initialise the Service, Initialise the DB Tables, Create the Endpoints, Endpoint Behaviour) with markdown tables for columns and routes.

## Style

- Plain, concrete, British English ("authorisation"). No filler, hype or restating the title.
- Describe outcomes, not implementation steps; name how to do it only where it constrains the work (existing credentials, the build's service account, conventions to follow).
- Say what must *not* change (secrets stay out of the repo, other branches untouched, existing behaviour preserved).
- Each AC stands alone and is checkable by someone who didn't write the ticket.
- Keep it short: most tickets are an intro paragraph plus 3-6 AC.
