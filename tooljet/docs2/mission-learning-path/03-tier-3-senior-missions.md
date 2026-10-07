# Tier 3 Senior Missions

### Mission 18: Reverse-Engineer the Architecture Decisions
**Tier:** Senior
**Time Estimate:** 60 minutes
**Goal:** Infer why modules, guards, and stores are shaped this way.
**The Concept:** Architecture is the trail of past product pressure, like ToolJet's need to support apps, workflows, modules, CE/EE/Cloud, and plugins.
**Design Intent Before You Read the Code:** Look for extension seams and operational concerns.
**Find It In The Code:** `server/src/modules/app/module.ts:79-141`, `server/src/modules/app/loader.ts:143-172`, `frontend/src/AppBuilder/_stores/store.js:35-72`.
```ts
if (getTooljetEdition() !== TOOLJET_EDITIONS.Cloud) { conditionalImports.push(await WorkflowsModule.register(configs, true)); } // edition-aware module; module.ts:145-147
```
**The Aha Moment:** Dynamic registration exists because product editions and feature modules vary.
**Socratic Checkpoint:** What varies by edition? What varies by env? Which modules are conditional? What is the frontend equivalent composition? What decision would simplify onboarding but reduce flexibility?
How to self-grade: cite module/loader/store ranges and name tradeoffs.
**Connects To:** Mission 24.

### Mission 19: Find the Bugs Before They Happen
**Tier:** Senior
**Time Estimate:** 55 minutes
**Goal:** Predict defects from code shape.
**The Concept:** Senior debugging is weather prediction: read pressure changes before the storm reaches users.
**Design Intent Before You Read the Code:** Search for TODOs, stale APIs, unstable keys, and state double-writes.
**Find It In The Code:** `server/src/modules/folder-apps/service.ts:32-50`, `frontend/src/HomePage/Folders.jsx:113-123`, `frontend/src/HomePage/Folders.jsx:338-350`, `frontend/src/App/App.jsx:509-517`.
```jsx
key={index} // unstable if folder order changes; frontend/src/HomePage/Folders.jsx:338-350
updateSidebarNAV(updateSidebarNAV(folder?.name ?? getDefaultLabel())) // suspicious nested call; lines 119-120
```
**The Aha Moment:** Bugs often announce themselves as TODOs, old patterns, or identity mistakes.
**Socratic Checkpoint:** What permission TODO exists? Why is index key risky? What nested call looks wrong? Which route API looks stale? Which test would catch each?
How to self-grade: cite all ranges and propose observable symptoms.
**Connects To:** Mission 20 and Mission 23.

### Mission 20: The Bug Injection Challenge
**Tier:** Senior
**Time Estimate:** 70 minutes
**Goal:** Design tests from user-visible symptoms.
**The Concept:** Injecting bugs mentally is like testing ToolJet workflows by breaking each node's assumption.
**Design Intent Before You Read the Code:** Do not modify production code; write scenario descriptions and tests.
**Find It In The Code:** `frontend/src/HomePage/Folders.jsx:78-123`, `server/src/modules/folder-apps/service.ts:22-50`, `frontend/src/_stores/appDataStore.js:52-83`.
```js
appVersionService.autoSaveApp(...).catch((error) => { get().actions.setIsSaving(false); reject(error); }).finally(() => resolve()); // saving cleanup; appDataStore.js:63-82
```
**The Aha Moment:** A good bug scenario names symptom, trigger, expected state, and suspected owner.
**Socratic Checkpoint:** What would a user see if `isSaving` stayed true? What would cross-org folder linking look like? What folder rename symptom is visible? What API failure should reject? What state should recover?
How to self-grade: cite each suspected code range and define a test assertion.
**Connects To:** Mission 23.

### Mission 21: Performance X-Ray
**Tier:** Senior
**Time Estimate:** 55 minutes
**Goal:** Identify avoidable re-render and bundle risks.
**The Concept:** Performance is the dashboard's perceived weight: every extra rerender makes the builder feel heavier.
**Design Intent Before You Read the Code:** Look for large components, unstable keys, broad store selectors, and analyzer scripts.
**Find It In The Code:** `frontend/package.json:270-272`, `frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/HomePage/Folders.jsx:338-350`, `frontend/src/_hooks/useAppDarkMode.js:15-23`.
```jsx
filteredData.map((folder, index) => <a key={index}>...</a>) // prefer folder.id; Folders.jsx:338-350
```
**The Aha Moment:** Performance work starts by protecting identity and shrinking rerender surfaces.
**Socratic Checkpoint:** What script analyzes bundles? Which component is broad? Which key is unstable? What hook memoizes derived state? What metric would you capture?
How to self-grade: cite all ranges and propose one measurement.
**Connects To:** Mission 23 and Mission 24.

### Mission 22: The Security Audit
**Tier:** Senior
**Time Estimate:** 65 minutes
**Goal:** Review auth, workspace boundaries, and sensitive headers.
**The Concept:** Security in ToolJet is workspace isolation: one team's internal tools must not leak into another team's shelf.
**Design Intent Before You Read the Code:** Verify every mutation has authentication, authorization, and tenant scoping.
**Find It In The Code:** `frontend/src/_helpers/auth-header.js:16-38`, `server/src/modules/folders/controller.ts:18-37`, `server/src/modules/folders/service.ts:52-58`, `server/src/modules/folder-apps/service.ts:22-50`, `server/src/main.ts:114-127`.
```ts
return manager.delete(Folder, { id: folder.id, organizationId: user.organizationId }); // tenant-scoped delete; folders/service.ts:57
// TODO: check if folder under user.organizationId and user has edit permission on app // folder-apps/service.ts:32
```
**The Aha Moment:** Tenant scope must be enforced in the backend even if the frontend sends the right workspace.
**Socratic Checkpoint:** What header carries workspace? Which routes use guards? Which delete is scoped? Which service has a permission gap? Where are security headers set?
How to self-grade: cite all ranges and classify risk severity.
**Connects To:** Mission 24.

### Mission 23: Write the Test That Doesn't Exist
**Tier:** Senior
**Time Estimate:** 80 minutes
**Goal:** Design a high-value regression test.
**The Concept:** Tests are saved debugging sessions: they preserve what you learned after tracing a failure.
**Design Intent Before You Read the Code:** Choose risky behavior with clear expected output.
**Find It In The Code:** `server/src/modules/folders/service.ts:27-35`, `server/src/entities/folder.entity.ts:17-18`, `server/test/services/folder_apps.service.spec.ts:23-38`.
```ts
await expect(service.createFolder(user, { name: 'Ops', type: 'front-end' })).rejects.toMatchObject({
  response: expect.objectContaining({ message: 'This folder name is already taken.' }), // expected friendly error; folders/service.ts:27-32
});
```
**The Aha Moment:** Test the behavior users and reviewers care about, not just implementation lines.
**Socratic Checkpoint:** What risk is highest? What setup data is needed? What assertion proves behavior? Which existing test style can you follow? What could make the test flaky?
How to self-grade: cite the service/entity/test ranges and identify setup/assertion/cleanup.
**Connects To:** Mission 24.

### Mission 24: The Git History Tells a Story
**Tier:** Senior
**Time Estimate:** 45 minutes
**Goal:** Learn to infer architecture evolution from plausible commits.
**The Concept:** Git history is ToolJet's build log: it explains why parts exist, not just what exists now.
**Design Intent Before You Read the Code:** Read commits as product-pressure clues.
**Find It In The Code:** `server/src/modules/apps/util.service.ts:128-199`, `server/src/modules/folders/service.ts:52-58`, `server/src/modules/app/loader.ts:20-172`, `frontend/package.json:270-272`, `server/src/modules/folder-apps/service.ts:32-50`.
```text
feat(apps): initialize v1 home page during app creation -> points to AppsUtilService default version/page code.
security(folders): scope delete by organization -> points to FoldersService.deleteFolder tenant condition.
```
These messages are *invented* to fit the code. This import has a single snapshot commit, so there is no real history to look them up in. Write your own as practice, and include one that fixes the unscoped rename at `server/src/modules/folders/service.ts:42`.
**The Aha Moment:** A commit message should make future architecture easier to explain.
**Socratic Checkpoint:** What commit explains default pages? What commit explains tenant-scoped deletes? What commit explains module loader? What commit would close a security TODO? What commit would reduce frontend complexity?
How to self-grade: cite each file range and write five commit messages with impact.
**Connects To:** Future ownership work.

