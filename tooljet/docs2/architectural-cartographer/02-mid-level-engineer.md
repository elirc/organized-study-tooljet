# Mid-Level Engineer Guide

## Architecture Diagram

```text
Browser
  -> frontend/src/index.jsx:15-65
  -> frontend/src/App/App.jsx:55-76,258-518
  -> dashboard/editor/viewer modules
  -> _services fetch helpers + authHeader
  -> /api/* Nest routes
  -> guards + DTO ValidationPipe
  -> controller
  -> service/util/repository
  -> TypeORM entities
  -> Postgres main DB and ToolJet DB connection
  -> decamelized JSON response
  -> handleResponse
  -> component state/Zustand/store update
```

Every arrow has a concrete example in the folder flow: `Folders.saveFolder` (`frontend/src/HomePage/Folders.jsx:78-107`), `folderService.create` (`frontend/src/_services/folder.service.js:18-30`), `FoldersController.create` (`server/src/modules/folders/controller.ts:18-23`), `FoldersService.createFolder` (`server/src/modules/folders/service.ts:13-35`), and `Folder` entity (`server/src/entities/folder.entity.ts:17-63`).

## Type System Deep Dive

Backend DTOs do runtime validation through decorators because global `ValidationPipe` is registered with whitelist and transform enabled (`server/src/main.ts:167-172`). `AppCreateDto` requires a string `name`, max length `50`, required `type`, and `APP_TYPES` enum validation (`server/src/modules/apps/dto/index.ts:11-30`). `CreateFolderDto` sanitizes `name`, rejects empty names, restricts allowed characters, and requires `type` (`server/src/modules/folders/dto/index.ts:30-43`). Entities are persistence types: `App` maps enum `type`, `slug`, `organizationId`, and relations (`server/src/entities/app.entity.ts:25-150`); `Folder` maps unique dashboard folders (`server/src/entities/folder.entity.ts:17-63`).

## State Management Deep Dive

There are two visible state styles. Dashboard state is mostly class component state in `HomePageComponent`, including `currentUser`, loading flags, and folder/app state (`frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/HomePage/HomePage.jsx:283-315`). App-builder/editor state is centralized with Zustand slices in `frontend/src/AppBuilder/_stores/store.js:35-72`. Shared app data state lives in `useAppDataStore`, including `editingVersion`, `apps`, `components`, `pages`, `layouts`, `events`, `appDefinitionDiff`, saving status, and metadata (`frontend/src/_stores/appDataStore.js:12-42`).

Important state example: saving an app version sets `isSaving`, resolves references, calls `appVersionService.autoSaveApp`, and clears saving state (`frontend/src/_stores/appDataStore.js:52-83`). A mid-level engineer should notice this store coordinates multiple other stores via `useResolveStore`, `useEditorStore`, and `useDataQueriesStore` imports (`frontend/src/_stores/appDataStore.js:1-8`).

## API Contract Map

`GET /folder-apps?searchKey=&type=` returns folders for a dashboard type (`frontend/src/_services/folder.service.js:13-15`, `server/src/modules/folder-apps/controller.ts:20-25`, `server/src/modules/folder-apps/service.ts:67-106`).
`POST /folders` accepts `{ name, type }` and returns a decamelized folder (`frontend/src/_services/folder.service.js:18-30`, `server/src/modules/folders/dto/index.ts:30-43`, `server/src/modules/folders/service.ts:13-35`).
`PUT /folders/:id` accepts `{ name }` (`frontend/src/_services/folder.service.js:33-44`, `server/src/modules/folders/controller.ts:25-30`).
`DELETE /folders/:id` deletes a folder scoped by organization (`frontend/src/_services/folder.service.js:47-53`, `server/src/modules/folders/service.ts:52-58`).
`POST /apps` accepts `AppCreateDto` and creates the app plus defaults (`frontend/src/_services/apps.service.js:69-83`, `server/src/modules/apps/dto/index.ts:11-30`, `server/src/modules/apps/util.service.ts:55-199`).

## Component Interaction Map

`AppWrapper` wraps the app in `BrowserRouter` (`frontend/src/App/App.jsx:55-76`). `AppComponent` provides `BreadCrumbContext` and renders routes (`frontend/src/App/App.jsx:258-518`). The dashboard route renders `HomePage` for `/:workspaceId` (`frontend/src/App/App.jsx:484-490`). `HomePage` renders `Folders` unless `appType === 'module'` (`frontend/src/HomePage/HomePage.jsx:1792-1810`). `Folders` calls `foldersChanged`, `folderChanged`, and `folderService` to mutate and refresh dashboard state (`frontend/src/HomePage/Folders.jsx:78-123`).

## Full-Stack Feature Trace: Create Folder

1. User clicks the plus button in `Folders`; the handler opens the form and clears `newFolderName` (`frontend/src/HomePage/Folders.jsx:256-275`).
2. User submits; `saveFolder` trims repeated whitespace and blocks empty input (`frontend/src/HomePage/Folders.jsx:78-84`).
3. Frontend sends `POST /folders` with JSON body `{ name, type }`, workspace headers, and `credentials: include` (`frontend/src/_services/folder.service.js:18-30`, `frontend/src/_helpers/auth-header.js:16-38`).
4. `handleResponse` parses JSON, rejects non-OK responses, and triggers login reload on `401` (`frontend/src/_helpers/handle-response.js:17-117`).
5. Nest controller requires `JwtAuthGuard` and `FeatureAbilityGuard`, then passes user and DTO to service (`server/src/modules/folders/controller.ts:18-23`).
6. Global `ValidationPipe` transforms and whitelists DTO fields (`server/src/main.ts:167-172`), and `CreateFolderDto` validates/sanitizes name/type (`server/src/modules/folders/dto/index.ts:30-43`).
7. Service writes a `Folder` inside `dbTransactionWrap`, catches unique constraint errors, and returns decamelized keys (`server/src/modules/folders/service.ts:13-35`).
8. Entity uniqueness enforces one folder name per organization and type (`server/src/entities/folder.entity.ts:17-18`).
9. UI shows success, clears modal state, emits analytics, calls `foldersChanged`, and parent refetches folders (`frontend/src/HomePage/Folders.jsx:88-101`, `frontend/src/HomePage/HomePage.jsx:313-315`).

## Diff Reading Exercise

Hypothetical diff: add folder color. Read in this order:

1. DTO: require `color?: string` with validation next to `CreateFolderDto` (`server/src/modules/folders/dto/index.ts:30-43`).
2. Entity: add nullable `color` column next to `name` (`server/src/entities/folder.entity.ts:23-35`) plus migration.
3. Service: persist `color` in `manager.create(Folder, ...)` (`server/src/modules/folders/service.ts:18-26`).
4. Fetch service: include `color` in body (`frontend/src/_services/folder.service.js:18-30`).
5. UI: collect/display color in `Folders` render path (`frontend/src/HomePage/Folders.jsx:228-380`).

Strong review asks: Does update support color too? Does duplicate-name constraint ignore color intentionally? Does the UI refresh path preserve color after `foldersChanged`?

## Non-Obvious Patterns

Dynamic module registration supports CE/EE/Cloud and conditional features (`server/src/modules/app/module.ts:79-141`). Response shapes often get decamelized before returning to frontend (`server/src/modules/folders/service.ts:34-35`, `server/src/modules/apps/service.ts:92-93`). Workspace scoping is carried through a custom header (`frontend/src/_helpers/auth-header.js:16-24`) and persisted as `organizationId` on entities (`server/src/entities/folder.entity.ts:29-30`, `server/src/entities/app.entity.ts:53-58`).

## Mid-Level Checkpoint

1. Why does folder creation need both frontend validation and DTO validation?
2. Which file owns API response rejection behavior?
3. Where does the dashboard state refresh after a create?
4. Why is `decamelizeKeys` important?
5. What records are created when a new app is created?
6. Where is the database connection registered?
7. What permission gap is explicitly marked in folder-apps?
8. Which state should you inspect if app-builder saving is stuck?

How to self-grade: strong answers cite `frontend/src/HomePage/Folders.jsx:78-84`, `server/src/modules/folders/dto/index.ts:30-43`, `frontend/src/_helpers/handle-response.js:17-117`, `frontend/src/HomePage/HomePage.jsx:313-315`, `server/src/modules/apps/util.service.ts:55-199`, `server/src/modules/app/loader.ts:24-33`, `server/src/modules/folder-apps/service.ts:32-50`, and `frontend/src/_stores/appDataStore.js:52-83`.

