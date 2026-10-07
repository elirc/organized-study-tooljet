# User Stories

## Story 1: Make Folder Empty-State Text Clearer
**Difficulty:** Easy
**Estimated Time:** 1 hour
**Skills You'll Practice:** React rendering, i18n fallback text, visual QA
**The Story:** As a builder, I want clearer folder empty-state wording so that I understand no folders match my search.
**Acceptance Criteria:**
- [ ] The folder list shows clearer text when `filteredData` is empty.
- [ ] Existing folder counts still render when folders exist.
- [ ] No API code changes are made.
**Files You'll Likely Touch:** `frontend/src/HomePage/Folders.jsx` renders folder list/search (`frontend/src/HomePage/Folders.jsx:228-380`).
**High-Level Implementation Plan:**
1. In `frontend/src/HomePage/Folders.jsx`, locate the render branch after the folder list map.
2. Add or adjust the empty-state text using existing `t(...)` style from `frontend/src/HomePage/Folders.jsx:235-252`.
3. Verify search still calls `handleSearch` from `frontend/src/HomePage/Folders.jsx:72-76`.
**Tips:**
- Keep state unchanged; this is rendering only.
- Use existing `filteredData` state from `frontend/src/HomePage/Folders.jsx:45`.
- Follow existing translation fallback style in `frontend/src/HomePage/Folders.jsx:235-252`.
**What Could Go Wrong:**
- Empty state appears while loading if you ignore `isLoading`.
- Text appears for module dashboards even though `HomePage` hides `Folders` for modules (`frontend/src/HomePage/HomePage.jsx:1792-1810`).
**Stretch Goal:** Add a different message when search text is active.
**Connects To:** Story 2 because you will keep working in `Folders.jsx`.

## Story 2: Add Folder Count Tooltip
**Difficulty:** Easy
**Estimated Time:** 1.5 hours
**Skills You'll Practice:** Component props, conditional display, tooltip usage
**The Story:** As a builder, I want a tooltip on folder counts so that I know the count means apps inside the folder.
**Acceptance Criteria:**
- [ ] Folder names with counts show a tooltip explaining the count.
- [ ] Folders with zero apps still render without misleading text.
- [ ] Existing folder click behavior is unchanged.
**Files You'll Likely Touch:** `frontend/src/HomePage/Folders.jsx` folder row rendering (`frontend/src/HomePage/Folders.jsx:338-374`).
**High-Level Implementation Plan:**
1. Modify the mapped folder row in `frontend/src/HomePage/Folders.jsx`.
2. Reuse `ToolTip` already imported at `frontend/src/HomePage/Folders.jsx:7`.
3. Keep `onClick={() => handleFolderChange(folder)}` unchanged (`frontend/src/HomePage/Folders.jsx:347-349`).
**Tips:**
- The display count comes from `folder.count` (`frontend/src/HomePage/Folders.jsx:357`).
- Avoid changing API shape; backend already generates count (`server/src/entities/folder.entity.ts:57-62`).
- Use `folder.id` as a mental identity even if current code uses `index` key (`frontend/src/HomePage/Folders.jsx:338-350`).
**What Could Go Wrong:**
- Tooltip wrapper may intercept clicks if placed around the whole anchor.
- Count can be absent if backend shape changes; handle falsy values.
**Stretch Goal:** Replace `key={index}` with `key={folder.id}`.
**Connects To:** Story 3 because stable folder identity becomes useful.

## Story 3: Use Stable Keys For Folder Rows
**Difficulty:** Easy
**Estimated Time:** 1 hour
**Skills You'll Practice:** React list identity, regression thinking
**The Story:** As a builder, I want folder rows to keep stable identity so that selection and menus do not behave oddly after reorder/filter.
**Acceptance Criteria:**
- [ ] Folder list uses `folder.id` as React key.
- [ ] Search and folder selection still work.
- [ ] No backend changes are made.
**Files You'll Likely Touch:** `frontend/src/HomePage/Folders.jsx` map key (`frontend/src/HomePage/Folders.jsx:338-350`).
**High-Level Implementation Plan:**
1. Locate `filteredData.map((folder, index) => ...)`.
2. Remove unused `index` if no longer needed.
3. Set `key={folder.id}`.
**Tips:**
- Backend `Folder` has `id` generated as UUID (`server/src/entities/folder.entity.ts:20-21`).
- Keep `data-cy` based on folder name unchanged (`frontend/src/HomePage/Folders.jsx:350`).
- Test by searching and clearing search (`frontend/src/HomePage/Folders.jsx:72-76`, `frontend/src/HomePage/Folders.jsx:223-226`).
**What Could Go Wrong:**
- If a test expects index-based behavior, update the test expectation.
- Missing `id` would indicate an API response issue from `FolderAppsService.getFolders` (`server/src/modules/folder-apps/service.ts:100-105`).
**Stretch Goal:** Add a small test for stable rendering if frontend test harness is convenient.
**Connects To:** Story 4 because it prepares you to safely read folder data.

## Story 4: Show Current Folder In Dashboard Header
**Difficulty:** Medium
**Estimated Time:** 3 hours
**Skills You'll Practice:** Parent-child state, props, rendering existing data
**The Story:** As a builder, I want the dashboard header to show the current folder so that I always know what I am viewing.
**Acceptance Criteria:**
- [ ] Header shows “All apps” when no folder is selected.
- [ ] Header shows selected folder name when a folder is selected.
- [ ] Folder selection still updates apps list.
**Files You'll Likely Touch:** `frontend/src/HomePage/HomePage.jsx` owns `currentFolder` and passes it to children (`frontend/src/HomePage/HomePage.jsx:283-315`, `frontend/src/HomePage/HomePage.jsx:1797-1809`); `frontend/src/HomePage/Header` if header rendering lives there.
**High-Level Implementation Plan:**
1. Find where `HomeHeader` is rendered in `HomePage.jsx`.
2. Pass `this.state.currentFolder` or computed label to header.
3. In header component, display the label without changing data fetching.
**Tips:**
- `folderChanged` updates `currentFolder` and fetches apps (`frontend/src/HomePage/HomePage.jsx:308-311`).
- `Folders` already computes default labels (`frontend/src/HomePage/Folders.jsx:109-111`).
- Keep module/workflow wording consistent with `appType`.
**What Could Go Wrong:**
- Header can become stale if you read URL query instead of state.
- Duplicate `/home` route can confuse testing if you pick the wrong dashboard path (`frontend/src/App/App.jsx:397-410`, `frontend/src/App/App.jsx:493-506`).
**Stretch Goal:** Include folder app count in the header.
**Connects To:** Story 5 because both read existing dashboard state.

## Story 5: Add Folder Search Result Count
**Difficulty:** Medium
**Estimated Time:** 3 hours
**Skills You'll Practice:** Derived UI state, search behavior, conditional rendering
**The Story:** As a builder, I want to see how many folders match my search so that I know whether the search is narrowing correctly.
**Acceptance Criteria:**
- [ ] Search mode shows matching folder count.
- [ ] Clearing search restores original count.
- [ ] Folder selection still works after search.
**Files You'll Likely Touch:** `frontend/src/HomePage/Folders.jsx` search and render (`frontend/src/HomePage/Folders.jsx:72-76`, `frontend/src/HomePage/Folders.jsx:248-307`).
**High-Level Implementation Plan:**
1. Use `filteredData.length` in the header while `showInput` or search is active.
2. Keep `handleSearch` as the only filter owner.
3. Verify `handleClose` resets `filteredData` (`frontend/src/HomePage/Folders.jsx:223-226`).
**Tips:**
- `filteredData` starts from `folders` and updates when props change (`frontend/src/HomePage/Folders.jsx:57-60`).
- Do not fetch from backend for local search; `handleSearch` is local (`frontend/src/HomePage/Folders.jsx:72-76`).
- Keep `FolderSkeleton` behavior unchanged (`frontend/src/HomePage/Folders.jsx:334`).
**What Could Go Wrong:**
- Count flashes during loading if not gated by `isLoading`.
- Search count may mismatch if `folders` updates while search is open.
**Stretch Goal:** Preserve search text across refetch.
**Connects To:** Story 6 because it sets up new state.

## Story 6: Add Folder Rename Validation Message From Backend
**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** API errors, DTO validation, UI error handling
**The Story:** As a builder, I want rename errors to display clearly so that I can fix invalid folder names.
**Acceptance Criteria:**
- [ ] Backend rejects invalid rename payloads with useful messages.
- [ ] Frontend shows backend error in the rename modal.
- [ ] Duplicate names still show “This folder name is already taken.”
**Files You'll Likely Touch:** `frontend/src/HomePage/Folders.jsx` rename flow (`frontend/src/HomePage/Folders.jsx:172-197`); `frontend/src/_services/folder.service.js` update request (`frontend/src/_services/folder.service.js:33-44`); `server/src/modules/folders/dto/index.ts` validation (`server/src/modules/folders/dto/index.ts:45-52`); `server/src/modules/folders/service.ts` duplicate handling (`server/src/modules/folders/service.ts:37-50`).
**High-Level Implementation Plan:**
1. Review current frontend error handling in `executeEditFolder`.
2. Tighten or align `UpdateFolderDto` rules with create rules.
3. Ensure service duplicate constraint message still maps.
4. Show backend `error` in modal state.
**Tips:**
- Create DTO has stricter allowed-character validation than update DTO (`server/src/modules/folders/dto/index.ts:30-52`).
- `handleResponse` rejects `{ error, data, statusCode }` (`frontend/src/_helpers/handle-response.js:100-117`).
- Do not change folder create behavior.
**What Could Go Wrong:**
- Existing tests may depend on old update validation.
- Backend may return an array of validation messages, not a string.
**Stretch Goal:** Share create/update validation rules.
**Connects To:** Story 7 because it adds backend/frontend contract handling.

## Story 7: Add Last Refreshed Time For Folders
**Difficulty:** Medium
**Estimated Time:** 5 hours
**Skills You'll Practice:** State ownership, async lifecycle, UI refresh
**The Story:** As a builder, I want to see when folder data last refreshed so that I trust the dashboard.
**Acceptance Criteria:**
- [ ] Folder panel shows last refreshed time after successful fetch.
- [ ] Creating, deleting, or renaming a folder updates the timestamp after refetch.
- [ ] Failed fetch does not update the timestamp.
**Files You'll Likely Touch:** `frontend/src/HomePage/HomePage.jsx` fetch ownership (`frontend/src/HomePage/HomePage.jsx:283-315`); `frontend/src/HomePage/Folders.jsx` display props (`frontend/src/HomePage/Folders.jsx:20-32`, `frontend/src/HomePage/Folders.jsx:248-307`).
**High-Level Implementation Plan:**
1. Add `foldersLastRefreshedAt` to `HomePage` state.
2. Set it inside successful `folderService.getAll(...).then`.
3. Pass it to `Folders`.
4. Render a compact timestamp near folder header.
**Tips:**
- Parent owns fetch success, so timestamp belongs in `HomePage`.
- Child already receives `foldersLoading` and `folders` (`frontend/src/HomePage/HomePage.jsx:1797-1809`).
- Use existing `moment` import if appropriate (`frontend/src/HomePage/HomePage.jsx:1-3`).
**What Could Go Wrong:**
- Timestamp updates before state actually receives folders.
- Refetches triggered by search could make timestamp noisy.
**Stretch Goal:** Add “refresh now” button.
**Connects To:** Story 8 because you will add persisted metadata next.

## Story 8: Persist Folder Color
**Difficulty:** Hard
**Estimated Time:** 10 hours
**Skills You'll Practice:** Schema change, DTOs, migrations, full-stack UI
**The Story:** As a builder, I want folders to have colors so that I can organize apps visually.
**Acceptance Criteria:**
- [ ] Folder create and update accept a color.
- [ ] Color persists and returns in folder list.
- [ ] Folder row displays the color.
- [ ] Invalid color values are rejected.
**Files You'll Likely Touch:** `frontend/src/HomePage/Folders.jsx` UI (`frontend/src/HomePage/Folders.jsx:78-107`, `172-197`, `338-374`); `frontend/src/_services/folder.service.js` payloads (`frontend/src/_services/folder.service.js:18-44`); `server/src/modules/folders/dto/index.ts` validation (`server/src/modules/folders/dto/index.ts:30-52`); `server/src/modules/folders/service.ts` persistence (`server/src/modules/folders/service.ts:13-50`); `server/src/entities/folder.entity.ts` schema (`server/src/entities/folder.entity.ts:23-35`); migration folder under server migrations.
**High-Level Implementation Plan:**
1. Add nullable `color` column and migration.
2. Add DTO validation for hex or named theme token.
3. Include color in create/update service writes.
4. Add UI field to create/edit folder modal.
5. Render color swatch in folder rows.
6. Add regression test for invalid color.
**Tips:**
- Preserve unique constraint; color should not affect duplicate names (`server/src/entities/folder.entity.ts:17-18`).
- Follow existing validation style (`server/src/modules/folders/dto/index.ts:13-28`).
- Keep response casing expectation in mind (`server/src/modules/folders/service.ts:34-35`).
**What Could Go Wrong:**
- Missing migration means local dev works only with sync, not production.
- Update DTO may accept color but service may ignore it.
- Swatch can break row layout.
**Stretch Goal:** Add preset color palette.
**Connects To:** Story 9 because both are full-stack dashboard improvements.

## Story 9: Add Folder Archive
**Difficulty:** Hard
**Estimated Time:** 14 hours
**Skills You'll Practice:** Full-stack feature, filtering, soft deletion, permissions
**The Story:** As a builder, I want to archive folders so that old organization structures disappear without deleting app membership history.
**Acceptance Criteria:**
- [ ] Folder archive hides folder from default dashboard.
- [ ] Archived folders can be listed with a filter.
- [ ] Unarchive restores the folder.
- [ ] Existing delete behavior still works.
**Files You'll Likely Touch:** `server/src/entities/folder.entity.ts` add archived fields (`server/src/entities/folder.entity.ts:17-63`); `server/src/modules/folders/controller.ts` new route (`server/src/modules/folders/controller.ts:18-37`); `server/src/modules/folders/service.ts` archive logic (`server/src/modules/folders/service.ts:13-60`); `server/src/modules/folder-apps/service.ts` filter archived folders (`server/src/modules/folder-apps/service.ts:67-106`); `frontend/src/_services/folder.service.js` new calls (`frontend/src/_services/folder.service.js:4-11`); `frontend/src/HomePage/Folders.jsx` archive UI (`frontend/src/HomePage/Folders.jsx:149-197`, `360-374`).
**High-Level Implementation Plan:**
1. Add `archivedAt` nullable column and migration.
2. Add archive/unarchive endpoints with guards.
3. Filter archived folders out of `getFolders` by default.
4. Add frontend service methods.
5. Add menu actions in `FolderMenu` path used by `Folders`.
6. Add filter control to show archived folders.
**Tips:**
- Delete is hard delete scoped by organization (`server/src/modules/folders/service.ts:52-58`); archive should be softer.
- Reuse `foldersChanged` to refetch after archive (`frontend/src/HomePage/Folders.jsx:157-158`, `190-191`).
- Guard new routes like existing folder routes (`server/src/modules/folders/controller.ts:18-37`).
**What Could Go Wrong:**
- Archived folder still selected through URL query.
- Existing unique constraint blocks recreating a folder with archived name.
- End users may see archived folders if folder-app filtering is missed.
**Stretch Goal:** Add bulk archive.
**Connects To:** Story 10 because archiving opens bigger architecture questions.

## Story 10: Add Folder Permission Boundaries
**Difficulty:** Expert
**Estimated Time:** 24 hours
**Skills You'll Practice:** Authorization design, tenant safety, backend architecture, tests
**The Story:** As an organization admin, I want folder-app changes to enforce workspace and app permissions so that users cannot link unauthorized apps to folders.
**Acceptance Criteria:**
- [ ] `FolderAppsService.create` verifies folder belongs to current organization.
- [ ] It verifies the user can edit or manage the app before linking.
- [ ] `remove` enforces equivalent permission.
- [ ] `FoldersService.updateFolder` gets the same tenant scoping, because today it renames by `{ id }` only (`server/src/modules/folders/service.ts:42`). Mirror `deleteFolder` (52-58).
- [ ] Tests cover cross-organization and insufficient-permission attempts. **Check:** a test where the caller's `organizationId` differs from the folder's must fail on today's code for create, remove *and* rename, and pass after your change.
- [ ] Frontend displays meaningful errors.
**Files You'll Likely Touch:** `server/src/modules/folder-apps/controller.ts` pass user into create/remove (`server/src/modules/folder-apps/controller.ts:27-40`); `server/src/modules/folder-apps/service.ts` close TODO gaps (`server/src/modules/folder-apps/service.ts:22-50`); ability services referenced by constructor (`server/src/modules/folder-apps/service.ts:15-20`, `67-77`); `server/src/entities/folder.entity.ts` org boundary (`server/src/entities/folder.entity.ts:29-30`); `frontend/src/_services/folder.service.js` error path already uses `handleResponse` (`frontend/src/_services/folder.service.js:56-82`); tests under `server/test/services`.
**High-Level Implementation Plan:**
1. Change controller create/remove signatures to include `@User()`.
2. In service, load folder by `id` and `organizationId`.
3. Load/check app permission through existing ability service pattern from `getFolders`.
4. Throw `ForbiddenException` for unauthorized app/folder combinations.
5. Update tests for successful link, duplicate link, cross-org folder, and no app permission.
6. Confirm frontend errors are surfaced by existing `handleResponse`.
**Tips:**
- The TODO names exactly what is missing (`server/src/modules/folder-apps/service.ts:32-50`).
- `getFolders` already calls `abilityService.resourceActionsPermission` (`server/src/modules/folder-apps/service.ts:67-77`).
- Folder entity has `organizationId` (`server/src/entities/folder.entity.ts:29-30`).
- Keep duplicate-link behavior intact (`server/src/modules/folder-apps/service.ts:24-30`).
**What Could Go Wrong:**
- Ability checks may differ for apps, workflows, and modules.
- Existing frontend calls do not pass user; backend must derive user from auth.
- Tests may need realistic organization/app setup.
**Stretch Goal:** Add audit log context for folder-app link/unlink.
**Connects To:** Senior ownership because this closes a real security gap.

