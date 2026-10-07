# Senior Engineer Guide

## Architectural Critique

Scalability: 3/5. Modular Nest boundaries and TypeORM connections scale conceptually (`server/src/modules/app/module.ts:92-141`, `server/src/modules/app/loader.ts:111-113`), but dashboard components like `HomePage.jsx` are very large class components (`frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/HomePage/HomePage.jsx:1770-1835`).

TypeScript discipline: 3/5. Backend DTO/entity typing is strong (`server/src/modules/apps/dto/index.ts:11-30`, `server/src/entities/app.entity.ts:25-150`), but frontend is mostly JS/JSX and relies on PropTypes/selectors rather than TS contracts (`frontend/src/components/ui/Tooltip/Tooltip.jsx:47-64`).

Separation of concerns: 3/5. Controllers are thin (`server/src/modules/folders/controller.ts:18-23`), but app creation logic in `AppsUtilService.create` performs many responsibilities in one method (`server/src/modules/apps/util.service.ts:55-199`).

Testability: 3/5. Jest/Cypress exist (`server/package.json:17-23`, `frontend/package.json:275-304`, `cypress-tests/cypress.config.js:1-80`), but the inspected folder service test appears to reference older service signatures (`server/test/services/folder_apps.service.spec.ts:23-38` vs `server/src/modules/folders/service.ts:13-35`).

Maintainability: 3/5. Feature modules are discoverable (`server/src/modules/app/module.ts:92-141`), but mixed React Router styles and class/hook blends increase cognitive load (`frontend/src/App/App.jsx:509-517`, `frontend/src/HomePage/Folders.jsx:20-52`).

Security posture: 3/5. Guards and security headers are centralized (`server/src/main.ts:114-127`, `server/src/modules/folders/controller.ts:18-23`), but explicit TODOs show missing org/permission checks in folder-app links (`server/src/modules/folder-apps/service.ts:32-50`).

Performance: 3/5. The app has bundle analyzer scripts (`frontend/package.json:270-272`) and memoized dark mode (`frontend/src/_hooks/useAppDarkMode.js:15-23`), but dashboard list rendering uses index keys (`frontend/src/HomePage/Folders.jsx:338-350`) and large components can rerender broadly.

## Performance Audit

Finding: `Folders` maps with `key={index}`, which can preserve wrong child state after reordering (`frontend/src/HomePage/Folders.jsx:338-350`).

Corrected snippet:

```jsx
filteredData.map((folder) => (
  <a
    key={folder.id} // stable identity from backend entity; Folder.id exists at server/src/entities/folder.entity.ts:20-21
    data-cy={`${folder.name.toLowerCase().replace(/\s+/g, '-')}-list-card`}
  >
    {folder.name}
  </a>
));
```

Finding: `HomePage.fetchFolders` can trigger `fetchApps` whenever a current folder exists, which may surprise searches and route changes (`frontend/src/HomePage/HomePage.jsx:283-301`). Consider guarding repeated `currentFolderId` transitions.

## Security Audit

Finding: `FolderAppsService.create` does not verify folder organization or app edit permission; the TODO states this explicitly (`server/src/modules/folder-apps/service.ts:22-44`). Corrected shape:

```ts
async create(folderId: string, appId: string, user: User): Promise<FolderApp> {
  return dbTransactionWrap(async (manager) => {
    const folder = await manager.findOneOrFail(Folder, {
      where: { id: folderId, organizationId: user.organizationId }, // enforce workspace boundary
    });
    // Then check app edit permission before manager.save(...)
  });
}
```

Finding (missed by the TODO-driven review): `FoldersService.updateFolder` is **not** tenant-scoped. Delete loads by `{ id, organizationId }` and then deletes by both (`server/src/modules/folders/service.ts:52-58`), but rename runs `manager.update(Folder, { id: folderId }, { name: folderName })` with no organization condition (`server/src/modules/folders/service.ts:37-51`, line 42). The guard doesn't compensate. `FeatureAbilityFactory` grants `UPDATE_FOLDER` on the `Folder` subject type with **no conditions** to anyone with `folderCRUD`/admin (`server/src/modules/folders/ability/index.ts`), and the controller passes the raw `:id` straight through (`server/src/modules/folders/controller.ts:25-30`). By reading alone, a folder-admin in workspace A who knows a folder UUID from workspace B can rename it. UUIDs make that hard to exploit, but "unguessable" is not authorization. The fix mirrors delete: `manager.update(Folder, { id: folderId, organizationId: user.organizationId }, ...)` and throw `NotFoundException` when `affected === 0`. The same reasoning applies to `FolderAppsService.remove` (`server/src/modules/folder-apps/service.ts:47-52`), which deletes by `{ folderId, appId }` under its own TODO. This is unverified at runtime: confirm no middleware sets `tj_resource_id` for this route (`server/src/modules/app/guards/ability.guard.ts:144-147`) before filing.
**Check:** list every `manager.update`/`manager.delete` in `server/src/modules/folders/` and `folder-apps/`, and mark each as tenant-scoped or not. You should find exactly one scoped write.

Finding: `authHeader` reads PAT from embedded app context and sends it as `tj_auth_token` outside login/logout (`frontend/src/_helpers/auth-header.js:27-36`). Any new endpoint that accepts PAT should verify route scope and audit behavior.

## TypeScript Discipline Review

Backend type contracts are strongest at DTO/entity boundaries (`server/src/modules/folders/dto/index.ts:30-52`, `server/src/entities/folder.entity.ts:17-63`). Weak spots are `any`/untyped controller parameters such as `@Query() query` in folder-apps (`server/src/modules/folder-apps/controller.ts:20-25`). There is also the inline body type `@Body() createBody: { folder_id: string; app_id: string }` (line 29). The global `ValidationPipe({ whitelist: true, transform: true })` (`server/src/main.ts:171`) validates only *class* DTOs with decorators, so an inline object type gets no runtime validation at all, and a missing `folder_id` reaches the service as `undefined` and loosely typed `user` in `FoldersService.createFolder` (`server/src/modules/folders/service.ts:13-16`).

## Custom Abstractions Inventory

`dbTransactionWrap` centralizes transactions used by folders, folder-apps, and apps (`server/src/modules/folders/service.ts:16-35`, `server/src/modules/folder-apps/service.ts:22-44`, `server/src/modules/apps/service.ts:66-93`). `InitModule` and `InitFeature` annotate controllers for feature/guard validation (`server/src/modules/folders/controller.ts:13-20`, `server/src/modules/apps/controller.ts:24-31`). `AppModuleLoader` abstracts static/dynamic module loading (`server/src/modules/app/loader.ts:20-172`). Zustand slice composition abstracts app-builder state into many slices (`frontend/src/AppBuilder/_stores/store.js:1-72`).

## Testing Assessment And Runnable Test

Risky untested behavior: duplicate folder creation should translate the DB constraint into a friendly error (`server/src/modules/folders/service.ts:27-32`, `server/src/entities/folder.entity.ts:17-18`). Add a focused server Jest test near folder service tests:

```ts
it('returns a friendly duplicate-folder-name error inside one organization and type', async () => {
  const user = { id: 'user-1', organizationId: 'org-1' } as any;
  await service.createFolder(user, { name: 'Ops', type: 'front-end' });

  await expect(service.createFolder(user, { name: 'Ops', type: 'front-end' })).rejects.toMatchObject({
    response: expect.objectContaining({ message: 'This folder name is already taken.' }),
  });
});
```

## Bug Injection Exercise

1. Symptom: after renaming a folder, breadcrumb sometimes shows blank. Test scenario: rename current folder and assert breadcrumb text updates. Inspect `frontend/src/HomePage/Folders.jsx:172-190` and `frontend/src/HomePage/Folders.jsx:113-123`.
2. Symptom: moving an app into a folder succeeds for a folder in another organization. Test scenario: create folder/app under different orgs and call `FolderAppsService.create`. Inspect `server/src/modules/folder-apps/service.ts:22-44`.
3. Symptom: folder search loses current selection after refresh. Test scenario: search while a folder is selected and assert `currentFolder` remains stable. Inspect `frontend/src/HomePage/HomePage.jsx:283-301`.
4. Symptom: app-builder saving spinner never clears after API rejection. Test scenario: mock `autoSaveApp` rejection and assert `isSaving` false. Inspect `frontend/src/_stores/appDataStore.js:52-83`.
5. Symptom: duplicate app names show raw database error. Test scenario: duplicate `AppsUtilService.create` name and assert friendly message. Inspect `server/src/modules/apps/util.service.ts:63-127`.

## Git History Learning Exercise

These are **hypothetical commit messages**, written to match the current code. They are not real ToolJet commits, and this study import is a single snapshot commit with no history to check them against. Use them to practice reasoning from code to motivation. Don't cite them as history.

1. `feat(apps): create default home page during app creation` implies app creation moved from one row to a graph of app/version/page (`server/src/modules/apps/util.service.ts:128-140`).
2. `fix(folders): scope delete by organization id` would explain why delete scopes by `organizationId` (`server/src/modules/folders/service.ts:52-58`). The natural follow-up, `fix(folders): scope rename by organization id`, is still missing (line 42).
3. `chore(server): centralize module loading in AppModuleLoader` implies dynamic module complexity grew (`server/src/modules/app/loader.ts:20-172`).
4. `perf(frontend): add bundle analyzer scripts` implies bundle size became an operational concern (`frontend/package.json:270-272`).
5. `security(folder-apps): enforce app permission before linking folder` would close the TODO risk in `server/src/modules/folder-apps/service.ts:32-50`.

## If I Owned This Codebase

1. Add org/app permission checks to `FolderAppsService.create/remove`. Effort: M. Impact: high security (`server/src/modules/folder-apps/service.ts:22-50`).
2. Convert dashboard folder flow to typed frontend contracts. Effort: M. Impact: medium maintainability (`frontend/src/HomePage/Folders.jsx:20-107`, `frontend/src/_services/folder.service.js:18-30`).
3. Split `HomePage.jsx` into dashboard state, app actions, import/export, and render sections. Effort: L. Impact: high maintainability (`frontend/src/HomePage/HomePage.jsx:61-80`, `frontend/src/HomePage/HomePage.jsx:1770-1835`).
4. Migrate React mount to `createRoot` and remove legacy route render prop. Effort: S/M. Impact: medium future-proofing (`frontend/src/index.jsx:65-66`, `frontend/src/App/App.jsx:509-517`).
5. Add contract tests for folder/create app response shapes. Effort: M. Impact: high regression protection (`server/src/modules/folders/service.ts:34-35`, `server/src/modules/apps/service.ts:92-93`).

