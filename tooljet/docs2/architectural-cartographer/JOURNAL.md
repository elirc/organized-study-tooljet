# Cartographer Journal

## First-Pass Mental Model

ToolJet is a multi-package JavaScript/TypeScript monorepo with a React/Webpack frontend under `frontend/`, a NestJS backend under `server/`, shared/plugin packages under `plugins/` and `marketplace/`, and Cypress/server/plugin tests outside the main app packages (`package.json:30-69`, `frontend/package.json:267-304`, `server/package.json:7-48`, `cypress-tests/package.json:1-20`). The frontend boots by fetching runtime config, initializing i18n/Sentry, then rendering `App` (`frontend/src/index.jsx:15-65`). The backend boots Nest from `server/src/main.ts`, loads `AppModule`, registers middleware, guards, versioning, security headers, and listens on port `3000` unless overridden (`server/src/main.ts:37-143`).

## Inspection Discoveries

The backend is not a small REST server; it is a modular Nest app whose main module imports many feature modules, including auth, folders, folder-apps, apps, versions, data queries, plugins, ToolJet DB, workflows, AI, custom styles, app permissions, Git sync, and SCIM (`server/src/modules/app/module.ts:92-141`). The loader wires TypeORM twice: main ToolJet data and ToolJet DB/PostgREST data (`server/src/modules/app/loader.ts:24-33`, `server/src/modules/app/loader.ts:111-113`). Runtime env is loaded from `../.env.${NODE_ENV}` and `../.env` (`server/src/modules/app/loader.ts:57-61`).

The dashboard folder flow is an excellent teaching anchor because it crosses UI state, a fetch service, auth headers, Nest guards, DTO validation, TypeORM persistence, unique constraints, and UI refresh (`frontend/src/HomePage/Folders.jsx:78-107`, `frontend/src/_services/folder.service.js:18-30`, `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/dto/index.ts:30-43`, `server/src/modules/folders/service.ts:13-35`, `server/src/entities/folder.entity.ts:17-63`).

The app creation flow is the deeper anchor because it creates the app, default app version, default page, optional module container layouts, audit context, then navigates to the app builder (`frontend/src/HomePage/HomePage.jsx:325-350`, `frontend/src/_services/apps.service.js:69-83`, `server/src/modules/apps/controller.ts:29-55`, `server/src/modules/apps/service.ts:66-93`, `server/src/modules/apps/util.service.ts:55-199`).

## Teaching Anchors Chosen

Top files: `frontend/src/index.jsx`, `frontend/src/App/App.jsx`, `frontend/src/HomePage/HomePage.jsx`, `frontend/src/HomePage/Folders.jsx`, `frontend/src/_services/folder.service.js`, `frontend/src/_helpers/auth-header.js`, `frontend/src/_helpers/handle-response.js`, `frontend/src/AppBuilder/_stores/store.js`, `frontend/src/_stores/appDataStore.js`, `frontend/src/_hooks/useAppDarkMode.js`, `server/src/main.ts`, `server/src/modules/app/module.ts`, `server/src/modules/app/loader.ts`, `server/src/modules/folders/controller.ts`, `server/src/modules/folders/service.ts`, `server/src/modules/folders/dto/index.ts`, `server/src/entities/folder.entity.ts`, `server/src/modules/apps/controller.ts`, `server/src/modules/apps/service.ts`, `server/src/modules/apps/util.service.ts`.

## Where A Junior Might Get Confused

React Router v6 is used in `frontend/src/App/App.jsx:258-518`, but one catch-all route still uses a `render` prop pattern at `frontend/src/App/App.jsx:509-517`, which looks like older React Router style. The frontend uses both class components and hooks: `HomePageComponent` is class-based (`frontend/src/HomePage/HomePage.jsx:61-80`), while `Folders` is a function component with hooks (`frontend/src/HomePage/Folders.jsx:20-52`). Backend files use DTO classes and decorators, which can look like magic until you connect them to the global `ValidationPipe` in `server/src/main.ts:167-172`.

## Where Mid-Level Engineers Should Slow Down

Slow down around transaction boundaries and response shape conversions. Folder creation wraps TypeORM writes in `dbTransactionWrap` and returns `decamelizeKeys(folder)` (`server/src/modules/folders/service.ts:16-35`). App creation nests a service call and utility call, creates multiple records, and returns a decamelized app (`server/src/modules/apps/service.ts:66-93`, `server/src/modules/apps/util.service.ts:55-199`). Frontend fetch helpers expect JSON and reject a normalized `{ error, data, statusCode }` object on failure (`frontend/src/_helpers/handle-response.js:17-117`).

## Where Senior Engineers Should Be Skeptical

Watch for authorization gaps and stale patterns. `FolderAppsService.create` and `remove` both include TODOs about organization/permission validation (`server/src/modules/folder-apps/service.ts:22-50`). `Folders.handleFolderChange` calls `updateSidebarNAV(updateSidebarNAV(...))`, which appears to pass the return value of a state setter into itself (`frontend/src/HomePage/Folders.jsx:113-123`). App boot still uses `render` from `react-dom`, with a commented `createRoot` line (`frontend/src/index.jsx:1-2`, `frontend/src/index.jsx:65-66`).

## Checkpoint Use

A strong checkpoint answer cites the file and line range, names what owns the decision, explains the data shape entering and leaving that layer, and identifies one failure mode. Example: for folder creation, mention UI validation in `frontend/src/HomePage/Folders.jsx:78-84`, request construction in `frontend/src/_services/folder.service.js:18-30`, guard/route ownership in `server/src/modules/folders/controller.ts:18-23`, DTO validation in `server/src/modules/folders/dto/index.ts:30-43`, persistence in `server/src/modules/folders/service.ts:13-35`, and uniqueness in `server/src/entities/folder.entity.ts:17-18`.

