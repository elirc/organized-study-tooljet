# User Story Build Path

Use these stories as real tickets. Start with Stories 1-3 to practice safe UI changes. Stories 4-5 read existing data. Stories 6-7 add a small API/state surface. Stories 8-9 are full-stack. Story 10 requires architectural judgment.

A story is done when every acceptance criterion can be verified, touched files are limited to the story's stated area, and you can explain the change using exact files and functions from this repo. Use the folder and app creation paths as your reference implementation: `frontend/src/HomePage/Folders.jsx:78-107`, `frontend/src/_services/folder.service.js:18-30`, `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/service.ts:13-35`, `frontend/src/HomePage/HomePage.jsx:325-350`, `server/src/modules/apps/util.service.ts:55-199`.

When stuck, use this prompt:

```text
I'm working on Story X. I'm stuck on Y. Here is what I've tried: Z. Don't give me the solution — ask me questions that help me figure it out.
```

## Extra Delivery Practice

Before writing code for a story, create a five-line implementation note:

1. User-visible behavior.
2. Frontend files likely touched.
3. Backend files likely touched.
4. Data shape before and after the change.
5. Test or manual verification path.

After finishing, write a two-minute demo script. Example for Story 8: "Create a folder with a valid color, reload the dashboard, verify the swatch still appears, try an invalid color, confirm the API rejects it, then confirm existing folders without colors still render normally." This keeps the work tied to behavior instead of only files changed.

## Reinforcement Links

- Testing Library query guidance for user-centered UI tests: https://testing-library.com/docs/queries/about
- Testing Library user-event introduction for realistic browser interactions: https://testing-library.com/docs/user-event/intro
- Jest matchers guide for clear assertions: https://jestjs.io/docs/using-matchers
- TypeORM migrations documentation for schema-changing stories: https://typeorm.io/docs/advanced-topics/migrations
