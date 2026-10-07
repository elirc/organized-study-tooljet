# Technology Best Practices In This Codebase

This file is a guided tour of the main technologies used in ToolJet and examples of them being used well. Read it with the source files open. The goal is not to memorize every library; the goal is to recognize good patterns when you see them and copy those patterns when you make changes.

## React

React is the main frontend UI technology. A good React example is the `Folders` component because it shows a focused function component with destructured props, local UI state, effects, routing hooks, context, and service calls (`frontend/src/HomePage/Folders.jsx:20-107`).

```jsx
export const Folders = function Folders({
  folders,
  foldersLoading,
  currentFolder,
  folderChanged,
  foldersChanged,
  canCreateFolder,
  canUpdateFolder,
  canDeleteFolder,
  canCreateApp,
  darkMode,
  appType,
}) {
  const [showForm, setShowForm] = useState(false);
  const [newFolderName, setNewFolderName] = useState('');
  const [filteredData, setFilteredData] = useState(folders);
  const navigate = useNavigate();
  const location = useLocation();
}
```

Why this is good practice:

- The component receives its external data through props instead of fetching everything itself.
- Local state is used for local UI concerns: modal visibility, form text, loading status, selected folder, and filtered rows.
- The named function `function Folders` gives clearer stack traces than an anonymous arrow component.
- Router concerns use `useNavigate` and `useLocation` instead of manually reading and writing `window.location`.

One important pattern is syncing derived local state when parent props change:

```jsx
useEffect(() => {
  setFilteredData(folders);
}, [folders]);
```

That pattern matters because the parent dashboard owns the source list, while this component owns the temporary filtered view. When the parent refetches folders, the filtered view resets from the new source data (`frontend/src/HomePage/Folders.jsx:57-60`).

## JavaScript

The frontend uses modern JavaScript for event handlers, promise chains, optional chaining, string cleanup, and request helpers.

The `saveFolder` flow is a useful example (`frontend/src/HomePage/Folders.jsx:78-107`):

```jsx
function saveFolder() {
  const newName = newFolderName?.trim().replace(/\s+/g, ' ');
  if (!newName) {
    setErrorText("Folder name can't be empty");
    return;
  }

  folderService
    .create(newName, appType)
    .then((data) => {
      toast.success('Folder created.');
      setShowForm(false);
      setNewFolderName('');
      handleFolderChange({});
      foldersChanged();
    })
    .catch((error) => {
      handleHttpErrorMessages(error, 'folder');
    });
}
```

Why this is good practice:

- Input is normalized before it leaves the component.
- The empty-name guard returns early, which keeps the success path easier to read.
- The service layer owns the HTTP call; the component owns user feedback and UI refresh.
- `foldersChanged()` asks the parent to refetch instead of guessing how to mutate the parent's folder list.

When you write similar JavaScript, keep the same separation: clean input near the form, send requests through a service helper, show user feedback in the component, and refresh through the owner of the data.

## Frontend Service Helpers

The folder service is a compact example of frontend API organization (`frontend/src/_services/folder.service.js:1-70`).

```js
export const folderService = {
  create,
  deleteFolder,
  getAll,
  addToFolder,
  removeAppFromFolder,
  updateFolder,
};

function create(name, type) {
  const body = { name, type };
  const requestOptions = {
    method: 'POST',
    headers: authHeader(),
    credentials: 'include',
    body: JSON.stringify(body),
  };

  return fetch(`${config.apiUrl}/folders`, requestOptions).then(handleResponse);
}
```

Why this is good practice:

- API details are centralized in one service object.
- Every request uses `authHeader()` and `credentials: 'include'`, which keeps authentication behavior consistent.
- Every request passes through `handleResponse`, so components do not each invent their own response parsing.
- Payload construction is explicit and close to the endpoint call.

This pattern is especially useful for learning because it gives you a predictable place to look: if a component calls the backend, search for a service helper first.

## TypeScript

The backend uses TypeScript to make service and DTO boundaries clearer. A strong example is the folder service method signature and transaction callback (`server/src/modules/folders/service.ts:12-35`).

```ts
async createFolder(user, createFolderDto: CreateFolderDto) {
  const folderName = createFolderDto.name;
  const type = createFolderDto.type;

  return await dbTransactionWrap(async (manager: EntityManager) => {
    const folder = await catchDbException(async () => {
      return await manager.save(
        manager.create(Folder, {
          name: folderName,
          organizationId: user?.organizationId,
          type,
        })
      );
    });

    return decamelizeKeys(folder);
  });
}
```

Why this is good practice:

- `CreateFolderDto` documents the expected request body shape.
- `EntityManager` documents that the callback receives a TypeORM manager.
- The service extracts named values from the DTO before persistence, which makes the write intent clear.
- The response is converted with `decamelizeKeys`, keeping API response shape consistent with the frontend's expectations.

Another helpful TypeScript example is an explicit return type on delete:

```ts
async deleteFolder(user, id): Promise<DeleteResult> {
  return dbTransactionWrap(async (manager: EntityManager) => {
    const folder = await manager.findOneOrFail(Folder, {
      where: { id, organizationId: user.organizationId },
    });
    return manager.delete(Folder, { id: folder.id, organizationId: user.organizationId });
  });
}
```

The important best practice here is tenant safety: delete first checks the folder belongs to the user's organization, then deletes with both `id` and `organizationId` (`server/src/modules/folders/service.ts:52-58`).

Contrast it with the method just above it in the same file. `updateFolder` runs `manager.update(Folder, { id: folderId }, { name: folderName })` (`server/src/modules/folders/service.ts:42`) with **no** `organizationId` in the criteria, and the folder ability rule grants `UPDATE_FOLDER` without conditions. Learn the pattern from `deleteFolder`, not from its neighbor. "Every write's `where` includes the tenant key" is a rule you can check mechanically in review.

**Check:** rewrite line 42 so a rename in another workspace changes zero rows, and say what the method should return or throw when `affected === 0`.

## NestJS

NestJS is the backend framework. The folder controller is a good example of a thin controller (`server/src/modules/folders/controller.ts:13-37`).

```ts
@InitModule(MODULES.FOLDER)
@Controller('folders')
export class FoldersController implements IFoldersController {
  constructor(protected foldersService: FoldersService) {}

  @InitFeature(FEATURE_KEY.CREATE_FOLDER)
  @UseGuards(JwtAuthGuard, FeatureAbilityGuard)
  @Post()
  async create(@User() user, @Body() createFolderDto: CreateFolderDto) {
    return await this.foldersService.createFolder(user, createFolderDto);
  }
}
```

Why this is good practice:

- The controller names the route with `@Controller('folders')`.
- Guards are visible at the route method, so authentication and feature authorization are not hidden.
- `@User()` and `@Body()` show exactly where input comes from.
- The controller delegates to `FoldersService` instead of doing database work inline.

When adding routes, keep controllers boring. Boring controllers are easier to test, review, and secure because the real business behavior lives in services.

## DTOs And Validation

DTO classes define and validate incoming request data. `CreateFolderDto` is a good example because it combines type expectations, input sanitation, custom validation, and friendly error messages (`server/src/modules/folders/dto/index.ts:30-43`).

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

Why this is good practice:

- Validation happens at the boundary before service logic runs.
- The transform sanitizes and trims the name before persistence.
- The custom validator makes the allowed-character rule reusable.
- Error messages are written for a user or builder, not only for a developer.

The companion custom validator is also worth studying:

```ts
@ValidatorConstraint({ name: 'AllowedCharactersValidator', async: false })
class AllowedCharactersValidator implements ValidatorConstraintInterface {
  private errorMsg: string;

  validate(value: string) {
    if (value.match(/^[a-zA-Z0-9 -]+$/) === null) {
      this.errorMsg = 'Special characters are not accepted.';
      return false;
    }
    return true;
  }
}
```

This is well-structured because the low-level rule is not mixed into the controller or service (`server/src/modules/folders/dto/index.ts:13-28`).

## TypeORM

TypeORM maps classes to database tables. The `Folder` entity is important because it encodes database naming, uniqueness, timestamps, relationships, and derived count behavior (`server/src/entities/folder.entity.ts:17-55`).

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

  @CreateDateColumn({ default: () => 'now()', name: 'created_at' })
  createdAt: Date;
}
```

Why this is good practice:

- `@Entity({ name: 'folders' })` makes the table name explicit.
- The unique constraint protects the business rule in the database, not just the UI.
- `organizationId` maps clean TypeScript naming to the database column `organization_id`.
- Timestamp columns are declared in the entity, making lifecycle fields visible to readers.

Transactions are handled through a helper:

```ts
return await dbTransactionWrap(async (manager: EntityManager) => {
  return await manager.save(manager.create(Folder, { name, organizationId, type }));
});
```

The best practice is that the service writes through the transaction manager, not through a random repository call outside the transaction (`server/src/modules/folders/service.ts:16-35`).

## Zustand

ToolJet also uses Zustand for frontend state in the app builder. The app slice shows a common pattern: define initial state, then define named actions that update one specific part of the store (`frontend/src/AppBuilder/_stores/slices/appSlice.js:10-88`).

```js
const initialState = {
  isSaving: false,
  appStore: {
    modules: {
      canvas: {
        canvasHeight: null,
        app: {},
        isViewer: false,
      },
    },
  },
};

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

Why this is good practice:

- Initial state is grouped before actions.
- Actions have names like `setApp`, `setIsViewer`, and `setCanvasHeight`, which makes intent searchable.
- `moduleId = 'canvas'` gives a safe default while still supporting module-specific state.
- The third argument to `set`, such as `'setApp'`, helps with debugging store actions.

## How To Copy These Patterns

When adding a feature, use this checklist:

1. React: keep the component responsible for user interaction and visible state.
2. JavaScript service helper: centralize the endpoint, auth header, credentials, body, and response handling.
3. NestJS controller: keep it thin, guarded, and explicit about input sources.
4. DTO: validate and sanitize request input before it reaches service logic.
5. Service: own business rules, tenant scoping, transactions, and response shape.
6. TypeORM entity or migration: enforce important data rules in the database.
7. State store: use named actions and clear ownership for shared builder state.

The big idea: each technology has a job. Good code keeps those jobs separate enough that a future reader can trace the feature without guessing.
