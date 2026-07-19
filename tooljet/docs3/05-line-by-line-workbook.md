# Line-By-Line Workbook

Use this file as practice. Read the code block, explain each syntax feature out loud, then self-grade.

## Exercise 1: Create Folder UI

Source: `frontend/src/HomePage/Folders.jsx:78-107`.

```jsx
function saveFolder() {
  const newName = newFolderName?.trim().replace(/\s+/g, ' ');
  if (!newName) {
    setErrorText("Folder name can't be empty");
    return;
  }
  if (!errorText) {
    setCreationStatus(true);
    folderService
      .create(newName, appType)
      .then((data) => {
        toast.success('Folder created.');
        setCreationStatus(false);
        setShowForm(false);
        setNewFolderName('');
        handleFolderChange({});
        foldersChanged();
      })
      .catch((error) => {
        handleHttpErrorMessages(error, 'folder');
        setCreationStatus(false);
      });
  }
}
```

Questions:

1. What does `?.` prevent?
2. What does `/\s+/g` match?
3. Why does `return` stop the function?
4. What is the type of `.create(newName, appType)` result?
5. What state is cleared on success and failure?

How to self-grade: a strong answer says optional chaining prevents calling `trim` on null/undefined; regex matches one or more whitespace characters globally; `return` exits before API call; `folderService.create` returns a promise from `fetch(...).then(handleResponse)` (`frontend/src/_services/folder.service.js:18-30`); `setCreationStatus(false)` runs in both `.then` and `.catch`.

## Exercise 2: HTTP Request Body

Source: `frontend/src/_services/folder.service.js:18-30`.

```js
function create(name, type) {
  const body = {
    name,
    type,
  };

  const requestOptions = {
    method: 'POST',
    headers: authHeader(),
    credentials: 'include',
    body: JSON.stringify(body),
  };
  return fetch(`${config.apiUrl}/folders`, requestOptions).then(handleResponse);
}
```

Questions:

1. What is object shorthand?
2. Why use `JSON.stringify`?
3. What does `credentials: 'include'` imply?
4. What is a template string?
5. Why does the function return the promise?

How to self-grade: strong answers identify `{ name, type }` shorthand, JSON body serialization, cookie inclusion, `${config.apiUrl}` interpolation, and promise return so callers can chain `.then/.catch`.

## Exercise 3: Nest Controller Method

Source: `server/src/modules/folders/controller.ts:18-23`.

```ts
@InitFeature(FEATURE_KEY.CREATE_FOLDER)
@UseGuards(JwtAuthGuard, FeatureAbilityGuard)
@Post()
async create(@User() user, @Body() createFolderDto: CreateFolderDto) {
  return await this.foldersService.createFolder(user, createFolderDto);
}
```

Questions:

1. Which lines are decorators?
2. Which decorators attach route behavior?
3. Which decorator extracts the user?
4. Which decorator extracts the body?
5. What does `CreateFolderDto` do here?

How to self-grade: strong answers identify `@Post` as route behavior, `@UseGuards` as guard behavior, `@User()` as custom user extraction, `@Body()` as request body extraction, and `CreateFolderDto` as the typed/validated body class whose rules are in `server/src/modules/folders/dto/index.ts:30-43`.

## Exercise 4: DTO Validation

Source: `server/src/modules/folders/dto/index.ts:30-43`.

```ts
export class CreateFolderDto {
  @IsString()
  @IsNotEmpty({ message: "Folder name can't be empty" })
  @Transform(({ value }) => {
    const newValue = sanitizeInput(value);
    return newValue.trim();
  })
  @Validate(AllowedCharactersValidator)
  @MaxLength(50, { message: 'Maximum length has been reached.' })
  name: string;

  @IsString()
  type: string;
}
```

Questions:

1. Which decorators validate type?
2. Which decorator changes the value?
3. What does `({ value })` mean?
4. What does `name: string` mean?
5. Why is backend validation still needed if frontend validates?

How to self-grade: strong answers cite `@IsString`, `@Transform`, object destructuring of the transform argument, TypeScript property type syntax, and the fact that clients can bypass frontend code.

## Exercise 5: TypeORM Entity

Source: `server/src/entities/folder.entity.ts:17-30`.

```ts
@Entity({ name: 'folders' })
@Unique(DataBaseConstraints.FOLDER_NAME_UNIQUE, ['name', 'organizationId', 'type'])
export class Folder {
  @PrimaryGeneratedColumn('uuid')
  id: string;

  @Column()
  type: string;

  @Column()
  name: string;

  @Column({ name: 'organization_id' })
  organizationId: string;
}
```

Questions:

1. What table does this class map to?
2. What database rule prevents duplicates?
3. Which field is the primary key?
4. Why is `organizationId` mapped to `organization_id`?
5. How does this entity connect to `FoldersService.createFolder`?

How to self-grade: strong answers cite table `folders`, unique fields `name/organizationId/type`, UUID primary key, camelCase-to-snake_case column mapping, and `manager.create(Folder, ...)` in `server/src/modules/folders/service.ts:18-26`.

## Exercise 6: Transaction Wrapper

Source: `server/src/helpers/database.helper.ts:19-29`.

```ts
export async function dbTransactionWrap(operation: (...args) => any, manager?: EntityManager): Promise<any> {
  if (manager) {
    return await operation(manager);
  } else {
    const connection = await getConnectionInstance();
    const manager = connection.manager;
    return await manager.transaction(async (manager) => {
      return await operation(manager);
    });
  }
}
```

Questions:

1. What does `manager?: EntityManager` mean?
2. What kind of value is `operation`?
3. Why reuse an existing manager?
4. What does `manager.transaction(async (manager) => ...)` do?
5. Why does service code pass a callback?

How to self-grade: strong answers identify optional parameter syntax, function type syntax, nested transaction reuse, TypeORM transaction callback, and the service callback pattern used in `server/src/modules/folders/service.ts:16-35`.

## Exercise 7: Zustand Slice

Source: `frontend/src/AppBuilder/_stores/slices/appSlice.js:61-88`.

```js
export const createAppSlice = (set, get) => ({
  ...initialState,
  setApp: (app, moduleId = 'canvas') =>
    set(
      (state) => {
        state.appStore.modules[moduleId].app = app;
      },
      false,
      'setApp'
    ),
});
```

Questions:

1. Why are there parentheses around the returned object?
2. What does `...initialState` do?
3. What does `moduleId = 'canvas'` mean?
4. What does bracket notation `[moduleId]` do?
5. Why can this code assign to `state.appStore...`?

How to self-grade: strong answers mention arrow-function object returns, object spread, default parameter syntax, dynamic property lookup, and Immer being applied in the store at `frontend/src/AppBuilder/_stores/store.js:35-72`.

## Exercise 8: Route Syntax

Source: `frontend/src/App/App.jsx:264-271`.

```jsx
<Route
  exact
  path="/:workspaceId/apps/:slug/:pageHandle?/*"
  element={
    <AppsRoute componentType="editor" darkMode={darkMode}>
      <AppLoader switchDarkMode={this.switchDarkMode} darkMode={darkMode} />
    </AppsRoute>
  }
/>
```

Questions:

1. What are `:workspaceId` and `:slug`?
2. What does `?` mean after `:pageHandle`?
3. What does `/*` allow?
4. Which component wraps `AppLoader`?
5. Which props are passed to `AppLoader`?

How to self-grade: strong answers identify router params, optional param syntax, wildcard nested paths, `AppsRoute` wrapper, and `switchDarkMode/darkMode` props.

