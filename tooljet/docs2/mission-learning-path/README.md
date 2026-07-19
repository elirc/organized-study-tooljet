# Mission Learning Path

This suite is active training. You do not read it passively; you perform each mission with the code open. Every mission names exact files and line ranges, gives an annotated code walk, asks Socratic questions, and immediately includes self-grading.

Pacing: do 1-2 junior missions per sitting, 1 mid-level mission per sitting, and 1 senior mission per longer study block. A mission is complete when you can explain the flow from memory and cite the file ranges without searching.

This differs from normal documentation because the goal is skill acquisition: tracing, annotating, debugging, reviewing, and explaining real code. The main teaching anchors are dashboard folders and app creation because they cross React UI, services, auth headers, Nest routes, DTOs, transactions, TypeORM entities, and UI refresh (`frontend/src/HomePage/Folders.jsx:78-107`, `server/src/modules/folders/service.ts:13-35`, `frontend/src/HomePage/HomePage.jsx:325-350`, `server/src/modules/apps/util.service.ts:55-199`).

## Extra Practice Loop

After each mission, add one sentence to `JOURNAL.md` using this shape: "Today I traced X from file A to file B; the owner of the decision is Y; the next risk I would check is Z." This turns reading into recall, and it makes weak spots visible before you move to a harder tier.

For a second pass, rerun the mission without the doc open. Open only the source files named in the mission, sketch the flow from memory, then compare your sketch to the original checkpoint. If your explanation misses a boundary such as auth, validation, transaction scope, or UI refresh, repeat that part before continuing.

## Reinforcement Links

- React's official Hooks reference: https://react.dev/reference/react/hooks
- MDN guide to JavaScript promises: https://developer.mozilla.org/docs/Web/JavaScript/Guide/Using_promises
- NestJS documentation index for controllers, providers, guards, and validation: https://docs.nestjs.com/v10
- TypeORM migrations documentation: https://typeorm.io/docs/advanced-topics/migrations
- Skill-building feature-set proposal: `../../docs/skill-growth-feature-set-plan.md`
