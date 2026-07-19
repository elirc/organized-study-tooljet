# Code Syntax Learning Suite

This folder teaches the syntax you need to read this ToolJet codebase as a junior engineer. It is different from `docs2/`: `docs2/` maps architecture and learning paths, while this suite slows down on the actual code grammar: imports, JSX, props, hooks, class components, promises, decorators, DTOs, TypeORM entities, transactions, and Zustand state.

Use this order:

1. `00-syntax-map.md`: what syntax families appear in this repo.
2. `01-frontend-react-jsx.md`: JSX, props, hooks, class components, routes.
3. `02-services-promises-http.md`: fetch helpers, promises, request bodies, response handling.
4. `03-backend-typescript-nest.md`: TypeScript, Nest decorators, guards, DTO decorators.
5. `04-database-typeorm-state.md`: TypeORM entities, transactions, Zustand stores.
6. `05-line-by-line-workbook.md`: practice traces with questions and self-grading.
7. `06-technology-best-practices.md`: technologies used in the codebase and examples of strong implementation patterns.

Every explanation is anchored to real code lines in this repository. Keep the source file open beside the doc; the goal is to train your eye to recognize syntax patterns when you meet them again.

## Extra Syntax Reps

When a syntax form feels unfamiliar, practice it in three passes:

1. Name the symbol: for example, `?.`, `??`, `{...props}`, `@Post()`, or `manager?: EntityManager`.
2. Say what value shape goes in and what value shape comes out.
3. Find a second use of the same syntax with `rg` and explain how the meaning stays the same even though the feature context changes.

Example: `data?.folders?.find(...)` protects a read while data is still loading; `config?.SUB_PATH` protects a runtime config read during app boot. The syntax is the same, but the first case protects API response shape and the second protects environment configuration.

## Reinforcement Links

- MDN optional chaining reference: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining
- MDN `await` reference: https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators/await
- TypeScript generics handbook section: https://www.typescriptlang.org/docs/handbook/2/generics.html
- React common component props reference: https://react.dev/reference/react-dom/components/common
