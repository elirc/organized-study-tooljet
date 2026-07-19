# Mission Journal

## Mission Design Rationale

The missions are ordered from heartbeat to ownership. First you learn how the app boots and routes (`frontend/src/index.jsx:15-65`, `server/src/main.ts:37-143`). Then you learn a small user-facing component and route (`frontend/src/HomePage/Folders.jsx:78-107`, `server/src/modules/folders/controller.ts:18-23`). Then you trace a full feature and review risks (`server/src/modules/folder-apps/service.ts:32-50`, `server/src/modules/apps/util.service.ts:55-199`).

## Why These Code Paths

Folder creation is intentionally small but complete: UI validation, POST helper, auth header, guard, DTO, transaction, entity, refetch (`frontend/src/HomePage/Folders.jsx:78-107`, `frontend/src/_services/folder.service.js:18-30`, `frontend/src/_helpers/auth-header.js:5-38`, `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/dto/index.ts:30-43`, `server/src/modules/folders/service.ts:13-35`, `server/src/entities/folder.entity.ts:17-63`). App creation is intentionally larger: it creates app, version, page, and default settings (`frontend/src/HomePage/HomePage.jsx:325-350`, `server/src/modules/apps/util.service.ts:55-199`).

## Skills By Tier

Junior missions develop orientation: boot, folders, React props/state, routes, DTOs, and fetch helpers. Mid-level missions develop flow tracing, state ownership, API contracts, middleware/guards, diff reading, and composition. Senior missions develop critique, bug prediction, testing, performance, security, and architectural storytelling.

## What A Senior Does Differently

A senior asks “what could go wrong?” earlier. They notice `FolderAppsService.create` has permission TODOs (`server/src/modules/folder-apps/service.ts:32-50`), `Folders` uses index keys (`frontend/src/HomePage/Folders.jsx:338-350`), `HomePage` concentrates many responsibilities (`frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/HomePage/HomePage.jsx:1770-1835`), and backend validation depends on the global pipe (`server/src/main.ts:167-172`).

