# Reading Map

## Mental Model

ToolJet is a low-code builder where users create apps, workflows, modules, folders, data sources, and database-backed experiences; the frontend acts like a cockpit that routes users through dashboard and builder screens, while the Nest backend is the control tower that validates permissions, transforms DTOs, writes TypeORM entities, emits audit context, and serves JSON APIs (`package.json:1-4`, `frontend/src/App/App.jsx:258-518`, `server/src/modules/app/module.ts:92-141`).

## Top 10 Files To Read In Order

1. `package.json:1-69`: read first to see Node/npm versions and root scripts. Understand that this repo delegates frontend/server work with `npm --prefix`. Explain how build and DB scripts are split.
2. `frontend/src/index.jsx:15-65`: read to see runtime config, i18n, Sentry, and final render. Explain why config must load before React mounts.
3. `frontend/src/App/App.jsx:55-76`, `frontend/src/App/App.jsx:258-518`: read for router and top-level providers. Explain how dashboard, builder, viewer, settings, DB, and auth routes are selected.
4. `frontend/src/HomePage/HomePage.jsx:283-350`, `frontend/src/HomePage/HomePage.jsx:1797-1809`: read for dashboard state and create-app/folder handoff. Explain which callbacks refresh state.
5. `frontend/src/HomePage/Folders.jsx:20-52`, `frontend/src/HomePage/Folders.jsx:78-123`, `frontend/src/HomePage/Folders.jsx:228-380`: read for a focused component. Explain local UI state, service calls, and rendering.
6. `frontend/src/_services/folder.service.js:13-30`, `frontend/src/_helpers/auth-header.js:5-38`, `frontend/src/_helpers/handle-response.js:17-117`: read for HTTP contracts. Explain headers, credentials, success, and error normalization.
7. `server/src/main.ts:37-143`, `server/src/main.ts:167-172`: read for backend boot. Explain global prefix, pipes, filters, interceptors, body parsers, and listen address.
8. `server/src/modules/app/module.ts:92-141`, `server/src/modules/app/loader.ts:24-33`, `server/src/modules/app/loader.ts:111-113`: read for module and DB wiring. Explain why modules are registered dynamically.
9. `server/src/modules/folders/controller.ts:18-37`, `server/src/modules/folders/service.ts:13-60`, `server/src/entities/folder.entity.ts:17-63`: read for a simple full-stack feature. Explain guard, DTO, transaction, entity, and unique constraint.
10. `server/src/modules/apps/controller.ts:29-55`, `server/src/modules/apps/service.ts:66-93`, `server/src/modules/apps/util.service.ts:55-199`: read for a richer full-stack creation flow. Explain app, version, page, and default settings creation.

## Three Most Important Data Flows

1. Dashboard folder creation: button opens modal and `saveFolder` validates the name (`frontend/src/HomePage/Folders.jsx:78-84`), posts to `/folders` (`frontend/src/_services/folder.service.js:18-30`), passes Nest guards (`server/src/modules/folders/controller.ts:18-23`), saves a `Folder` (`server/src/modules/folders/service.ts:13-35`), then refreshes folders (`frontend/src/HomePage/Folders.jsx:88-101`, `frontend/src/HomePage/HomePage.jsx:313-315`).
2. App creation: `HomePage.createApp` posts via `appsService.createApp` (`frontend/src/HomePage/HomePage.jsx:325-350`, `frontend/src/_services/apps.service.js:69-83`), backend route clears AI cookies and calls `AppsService.create` (`server/src/modules/apps/controller.ts:29-55`), service creates an app and updates audit context (`server/src/modules/apps/service.ts:66-93`), utility creates default version/page/settings (`server/src/modules/apps/util.service.ts:128-199`).
3. Routing/auth flow: `AppWrapper` creates `BrowserRouter` using `SUB_PATH` (`frontend/src/App/App.jsx:55-76`), routes wrap sensitive pages in `PrivateRoute`, `AppsRoute`, `AdminRoute`, or `DesktopOnlyRoute` (`frontend/src/App/App.jsx:264-490`), and API calls carry workspace headers from current session (`frontend/src/_helpers/auth-header.js:5-38`).

## Pre-Reading Checklist

1. Can I name the package manager and Node version? Root says npm `10.9.2` and Node `22.15.1` (`package.json:5-8`).
2. Can I name the frontend port? Webpack dev server uses `8082` (`frontend/package.json:267-269`).
3. Can I name the backend default port? `server/src/main.ts:133-141` uses `PORT` or `3000`.
4. Can I explain where `.env` is loaded? `server/src/modules/app/loader.ts:57-61`.
5. Can I find the React entry point? `frontend/src/index.jsx:15-65`.
6. Can I find the Nest entry point? `server/src/main.ts:37-143`.
7. Can I find routing? `frontend/src/App/App.jsx:258-518`.
8. Can I find a backend controller? `server/src/modules/folders/controller.ts:13-37`.
9. Can I find a TypeORM entity? `server/src/entities/folder.entity.ts:17-63`.
10. Can I name one state layer? Zustand appears in `frontend/src/AppBuilder/_stores/store.js:35-72`.

## Red Flags Checklist

1. Service calls that bypass `authHeader()` would miss workspace/PAT behavior (`frontend/src/_helpers/auth-header.js:16-38`).
2. Backend routes without `JwtAuthGuard` are suspicious unless intentionally public (`server/src/modules/folders/controller.ts:18-37` shows the expected pattern).
3. DTO fields without validation may let invalid payloads reach services (`server/src/modules/folders/dto/index.ts:30-43` shows the expected pattern).
4. TypeORM writes outside transactions need careful review because the codebase often uses `dbTransactionWrap` (`server/src/modules/folders/service.ts:16-35`).
5. TODOs near permissions are real risk signals (`server/src/modules/folder-apps/service.ts:32-50`). Absence of a TODO is not safety, though: `FoldersService.updateFolder` updates by `{ id }` alone (`server/src/modules/folders/service.ts:42`), while `deleteFolder` scopes by `organizationId` (line 57). Read every write's `where` clause, not just the comments.
6. Mutating arrays pulled from Zustand state can create subtle UI bugs (`frontend/src/_stores/appDataStore.js:141-150`, `frontend/src/_stores/appDataStore.js:165-178`).
7. Response shape conversions from camelCase to snake_case must match frontend expectations (`server/src/modules/folders/service.ts:34-35`, `frontend/src/HomePage/Folders.jsx:99-100`).
8. Legacy React patterns mixed with modern routes deserve regression testing (`frontend/src/App/App.jsx:509-517`).
9. Duplicate setup scripts can drift; root scripts delegate to server/frontend scripts (`package.json:30-69`, `server/package.json:7-48`, `frontend/package.json:267-304`).
10. Security headers and body parser changes should be checked at bootstrap (`server/src/main.ts:101-117`, `server/src/main.ts:137-139`).

