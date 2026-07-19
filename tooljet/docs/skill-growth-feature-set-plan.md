# Skill Growth Feature Set Plan

This proposal adds a large learning-oriented feature set to the ToolJet codebase: a guided Skill Studio that turns real product code into practice missions, checkpoints, reviews, and progress tracking. The goal is to improve engineering skill by making the software teach tracing, implementation, debugging, testing, and architectural judgment inside the same flows used to build apps.

## Product Goal

Build a Skill Studio area where a learner can pick a codebase mission, follow a guided trace through real files, complete small implementation tickets, run verification, and save a learning journal. The feature should make the user better at reading ToolJet, changing ToolJet, and explaining ToolJet.

The feature is intentionally broad because it exercises many parts of the program: dashboard UI, backend APIs, persistence, permissions, editor-style state, background evaluation, documentation links, and test reporting.

## Primary Users

- New contributor: wants a safe path from "I can run the repo" to "I can ship a small PR."
- Junior engineer: wants syntax help, file maps, and concrete missions tied to real code.
- Mid-level engineer: wants feature tickets with acceptance criteria, test expectations, and review prompts.
- Senior reviewer: wants reusable checklists that reveal permission, tenant, transaction, and regression risk.

## Major Capabilities

1. Mission Catalog

   Add a catalog of guided missions grouped by tier: syntax, frontend, services, backend, database, full-stack, and review. Each mission stores goal, estimated time, source file anchors, prerequisites, acceptance criteria, and self-grading prompts.

2. Guided Code Trace

   Provide a step-by-step trace view for a feature such as folder creation. A learner moves through frontend component, service call, controller, DTO, service, entity, and UI refresh. Each step asks one or two questions before revealing the explanation.

3. Practice Ticket Mode

   Convert user stories into runnable tickets with scope notes, files likely touched, acceptance criteria, stretch goals, and verification steps. The ticket should support "plan first" and "implementation notes" fields before coding begins.

4. Skill Journal

   Let the learner save short entries after a mission: what they traced, what they changed, what broke, what they learned, and what they would test next. Entries should be searchable by topic, file path, and skill.

5. Checkpoint Quiz Engine

   Add lightweight quizzes for syntax and architecture. Questions can be multiple choice, free response, or file-trace prompts. The engine should support immediate self-grade guidance instead of only right/wrong scoring.

6. Review Simulator

   Present a fake or real diff and ask the learner to review it. The simulator should nudge for bug risk, missing tests, permission gaps, tenant boundaries, migrations, loading states, and rollback behavior.

7. Verification Runner

   Add a panel where a learner records manual verification steps and optionally attaches command output from tests, lint, or type checks. The first version can store plain text results; later versions can integrate with actual local command execution.

8. Resource Companion

   Attach external learning resources to each mission. For example, frontend missions link to React docs, async service missions link to MDN promises, backend missions link to NestJS docs, and schema missions link to TypeORM and PostgreSQL docs.

9. Progress Dashboard

   Show progress by skill, not just by completed mission. Example skill tracks: React rendering, async service calls, Nest routes, DTO validation, TypeORM transactions, migrations, testing, debugging, and code review.

10. Personalized Next Mission

   Recommend the next mission from recent misses. If the learner struggles with optional chaining and promise flow, suggest syntax reps before a full-stack story. If they pass syntax but miss permission checks, suggest review simulator tasks.

## Suggested Data Model

Start with a small relational model:

- `skill_modules`: high-level group such as Syntax, Frontend, Backend, Database, Review.
- `skill_missions`: individual mission metadata, source anchors, tier, estimated time, and prerequisites.
- `skill_checkpoints`: questions, expected answer notes, and self-grade rubric.
- `skill_attempts`: user, mission, status, started time, completed time, confidence score.
- `skill_journal_entries`: user notes, linked mission, linked file paths, tags.
- `skill_review_scenarios`: diff summary, changed files, hidden risk notes, expected findings.

Keep the first version workspace-scoped and user-owned. Do not expose another learner's journal unless explicit sharing is added later.

## Backend Requirements

- Add guarded routes for listing missions, starting attempts, saving checkpoint answers, completing missions, and creating journal entries.
- Validate all write payloads with DTOs.
- Scope attempts and journals to the authenticated user and organization.
- Keep mission seed content separate from user progress data.
- Add service tests for user scoping, mission completion, journal creation, and forbidden cross-user access.
- Add migration files for all new tables.

## Frontend Requirements

- Add a Skill Studio entry point from the dashboard or learning area.
- Build a mission catalog with filters by tier, skill, estimated time, and status.
- Build a mission detail view with source anchors, prompts, checkpoint answers, journal entry form, and completion action.
- Build a progress dashboard with skill track completion and recent activity.
- Build a review simulator view for diff-reading practice.
- Keep the UI quiet and practical: dense lists, clear status, direct actions, and minimal decoration.

## First Milestone

Ship a vertical slice with three missions:

1. Syntax mission: optional chaining, nullish fallback, object spread, and async service call.
2. Feature trace mission: folder creation from UI to database and back to dashboard refresh.
3. Review mission: folder-app permission boundary review using the existing TODO risk.

The first milestone is complete when a user can start a mission, answer checkpoints, save a journal entry, mark completion, and see progress update on the dashboard.

## Later Milestones

- Add story-ticket mode from the existing user story build path.
- Add import/export for mission packs so docs can seed more practice sets.
- Add command-result capture for test and lint evidence.
- Add spaced repetition for missed syntax and architecture concepts.
- Add reviewer mode where a mentor can leave comments on a learner's plan or journal entry.
- Add AI-assisted hints that ask guiding questions before revealing direct answers.

## Learning Outcomes

This feature set should help the learner:

- Trace a user action across React, service helpers, Nest routes, DTOs, TypeORM services, entities, and UI refresh.
- Predict likely bugs before running code.
- Explain changes with file and function references.
- Practice test selection based on risk.
- Build confidence moving from reading to shipping.

## Open Questions

- Should Skill Studio live inside the product UI or remain a contributor-only developer mode?
- Should mission content be stored in the database, seeded from Markdown, or both?
- Should source anchors use static file paths, GitHub links, or generated references from the current checkout?
- How much command execution should the app own versus simply recording user-provided verification notes?
- Should mentor review be collaborative in real time, comment-based, or exported as a shareable report?
