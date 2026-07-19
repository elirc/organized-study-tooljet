# Reference Artifacts

### Mission 25: Write the Docs That Don't Exist
**Tier:** Senior
**Time Estimate:** 90 minutes
**Goal:** Produce workflow references from real code traces.
**The Concept:** Good docs are executable memory: they tell the next engineer where to look and what to verify.
**Design Intent Before You Read the Code:** Use actual files, line ranges, and workflows, not abstract architecture prose.
**Find It In The Code:** Use `frontend/src/HomePage/Folders.jsx:78-107`, `server/src/modules/folders/service.ts:13-35`, `frontend/src/HomePage/HomePage.jsx:325-350`, `server/src/modules/apps/util.service.ts:55-199`.
```md
When changing folders, inspect UI -> service -> DTO -> controller -> service -> entity -> refresh.
```
**The Aha Moment:** Documentation should shorten the next trace.
**Socratic Checkpoint:** What feature should the next doc trace? What line ranges prove it? What failure mode matters? What test should be added? What ownership question remains?
How to self-grade: strong docs include exact file ranges and one review checklist.
**Connects To:** All ownership work.

## Doc 1: Junior Onboarding Checklist

Day 1: verify Node/npm (`package.json:5-8`), install packages, create `.env` from `.env.example:1-38`, run DB setup scripts (`package.json:47-56`), start backend/frontend (`server/package.json:13-15`, `frontend/package.json:267-269`). First PR checklist: trace UI, service, controller, service, entity, and tests for one small feature.

## Doc 2: Architecture Guide for New Engineers

Navigate from boot to feature: `frontend/src/index.jsx:15-65`, `frontend/src/App/App.jsx:258-518`, `server/src/main.ts:37-143`, `server/src/modules/app/module.ts:92-141`. For a concrete path, use folder creation (`frontend/src/HomePage/Folders.jsx:78-107`, `server/src/modules/folders/service.ts:13-35`).

## Doc 3: Code Review Checklist

Check guards, DTO, transaction, tenant scope, response shape, frontend payload, error handling, UI refresh, and tests. Use `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/dto/index.ts:30-43`, `server/src/modules/folders/service.ts:13-35`, `frontend/src/_helpers/handle-response.js:17-117`, `frontend/src/HomePage/HomePage.jsx:313-315`.

## Doc 4: Debugging Playbook

For failed folder create: inspect network request (`frontend/src/_services/folder.service.js:18-30`), auth/workspace header (`frontend/src/_helpers/auth-header.js:16-38`), rejected response (`frontend/src/_helpers/handle-response.js:97-117`), controller guards (`server/src/modules/folders/controller.ts:18-23`), DTO (`server/src/modules/folders/dto/index.ts:30-43`), transaction (`server/src/modules/folders/service.ts:13-35`).

## Doc 5: Change Playbook

Branch, change UI, change service, change DTO/controller/service/entity, add migration if schema changes, add/adjust tests, run focused tests, review. Folder fields touch `frontend/src/HomePage/Folders.jsx:228-380`, `frontend/src/_services/folder.service.js:18-30`, `server/src/modules/folders/dto/index.ts:30-52`, `server/src/entities/folder.entity.ts:17-63`.

## Doc 6: Senior Ownership Notes

Monitor permission gaps (`server/src/modules/folder-apps/service.ts:32-50`), large frontend components (`frontend/src/HomePage/HomePage.jsx:61-80`), framework drift (`frontend/src/index.jsx:65-66`, `frontend/src/App/App.jsx:509-517`), and response shape drift (`server/src/modules/folders/service.ts:34-35`).

## Doc 7: Interview Walkthrough

Practice answer: “I worked in a React/Nest/TypeORM low-code builder. The frontend loads runtime config, then routes dashboard/editor/viewer screens. The backend loads a modular Nest app with TypeORM connections. A feature like folder creation flows through React state, fetch service, auth header, Nest guards, DTO validation, TypeORM transaction, and UI refetch.” Cite `frontend/src/index.jsx:15-65`, `frontend/src/App/App.jsx:258-518`, `server/src/main.ts:37-143`, `frontend/src/HomePage/Folders.jsx:78-107`, `server/src/modules/folders/service.ts:13-35`.

