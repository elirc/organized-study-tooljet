# Database, TypeORM, And State Syntax

## TypeORM Entity Syntax

`Folder` entity:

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
} // server/src/entities/folder.entity.ts:17-30
```

Syntax notes:

- `@Entity({ name: 'folders' })` maps the class to the `folders` table.
- `@Unique(...)` creates a uniqueness rule.
- `@PrimaryGeneratedColumn('uuid')` creates a UUID primary key.
- `id: string` is a TypeScript property.
- `@Column({ name: 'organization_id' })` maps TS property `organizationId` to DB column `organization_id`.

Relationships:

```ts
@OneToMany(() => FolderApp, (folderApp) => folderApp.folder, { eager: true })
folderApps: FolderApp[];

@ManyToMany((type) => App)
@JoinTable({
  name: 'folder_apps',
  joinColumn: { name: 'folder_id' },
  inverseJoinColumn: { name: 'app_id' },
})
apps: App[]; // server/src/entities/folder.entity.ts:38-51
```

Syntax notes:

- `() => FolderApp` is a callback so TypeORM can resolve the class lazily.
- `(folderApp) => folderApp.folder` tells TypeORM the inverse side.
- `{ eager: true }` loads relation data automatically.
- `@JoinTable` configures the many-to-many join table.

Lifecycle hook:

```ts
@AfterLoad()
generateCount(): void {
  if (this.folderApps) {
    this.count = this.folderApps?.length || 0;
  }
} // server/src/entities/folder.entity.ts:57-62
```

Syntax notes:

- `@AfterLoad()` runs after TypeORM loads the entity.
- `generateCount(): void` means the method returns nothing.
- `this.folderApps?.length || 0` safely gets length or falls back to zero.

## Transaction Helper Syntax

```ts
let CONNECTION_INSTANCE: DataSource;

export function setConnectionInstance(dataSource: DataSource) {
  const logger = createLogger('setConnectionInstance');
  logger.log('Database connection initialized');
  CONNECTION_INSTANCE = dataSource;
}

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
} // server/src/helpers/database.helper.ts:5-29
```

Syntax notes:

- `let CONNECTION_INSTANCE` is module-level mutable state.
- `dataSource: DataSource` types the function parameter.
- `manager?: EntityManager` means `manager` is optional.
- `operation: (...args) => any` means operation is a function accepting any args.
- If a manager already exists, the helper reuses it.
- If no manager exists, it opens a transaction through `connection.manager.transaction`.

Why this matters in service code:

```ts
return await dbTransactionWrap(async (manager: EntityManager) => {
  return await manager.save(manager.create(Folder, { name: folderName, organizationId: user?.organizationId, type }));
}); // server/src/modules/folders/service.ts:16-35
```

The syntax means: “Run this callback with an EntityManager, inside a transaction unless one was already provided.”

## TypeORM Create And Save

```ts
manager.create(Folder, {
  name: folderName,
  createdAt: new Date(),
  updatedAt: new Date(),
  organizationId: user?.organizationId,
  type,
}) // server/src/modules/folders/service.ts:18-26
```

Syntax notes:

- `manager.create(Folder, object)` creates an entity instance.
- `Folder` is the entity class.
- The object keys map to entity properties.
- `type` is shorthand for `type: type`.

```ts
return await manager.save(manager.create(Folder, { ... }));
```

Syntax notes:

- `manager.save(...)` writes the entity to the database.
- `await` waits for the database operation to complete.

## Zustand Store Syntax

Store creation utility:

```js
export const create = (fn) => {
  if (fn === undefined) return create;
  const store = _create(fn);
  const initialState = store.getState();
  resetters.push(() => {
    store.setState(initialState, true);
  });
  return store;
}; // frontend/src/_stores/utils.js:15-23
```

Syntax notes:

- `fn` is a function that defines the store.
- `_create(fn)` calls Zustand’s real create function.
- `store.getState()` captures the initial state.
- `resetters.push(() => { ... })` stores a reset function for later.
- `store.setState(initialState, true)` resets the whole store.

App-builder store composition:

```js
export default create(
  zustandDevTools(
    immer((...state) => ({
      ...createUserSlice(...state),
      ...createOrganizationSlice(...state),
      ...createAppSlice(...state),
      ...createDataQuerySlice(...state),
      ...createEventsSlice(...state),
    })),
    { name: 'App Builder Store', anonymousActionType: 'unknown' }
  )
); // frontend/src/AppBuilder/_stores/store.js:35-72
```

Syntax notes:

- `export default` exports one main value from the file.
- `create(...)` creates the Zustand store.
- `zustandDevTools(...)` wraps the store creator.
- `immer(...)` allows mutation-style updates.
- `(...state)` rest parameter collects all arguments passed by Zustand.
- `...createAppSlice(...state)` spreads slice properties into the store object.

## Slice Syntax

```js
const initialState = {
  isSaving: false,
  globalSettings: {
    theme: baseTheme,
  },
  appStore: {
    modules: {
      canvas: {
        canvasHeight: null,
        app: {},
        isViewer: false,
      },
    },
  },
}; // frontend/src/AppBuilder/_stores/slices/appSlice.js:12-37
```

Syntax notes:

- This is a nested object.
- `null` means intentionally empty.
- `{}` is an empty object.
- This shape tells you how later code can safely access `state.appStore.modules.canvas.app`.

Slice actions:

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
}); // frontend/src/AppBuilder/_stores/slices/appSlice.js:61-88
```

Syntax notes:

- `(set, get) => ({ ... })` returns an object.
- Parentheses around `{ ... }` are required so JavaScript treats it as an object literal, not a function body.
- `moduleId = 'canvas'` is a default parameter.
- `state.appStore.modules[moduleId]` uses bracket notation for dynamic keys.
- Because the store uses Immer, assignment syntax is allowed inside `set`.

## Selector Syntax

```js
const { updateIsTJDarkMode, isTJDarkMode } = useStore(
  (state) => ({
    updateIsTJDarkMode: state.updateIsTJDarkMode,
    isTJDarkMode: state.isTJDarkMode,
  }),
  shallow
); // frontend/src/App/App.jsx:56-63
```

Syntax notes:

- `useStore(selector, shallow)` subscribes to part of the Zustand store.
- The selector function receives full `state`.
- It returns only the fields this component needs.
- `shallow` helps avoid rerenders when selected values are shallow-equal.

