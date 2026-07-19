# Architectural Cartographer

This suite is a top-down onboarding map for ToolJet as cloned in this repository. It starts at the boot files, then drills into routing, dashboard folders, app creation, API guards, DTO validation, TypeORM persistence, state, testing, and ownership. The repo identifies itself as an open-source low-code internal-tool framework in `package.json:1-4`.

Recommended order:

1. Read `00-reading-map.md` to get the system shape.
2. Read `01-junior-engineer.md` with the code open beside you.
3. Read `02-mid-level-engineer.md` when you can already explain the dashboard and folder flow.
4. Read `03-senior-engineer.md` when you want critique, risk, and ownership judgment.
5. Keep `04-reference-suite.md` nearby while reviewing diffs or planning features.

For checkpoints, answer out loud first, then self-grade immediately. Do not treat missed answers as failure; treat them as a map of what to reread. Every claim below points at repo file ranges so you can verify it instead of trusting the prose.

## Extra Cartography Drills

Use these quick drills when a map feels too abstract:

1. Pick one route and name the wrapper, screen, service call, backend controller, backend service, and entity it reaches.
2. Pick one DTO and explain what bad input it blocks, what bad input it does not block, and where the next defensive check lives.
3. Pick one state update and answer who owns the state, who can request a refresh, and what user-visible bug would appear if that refresh was skipped.

Example: folder creation starts in `Folders.saveFolder`, passes through `folderService.create`, enters `FoldersController.create`, delegates to `FoldersService.createFolder`, writes the `Folder` entity, and returns a decamelized response. A strong architecture note names each owner and then asks what happens if the folder name already exists inside the same organization.

## Reinforcement Links

- React rule on components and hooks being pure: https://react.dev/reference/rules/components-and-hooks-must-be-pure
- NestJS documentation index for backend ownership concepts: https://docs.nestjs.com/v10
- PostgreSQL `CREATE TABLE` reference for primary key and unique constraint behavior: https://www.postgresql.org/docs/current/static/sql-createtable.html
- TypeScript narrowing handbook section for reading branch-heavy code: https://www.typescriptlang.org/docs/handbook/2/narrowing.html
