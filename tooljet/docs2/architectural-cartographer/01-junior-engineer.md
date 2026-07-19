# Junior Engineer Guide

## Local Setup

Use Node `22.15.1` and npm `10.9.2` because root `package.json` declares those engines (`package.json:5-8`). Install dependencies separately because root scripts build/install with `npm --prefix frontend`, `npm --prefix server`, and `npm --prefix plugins` (`package.json:31-43`). The frontend dev server runs on `8082` (`frontend/package.json:267-269`). The backend starts with `npm --prefix server run start:dev`, which runs Nest in watch mode (`server/package.json:13-15`). Database setup is reconstructed from scripts: create DB and migrate with root `npm run db:setup`, or server `npm run db:setup`; seeding exists as `db:seed` but root setup does not automatically seed (`package.json:47-56`, `server/package.json:24-36`). Environment setup starts from `.env.example`, which lists `TOOLJET_HOST`, `LOCKBOX_MASTER_KEY`, `SECRET_KEY_BASE`, Postgres vars, ToolJet DB vars, and PostgREST vars (`.env.example:1-38`).

Suggested local flow:

```bash
npm install
npm --prefix frontend install
npm --prefix server install
npm --prefix plugins install
cp .env.example .env
npm run db:setup
npm --prefix server run start:dev
npm --prefix frontend run start
```

Missing from inspected files: a single root `dev` script that starts frontend and backend together is not present in `package.json:30-69`.

## Folder Orientation

Frontend lives in `frontend/src`, with top-level boot/routing in `frontend/src/index.jsx:15-65` and `frontend/src/App/App.jsx:55-76`. Dashboard screens live under `frontend/src/HomePage`, including dashboard state in `HomePage.jsx` and folder UI in `Folders.jsx` (`frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/HomePage/Folders.jsx:20-52`). Shared request helpers live in `frontend/src/_services` and `frontend/src/_helpers`, including folder API calls and auth headers (`frontend/src/_services/folder.service.js:13-30`, `frontend/src/_helpers/auth-header.js:5-38`). App-builder state uses Zustand slices under `frontend/src/AppBuilder/_stores` (`frontend/src/AppBuilder/_stores/store.js:1-72`).

Backend lives in `server/src`, with Nest bootstrap in `server/src/main.ts:37-143`, app/module composition in `server/src/modules/app/module.ts:92-141`, and loader/database wiring in `server/src/modules/app/loader.ts:24-33`. Feature modules live under `server/src/modules`, such as folders, folder-apps, apps, auth, session, data-sources, and ToolJet DB (`server/src/modules/app/module.ts:25-45`). TypeORM entities live under `server/src/entities`, including `Folder` and `App` (`server/src/entities/folder.entity.ts:17-63`, `server/src/entities/app.entity.ts:25-150`).

## Entry Point Walkthroughs

Frontend:

```jsx
appService
  .getConfig() // fetch runtime config before React renders; see frontend/src/index.jsx:15-17
  .then((config) => {
    window.public_config = config; // global config later used for router basename/API behavior; line 20
    const language = config.LANGUAGE || 'en'; // i18n source; line 21
    i18n.use(Backend).use(initReactI18next).init({ /* translation loading */ }); // lines 23-33

    if (window.public_config.APM_VENDOR === 'sentry') {
      Sentry.init({ /* React Router tracing integration */ }); // lines 35-62
    }
  })
  .then(() => render(<AppWithProfiler />, document.getElementById('app'))); // actual mount; line 65
```

Backend:

```ts
const app = await NestFactory.create<NestExpressApplication>(
  await AppModule.register({ IS_GET_CONTEXT: false }), // load ToolJet modules; server/src/main.ts:43
  { bufferLogs: true, abortOnError: false }            // boot even while logs buffer; lines 43-46
);
await setupApplicationMiddleware(app, appLogger);      // interceptor/filter/pipe/ws; lines 90-93,167-172
app.setGlobalPrefix(urlPrefix + 'api', { exclude: pathsToExclude }); // API prefix; lines 95-99
setupBodyParsers(app, configService);                  // payload parsing; lines 101-104
setSecurityHeaders(app, configService, appLogger);      // central security headers; lines 114-117
await app.listen(port, listen_addr, async function () { // listen on PORT or 3000; lines 133-143
  logStartupInfo(configService, appLogger);
});
```

## TypeScript Orientation

Backend DTOs are runtime contracts. `AppCreateDto` requires `name`, `type`, and validates `type` against `APP_TYPES` (`server/src/modules/apps/dto/index.ts:11-30`). `CreateFolderDto` sanitizes and validates folder names before service code runs (`server/src/modules/folders/dto/index.ts:30-43`). Entities are database contracts: `Folder` maps to the `folders` table and has a uniqueness rule on `name`, `organizationId`, and `type` (`server/src/entities/folder.entity.ts:17-30`).

## React Component Anatomies

Simple component:

```jsx
const Tooltip = ({ tooltipLabel, supportingText, theme, arrow, children, width, className }) => { // props contract; frontend/src/components/ui/Tooltip/Tooltip.jsx:7
  return (
    <div className={cn(arrowVariants({ arrow }), className)}> // variant styling; lines 8-12
      <div className={cn(tooltipVariants({ arrow, theme }), '...')} style={{ width }}> // layout + theme; lines 10-18
        {children && children} // custom body overrides label rendering; line 19
        {!children && <div className="tw-text-[12px]">{tooltipLabel}</div>} // default body; lines 20-29
        {supportingText && <div className="tw-text-[12px]/[20px]">{supportingText}</div>} // optional help; lines 30-38
      </div>
      {arrow && <Arrow side={arrow} theme={theme} />} // optional pointer; line 40
    </div>
  );
};
```

Form label component:

```jsx
function Label({ label, width, inputId, isMandatory, direction, defaultAlignment }) { // frontend/src/_ui/Label.jsx:8-23
  const { moduleId } = useModuleContext(); // module-aware builder context; line 24
  const isViewerMode = useStore((state) => state.modeStore.modules[moduleId].currentMode === 'view', shallow); // Zustand selector; line 25
  return label && (width > 0 || auto) && (
    <label htmlFor={isViewerMode ? inputId : undefined}> // avoid edit-mode focus; line 40
      <p>{label}{isMandatory && <span>*</span>}</p> // label plus required marker; lines 63-75
    </label>
  );
}
```

Complex dashboard component:

```jsx
export const Folders = function Folders({ folders, currentFolder, foldersChanged, appType }) { // frontend/src/HomePage/Folders.jsx:20-32
  const [newFolderName, setNewFolderName] = useState(''); // modal input; line 41
  const [filteredData, setFilteredData] = useState(folders); // visible list; line 45

  function saveFolder() { // create flow begins; line 78
    const newName = newFolderName?.trim().replace(/\s+/g, ' '); // normalize spaces; line 79
    if (!newName) { setErrorText("Folder name can't be empty"); return; } // frontend guard; lines 80-83
    folderService.create(newName, appType) // POST /folders; lines 86-88
      .then((data) => {
        foldersChanged(); // parent refetches from backend; line 94
        posthogHelper.captureEvent('create_folder', { folder_id: data?.id }); // analytics; lines 95-100
      })
      .catch((error) => handleHttpErrorMessages(error, 'folder')); // central error display; lines 102-105
  }
}
```

## Backend Route Anatomies

Folder create:

```ts
@UseGuards(JwtAuthGuard, FeatureAbilityGuard) // user must be logged in and allowed; server/src/modules/folders/controller.ts:18-20
@Post()
async create(@User() user, @Body() createFolderDto: CreateFolderDto) { // user decorator + validated DTO; line 21
  return await this.foldersService.createFolder(user, createFolderDto); // service owns transaction/write; line 22
}
```

Folder service:

```ts
async createFolder(user, createFolderDto: CreateFolderDto) { // server/src/modules/folders/service.ts:13
  const folderName = createFolderDto.name; // DTO already sanitized by pipe; line 14
  return await dbTransactionWrap(async (manager: EntityManager) => { // transaction boundary; line 16
    const folder = await catchDbException(async () => { // DB constraint translation; line 17
      return await manager.save(manager.create(Folder, { name: folderName, organizationId: user?.organizationId, type })); // lines 18-26
    }, [{ dbConstraint: DataBaseConstraints.FOLDER_NAME_UNIQUE, message: 'This folder name is already taken.' }]); // lines 27-32
    return decamelizeKeys(folder); // frontend receives snake_case; line 34
  });
}
```

App create:

```ts
@UseGuards(JwtAuthGuard, AppCountGuard, FeatureAbilityGuard) // auth + license + feature permission; server/src/modules/apps/controller.ts:29-31
@Post()
create(@User() user, @Body() appCreateDto: AppCreateDto, @Res({ passthrough: true }) response, @AiCookies() cookies) { // lines 32-37
  if (cookies.tj_ai_prompt) response.clearCookie('tj_ai_prompt', { secure: isHttpsEnabled(), httpOnly: true, sameSite: 'lax' }); // lines 38-46
  return this.appsService.create(user, appCreateDto); // line 55
}
```

## Domain Glossary

App: a low-code application record stored in `apps` with `type`, `name`, `slug`, visibility, organization, and current version fields (`server/src/entities/app.entity.ts:25-67`).
Workflow: an app type that can receive a `workflowApiToken` and defaults maintenance on during creation (`server/src/modules/apps/util.service.ts:72-123`).
Module: an app type that gets a default `ModuleContainer` component and desktop/mobile layouts during creation (`server/src/modules/apps/util.service.ts:142-183`).
Folder: dashboard grouping for apps/workflows/modules with unique `(name, organizationId, type)` (`server/src/entities/folder.entity.ts:17-30`).
Folder app: join record linking a folder and app (`server/src/modules/folder-apps/service.ts:22-44`).
Workspace/organization: current workspace id is sent in `tj-workspace-id` (`frontend/src/_helpers/auth-header.js:16-24`) and saved as `organizationId` on entities (`server/src/entities/app.entity.ts:53-58`, `server/src/entities/folder.entity.ts:29-30`).
App version: default `v1` is created on app creation (`server/src/modules/apps/util.service.ts:128-130`).
Page: default `Home` page is created for new apps (`server/src/modules/apps/util.service.ts:132-140`).
ToolJet DB: separate TypeORM connection and PostgREST schema refresh path (`server/src/modules/app/loader.ts:111-113`, `server/src/modules/app/module.ts:181-204`).

## Junior Checkpoint

1. What file renders React after config loads?
2. Which route shows the dashboard for `/:workspaceId`?
3. What function sends the folder creation HTTP request?
4. Which backend decorators protect folder creation?
5. Where is folder-name validation defined?
6. What database uniqueness rule prevents duplicate folder names?
7. What callback refreshes folders after creation?

How to self-grade: strong answers cite `frontend/src/index.jsx:15-65`, `frontend/src/App/App.jsx:484-490`, `frontend/src/_services/folder.service.js:18-30`, `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/dto/index.ts:30-43`, `server/src/entities/folder.entity.ts:17-18`, and `frontend/src/HomePage/Folders.jsx:88-101`.

