# Tier 2 Mid-Level Missions

### Mission 9: State Has a Home and a Reason
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Compare dashboard state and app-builder state.
**The Concept:** State is like app data in ToolJet: put it near the thing that owns changes.
**Design Intent Before You Read the Code:** Dashboard uses class state; builder uses composed Zustand slices.
**Find It In The Code:** `frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/AppBuilder/_stores/store.js:35-72`, `frontend/src/_stores/appDataStore.js:12-83`.
```js
export default create(zustandDevTools(immer((...state) => ({ // AppBuilder/_stores/store.js:35-37
  ...createAppSlice(...state), // feature slices compose the store; lines 40-68
})), { name: 'App Builder Store' })); // line 70
```
**The Aha Moment:** Temporary dashboard state and long-lived builder state use different tools.
**Socratic Checkpoint:** Which state is class-based? Which is Zustand? What state tracks saving? Which slices compose the builder store? Why not put dashboard folders in the builder store?
How to self-grade: cite all three ranges and explain ownership.
**Connects To:** Mission 11 and Mission 17.

### Mission 10: The Custom Hook Ecosystem
**Tier:** Mid-Level
**Time Estimate:** 35 minutes
**Goal:** Read custom hooks and what they hide.
**The Concept:** Hooks are reusable controls, like ToolJet components that package repeated behavior.
**Design Intent Before You Read the Code:** Hooks should hide subscription/derived-state details without hiding ownership.
**Find It In The Code:** `frontend/src/_hooks/useAppDarkMode.js:1-32`, `frontend/src/modules/common/hooks/useEnterKeyPress.jsx:1-17`.
```js
const isAppDarkMode = useMemo(() => { // derived value; useAppDarkMode.js:15
  if (appMode === 'light') return false; // explicit app setting; lines 16-17
  if (appMode === 'dark') return true; // lines 18-19
  return localStorage.getItem('darkMode') === 'true'; // fallback to platform mode; line 21
}, [appMode, isTJDarkMode]); // recompute when selected store state changes; line 23
```
**The Aha Moment:** A good hook turns repeated condition logic into one named decision.
**Socratic Checkpoint:** Which store does dark mode read? Why use `useMemo`? What cleanup does `useEnterKeyPress` do? What dependency can cause extra listener churn? What app domain does dark mode affect?
How to self-grade: cite hook lines and name hidden behavior.
**Connects To:** Mission 21 and Mission 17.

### Mission 11: Side Effects Are Promises to the System
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Trace side effects in UI and store actions.
**The Concept:** A side effect is a promise to the rest of ToolJet: after a click, API/state/navigation/analytics must agree.
**Design Intent Before You Read the Code:** Side effects should set loading, call service, handle success/failure, and clean up.
**Find It In The Code:** `frontend/src/HomePage/Folders.jsx:78-107`, `frontend/src/_stores/appDataStore.js:52-83`.
```jsx
setCreationStatus(true); // show pending UI; Folders.jsx:85
folderService.create(newName, appType) // network effect; lines 86-88
  .then(() => { setCreationStatus(false); foldersChanged(); }) // cleanup + refetch; lines 89-95
  .catch((error) => { handleHttpErrorMessages(error, 'folder'); setCreationStatus(false); }); // lines 102-105
```
**The Aha Moment:** Good side effects leave the UI in a known state on success and failure.
**Socratic Checkpoint:** Where is loading set? Where is it cleared? Where does failure go? What store action saves app diffs? What happens in `.finally`?
How to self-grade: cite both ranges and track state before/after.
**Connects To:** Mission 14 and Mission 23.

### Mission 12: The Full API Contract
**Tier:** Mid-Level
**Time Estimate:** 50 minutes
**Goal:** Map frontend request to backend validation and response.
**The Concept:** API contracts are like ToolJet datasource query contracts: caller and callee must agree on shape.
**Design Intent Before You Read the Code:** Frontend sends snake-ish endpoint names and JSON; backend validates DTO and decamelizes return.
**Find It In The Code:** `frontend/src/_services/folder.service.js:18-30`, `frontend/src/_helpers/auth-header.js:5-38`, `server/src/modules/folders/dto/index.ts:30-43`, `server/src/modules/folders/service.ts:13-35`.
```js
const body = { name, type }; // frontend/src/_services/folder.service.js:18-22
return fetch(`${config.apiUrl}/folders`, { method: 'POST', headers: authHeader(), credentials: 'include', body: JSON.stringify(body) }) // lines 24-30
```
**The Aha Moment:** The contract is spread across service helper, auth helper, DTO, and response transformation.
**Socratic Checkpoint:** What is sent? What headers are attached? What validates name? What catches duplicate name? What key casing returns?
How to self-grade: cite all ranges and draw request/response shapes.
**Connects To:** Mission 13 and Mission 14.

### Mission 13: The Middleware Chain
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Understand guards, pipes, filters, interceptors.
**The Concept:** Middleware is ToolJet's backstage crew: users see the page, but guards and pipes make it safe.
**Design Intent Before You Read the Code:** Cross-cutting behavior belongs at bootstrap and decorators.
**Find It In The Code:** `server/src/main.ts:90-127`, `server/src/main.ts:167-172`, `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/session/guards/jwt-auth.guard.ts:1-5`.
```ts
app.useGlobalInterceptors(new ResponseInterceptor(...)); // response normalization; server/src/main.ts:169
app.useGlobalFilters(new AllExceptionsFilter(appLogger)); // centralized errors; line 170
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true })); // DTO gate; line 171
@UseGuards(JwtAuthGuard, FeatureAbilityGuard) // route-specific access; folders/controller.ts:18-20
```
**The Aha Moment:** Controllers look simple because the framework has already done a lot of work.
**Socratic Checkpoint:** Which pipe validates DTOs? Which guard authenticates? Where are security headers set? Where is ability guard validation run? Why does controller code stay thin?
How to self-grade: cite main and controller lines.
**Connects To:** Mission 18 and Mission 22.

### Mission 14: End-to-End Feature Trace
**Tier:** Mid-Level
**Time Estimate:** 60 minutes
**Goal:** Trace create folder from UI to DB and back.
**The Concept:** This is a ToolJet workflow: trigger, query, backend operation, response, UI update.
**Design Intent Before You Read the Code:** Every layer owns one part and hands off cleanly.
**Find It In The Code:** `frontend/src/HomePage/Folders.jsx:78-107`, `frontend/src/_services/folder.service.js:18-30`, `frontend/src/_helpers/handle-response.js:17-117`, `server/src/modules/folders/controller.ts:18-23`, `server/src/modules/folders/service.ts:13-35`, `server/src/entities/folder.entity.ts:17-63`, `frontend/src/HomePage/HomePage.jsx:313-315`.
```ts
return await manager.save(manager.create(Folder, { // DB insert; server/src/modules/folders/service.ts:18-19
  name: folderName, organizationId: user?.organizationId, type, // tenant + domain; lines 20-24
})); // saved entity; line 26
```
**The Aha Moment:** A single button click touches seven files.
**Socratic Checkpoint:** What is normalized in UI? What URL is called? What parses errors? What guards run? What DB constraint matters?
How to self-grade: cite all ranges in chronological order.
**Connects To:** Mission 19 and Mission 23.

### Mission 15: Read the Diff Like an Engineer
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Practice reviewing a hypothetical folder color change.
**The Concept:** A diff is not lines changed; it is behavior changed across the ToolJet flow.
**Design Intent Before You Read the Code:** Any new folder field must cross UI, request, DTO, entity, migration, response, and tests.
**Find It In The Code:** `frontend/src/HomePage/Folders.jsx:228-380`, `frontend/src/_services/folder.service.js:18-30`, `server/src/modules/folders/dto/index.ts:30-52`, `server/src/entities/folder.entity.ts:23-35`, `server/src/modules/folders/service.ts:18-26`.
```ts
manager.create(Folder, { name: folderName, organizationId: user?.organizationId, type }) // add new persisted fields here only after DTO/entity/migration; service.ts:18-26
```
**The Aha Moment:** Review by following ownership, not file order in the diff.
**Socratic Checkpoint:** Which file owns form UI? Which owns payload? Which owns validation? Which owns schema? Which owns persistence?
How to self-grade: a strong answer lists all five ownership points with lines.
**Connects To:** Mission 19 and Mission 23.

### Mission 16: Composition Over Inheritance
**Tier:** Mid-Level
**Time Estimate:** 40 minutes
**Goal:** See module/store composition patterns.
**The Concept:** ToolJet builds big behavior by composing modules and slices, like building apps from components.
**Design Intent Before You Read the Code:** Keep feature areas independently registered.
**Find It In The Code:** `server/src/modules/app/module.ts:92-141`, `frontend/src/AppBuilder/_stores/store.js:1-72`.
```ts
const baseImports = [await FoldersModule.register(configs, true), await AppsModule.register(configs, true), ...]; // server module composition; module.ts:92-141
```
```js
...createAppSlice(...state), ...createDataQuerySlice(...state), ...createEventsSlice(...state) // Zustand slice composition; store.js:38-68
```
**The Aha Moment:** The architecture grows by registering slices/modules instead of subclassing a giant base.
**Socratic Checkpoint:** What backend list composes features? What frontend list composes state? Why pass `configs`? Why use `immer`? What feature would you add where?
How to self-grade: cite both ranges and explain extension points.
**Connects To:** Mission 18 and Mission 24.

### Mission 17: TypeScript's Hidden Work
**Tier:** Mid-Level
**Time Estimate:** 45 minutes
**Goal:** Identify hidden validation and transformation.
**The Concept:** TypeScript plus decorators are invisible guardrails, like component property panels preventing invalid config.
**Design Intent Before You Read the Code:** Avoid trusting raw JSON; validate and transform.
**Find It In The Code:** `server/src/main.ts:167-172`, `server/src/modules/apps/dto/index.ts:11-30`, `server/src/modules/folders/dto/index.ts:30-52`.
```ts
@Transform(({ value }) => sanitizeInput(value).trim()) // sanitize folder name before service; folders/dto/index.ts:33-36
@IsEnum(APP_TYPES, { message: 'Invalid app type.' }) // restrict app type; apps/dto/index.ts:22-25
```
**The Aha Moment:** The service receives a shaped object because the framework shaped it first.
**Socratic Checkpoint:** What does `whitelist` imply? Which DTO transforms input? Which DTO uses enum validation? What field has max length? Which values are optional?
How to self-grade: cite the three ranges.
**Connects To:** Mission 22 and Mission 23.

