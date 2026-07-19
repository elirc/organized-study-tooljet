# Tier 1 Junior Missions

### Mission 1: The App's Heartbeat
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Trace how frontend and backend start.
**The Concept:** Every app has a heartbeat: the first code that makes everything else alive, like ToolJet loading the cockpit before any app builder controls can work.
**Design Intent Before You Read the Code:** Frontend config must load before render; backend modules/middleware must load before routes respond.
**Find It In The Code:** `frontend/src/index.jsx:15-65`, `server/src/main.ts:37-143`.
```jsx
appService.getConfig() // runtime config first; frontend/src/index.jsx:15-17
  .then((config) => { window.public_config = config; }) // global config; line 20
  .then(() => render(<AppWithProfiler />, document.getElementById('app'))); // mount; line 65
```
```ts
const app = await NestFactory.create(await AppModule.register({ IS_GET_CONTEXT: false }), { bufferLogs: true }); // server/src/main.ts:43-46
await setupApplicationMiddleware(app, appLogger); // filters/interceptors/pipes/ws; lines 90-93
app.setGlobalPrefix(urlPrefix + 'api', { exclude: pathsToExclude }); // lines 95-99
await app.listen(port, listen_addr); // lines 133-143
```
**The Aha Moment:** Boot code decides what every later feature can assume.
**Socratic Checkpoint:** What loads before React? What is stored on `window.public_config`? Which Nest module is registered first? Where is the `/api` prefix added? What port does the backend default to?
How to self-grade: strong answers cite `frontend/src/index.jsx:15-65` and `server/src/main.ts:37-143`.
**Connects To:** Mission 2 and Mission 8 because boot makes folders and navigation possible.

### Mission 2: The Folder Mental Map
**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Build a mental map of the main folders.
**The Concept:** A repo is like a ToolJet dashboard: folders group related apps so you do not hunt randomly.
**Design Intent Before You Read the Code:** Frontend, backend, plugins, Cypress tests, and docs each own different work.
**Find It In The Code:** `package.json:30-69`, `frontend/package.json:267-304`, `server/package.json:7-48`, `server/src/modules/app/module.ts:92-141`.
```json
"build": "npm run build:plugins:prod && npm run build:frontend && npm run build:server" // root orchestrates packages; package.json:43
"start": "webpack serve --hot --port 8082 --host 0.0.0.0" // frontend dev; frontend/package.json:268
"start:dev": "NODE_ENV=development nest start --watch" // backend dev; server/package.json:14
```
**The Aha Moment:** The repo is a coordinated set of packages, not one app folder.
**Socratic Checkpoint:** Which package owns Webpack? Which owns Nest? Where are modules registered? Where are Cypress files? Why does root use `npm --prefix`?
How to self-grade: cite the script lines and module registration lines above.
**Connects To:** Mission 3 and Mission 5 because folder knowledge makes contracts easier.

### Mission 3: TypeScript Is a Contract
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Understand backend DTO/entity contracts.
**The Concept:** DTOs are like ToolJet form constraints: they decide what input is valid before the workflow runs.
**Design Intent Before You Read the Code:** DTOs validate HTTP bodies; entities define persisted rows.
**Find It In The Code:** `server/src/modules/folders/dto/index.ts:30-52`, `server/src/entities/folder.entity.ts:17-63`, `server/src/main.ts:167-172`.
```ts
export class CreateFolderDto { // server/src/modules/folders/dto/index.ts:30
  @IsNotEmpty({ message: "Folder name can't be empty" }) // required user input; line 32
  @Transform(({ value }) => sanitizeInput(value).trim()) // sanitize before service; lines 33-36
  @Validate(AllowedCharactersValidator) // domain rule; line 37
  name: string;
  @IsString()
  type: string; // dashboard domain type; lines 41-42
}
```
**The Aha Moment:** Types here are also runtime gates because the global pipe is enabled.
**Socratic Checkpoint:** What rejects special characters? Where is trimming done? What database field stores organization? What enforces uniqueness? Where is validation globally enabled?
How to self-grade: cite `server/src/modules/folders/dto/index.ts:13-43`, `server/src/entities/folder.entity.ts:17-30`, `server/src/main.ts:167-172`.
**Connects To:** Mission 5 and Mission 12.

### Mission 4: Your First React Component
**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Read a function component with local state.
**The Concept:** `Folders` is the dashboard's folder shelf: it controls which grouped apps you see and how new shelves are created.
**Design Intent Before You Read the Code:** Props come from `HomePage`; local state controls modals/search/create/delete/update.
**Find It In The Code:** `frontend/src/HomePage/Folders.jsx:20-52`, `frontend/src/HomePage/Folders.jsx:78-123`, `frontend/src/HomePage/Folders.jsx:228-380`.
```jsx
export const Folders = function Folders({ folders, currentFolder, foldersChanged, appType }) { // props contract; lines 20-32
  const [showForm, setShowForm] = useState(false); // create modal; line 35
  const [newFolderName, setNewFolderName] = useState(''); // input; line 41
  function saveFolder() { // create action; line 78
    const newName = newFolderName?.trim().replace(/\s+/g, ' '); // normalize; line 79
    folderService.create(newName, appType).then(() => foldersChanged()); // API then refetch; lines 86-95
  }
}
```
**The Aha Moment:** Local UI state is temporary; source-of-truth folders are refetched by the parent.
**Socratic Checkpoint:** Which props are callbacks? Which state controls the modal? Why trim spaces? Where is search state? Where does the refetch happen?
How to self-grade: cite the three file ranges above and explain parent-child ownership.
**Connects To:** Mission 6 and Mission 7.

### Mission 5: Your First Node.js Route
**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Read a Nest controller and service.
**The Concept:** A route is like a ToolJet button action: it receives input, checks permission, and calls the real operation.
**Design Intent Before You Read the Code:** Controller stays thin; service owns transaction and DB write.
**Find It In The Code:** `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/service.ts:13-35`.
```ts
@UseGuards(JwtAuthGuard, FeatureAbilityGuard) // logged in + allowed; controller lines 18-20
@Post()
async create(@User() user, @Body() createFolderDto: CreateFolderDto) {
  return await this.foldersService.createFolder(user, createFolderDto); // delegate; line 22
}
```
**The Aha Moment:** The route is not the business logic; it is the gate and handoff.
**Socratic Checkpoint:** Which guards run? Where does the user come from? Where does the body go? Which function writes the DB? Why return `decamelizeKeys`?
How to self-grade: cite controller and service lines.
**Connects To:** Mission 12 and Mission 13.

### Mission 6: Props Are a Typed Contract
**Tier:** Junior
**Time Estimate:** 30 minutes
**Goal:** Follow props from parent dashboard to child folders.
**The Concept:** Props are dashboard wiring: `HomePage` connects power, data, and callbacks to `Folders`.
**Design Intent Before You Read the Code:** Parent owns fetched data; child owns interaction.
**Find It In The Code:** `frontend/src/HomePage/HomePage.jsx:1797-1809`, `frontend/src/HomePage/Folders.jsx:20-32`.
```jsx
<Folders
  folders={this.state.folders} // parent data; frontend/src/HomePage/HomePage.jsx:1798-1799
  currentFolder={currentFolder} // selected item; line 1800
  folderChanged={this.folderChanged} // child asks parent to switch; line 1801
  foldersChanged={this.foldersChanged} // child asks parent to refetch; line 1802
/>
```
**The Aha Moment:** The child does not own the dashboard list; it asks the parent to refresh it.
**Socratic Checkpoint:** Which prop is data? Which prop is selected state? Which callbacks mutate parent state? Which permissions are passed? Why does `appType` matter?
How to self-grade: cite both ranges and identify ownership.
**Connects To:** Mission 9 and Mission 14.

### Mission 7: Following Data Into the App
**Tier:** Junior
**Time Estimate:** 35 minutes
**Goal:** Trace fetching folders into dashboard state.
**The Concept:** Data enters like a datasource query result: service fetches, parent stores, child renders.
**Design Intent Before You Read the Code:** Fetch helper talks HTTP; parent merges response into state.
**Find It In The Code:** `frontend/src/_services/folder.service.js:13-15`, `frontend/src/HomePage/HomePage.jsx:283-301`.
```jsx
folderService.getAll(appSearchKey, this.props.appType).then((data) => { // fetch folders; HomePage lines 290-291
  const currentFolder = data?.folders?.find((folder) => currentFolderId && folder.id === currentFolderId); // preserve selection; lines 293-294
  this.setState({ folders: data.folders, foldersLoading: false, currentFolder: currentFolder || {} }); // lines 295-299
  currentFolder && this.fetchApps(1, currentFolder.id); // reload app list; line 300
});
```
**The Aha Moment:** Fetching folders can also trigger app-list fetching.
**Socratic Checkpoint:** Which endpoint returns folders? How is current folder preserved? What sets loading false? What triggers app fetch? What happens when no folder exists?
How to self-grade: cite service and state lines.
**Connects To:** Mission 14 and Mission 19.

### Mission 8: Navigation Is the App's Skeleton
**Tier:** Junior
**Time Estimate:** 40 minutes
**Goal:** Understand main frontend routing.
**The Concept:** Routes are the skeleton; dashboard, builder, viewer, settings, and database hang from it.
**Design Intent Before You Read the Code:** Protected screens are wrapped in route guards/components.
**Find It In The Code:** `frontend/src/App/App.jsx:55-76`, `frontend/src/App/App.jsx:258-518`.
```jsx
<BrowserRouter basename={window.public_config?.SUB_PATH || '/'}> // subpath-aware router; lines 65-67
  <Routes>
    <Route path="/:workspaceId/apps/:slug/:pageHandle?/*" element={<AppsRoute><AppLoader /></AppsRoute>} /> // builder; lines 264-271
    <Route path="/:workspaceId" element={<PrivateRoute><HomePage appType={'front-end'} /></PrivateRoute>} /> // dashboard; lines 484-490
  </Routes>
</BrowserRouter>
```
**The Aha Moment:** Most pages are route elements wrapped by access/layout components.
**Socratic Checkpoint:** What does `basename` use? Which route opens the builder? Which route opens dashboard? Which wrapper protects private pages? Which route opens ToolJet Database?
How to self-grade: cite `frontend/src/App/App.jsx:55-76`, `264-271`, `413-420`, `484-490`.
**Connects To:** Mission 13 and Mission 18.

