# Reference Suite

## Doc 1: Junior Onboarding Guide

Start by reading the root package metadata (`package.json:1-8`). Then run through boot order: frontend config and render (`frontend/src/index.jsx:15-65`), router and protected routes (`frontend/src/App/App.jsx:55-76`, `frontend/src/App/App.jsx:258-518`), backend bootstrap (`server/src/main.ts:37-143`), and module loading (`server/src/modules/app/module.ts:92-141`). Your first code trace should be folder creation because it is short and complete (`frontend/src/HomePage/Folders.jsx:78-107`, `frontend/src/_services/folder.service.js:18-30`, `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/service.ts:13-35`).

## Doc 2: Mid-Level Architecture Guide

Treat the system as three layers: React screens/services, Nest controllers/services, TypeORM entities. API calls use `authHeader` to send workspace context (`frontend/src/_helpers/auth-header.js:16-38`). Nest applies global validation and response/error infrastructure (`server/src/main.ts:167-172`, `server/src/main.ts:167-170`). Persistence types live in entities (`server/src/entities/app.entity.ts:25-150`, `server/src/entities/folder.entity.ts:17-63`). Complex app creation creates an app row, version, home page, optional module component/layout, and default global settings (`server/src/modules/apps/util.service.ts:55-199`).

## Doc 3: Senior Ownership Guide

Own the permission boundaries first. Folder-app linking has explicit missing checks (`server/src/modules/folder-apps/service.ts:32-50`). Then own state and component size: `HomePage.jsx` is a broad class component and `Folders.jsx` mixes local modal state, route changes, analytics, and service calls (`frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/HomePage/Folders.jsx:78-123`). Finally, own framework drift: React 18 code still imports `render` and comments out `createRoot` (`frontend/src/index.jsx:1-2`, `frontend/src/index.jsx:65-66`).

## Doc 4: Code Review Guide

Review order:

1. Route and guard: verify controller decorators (`server/src/modules/folders/controller.ts:18-23`, `server/src/modules/apps/controller.ts:29-31`).
2. DTO shape: verify validation and sanitation (`server/src/modules/folders/dto/index.ts:30-52`, `server/src/modules/apps/dto/index.ts:11-30`).
3. Transaction and entity scope: verify organization id and unique constraints (`server/src/modules/folders/service.ts:16-35`, `server/src/entities/folder.entity.ts:17-30`).
4. Frontend request: verify `authHeader`, `credentials`, endpoint, and error handling (`frontend/src/_services/folder.service.js:18-30`, `frontend/src/_helpers/handle-response.js:17-117`).
5. UI refresh: verify state invalidation/refetch (`frontend/src/HomePage/Folders.jsx:88-101`, `frontend/src/HomePage/HomePage.jsx:313-315`).

## Doc 5: Debugging Guide

If a folder create fails, inspect browser payload first (`frontend/src/_services/folder.service.js:18-30`), then rejected shape from `handleResponse` (`frontend/src/_helpers/handle-response.js:97-117`), then guard/DTO/service path (`server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/dto/index.ts:30-43`, `server/src/modules/folders/service.ts:13-35`). If app creation fails after database writes, inspect transaction scope in `AppsService.create` and `AppsUtilService.create` (`server/src/modules/apps/service.ts:66-93`, `server/src/modules/apps/util.service.ts:55-199`). If editor saving fails, inspect `useAppDataStore.actions.updateAppVersion` (`frontend/src/_stores/appDataStore.js:52-83`).

## Doc 6: Change Playbook

To add a dashboard feature, start at UI props/state (`frontend/src/HomePage/HomePage.jsx:1797-1809`), add service calls (`frontend/src/_services/folder.service.js:13-30`), update backend DTO/controller/service (`server/src/modules/folders/dto/index.ts:30-52`, `server/src/modules/folders/controller.ts:18-37`, `server/src/modules/folders/service.ts:13-60`), add/adjust entity/migration (`server/src/entities/folder.entity.ts:17-63`), then verify UI refresh callbacks (`frontend/src/HomePage/Folders.jsx:88-101`, `frontend/src/HomePage/HomePage.jsx:313-315`).

## Doc 7: Interview Walkthrough

Say: “ToolJet is a React and NestJS low-code builder. The frontend starts by fetching runtime config, initializing i18n/Sentry, and rendering `App` (`frontend/src/index.jsx:15-65`). Routes decide between dashboard, builder, viewer, settings, and database screens (`frontend/src/App/App.jsx:258-518`). Backend boot loads a large dynamic module graph and TypeORM connections (`server/src/main.ts:37-143`, `server/src/modules/app/loader.ts:24-33`, `server/src/modules/app/module.ts:92-141`). A feature like folder creation travels from `Folders` to `folderService`, then through Nest guards, DTO validation, TypeORM transaction, and back into dashboard refetch (`frontend/src/HomePage/Folders.jsx:78-107`, `server/src/modules/folders/service.ts:13-35`).”

