# Syntax Map

## What Languages And Dialects You Are Seeing

This repo uses JavaScript/JSX in the frontend and TypeScript in the backend. You can see frontend JS/JSX from `frontend/src/index.jsx:1-13`, where React, Sentry, router helpers, services, and i18n are imported. You can see backend TypeScript from `server/src/main.ts:1-20`, where NestJS types, Express helpers, config, decorators, and app modules are imported.

The frontend is React 18 as a dependency, but the entry still imports `render` from `react-dom` and calls it directly (`frontend/src/index.jsx:1-2`, `frontend/src/index.jsx:65-66`). That means you will read modern React syntax, but also older React patterns like class components in `frontend/src/App/App.jsx:78-90` and `frontend/src/HomePage/HomePage.jsx:61-80`.

The backend is NestJS with decorators. Decorators look like `@Controller`, `@Post`, `@UseGuards`, and `@Body` in `server/src/modules/folders/controller.ts:13-23`. They attach framework behavior to classes, methods, and parameters.

## The Main Syntax Families

Imports and aliases:

```js
import { folderService, authenticationService } from '@/_services'; // named imports from an alias; frontend/src/HomePage/Folders.jsx:3
import { User } from '@modules/app/decorators/user.decorator'; // backend path alias; server/src/modules/folders/controller.ts:4
```

JSX:

```jsx
<Button
  size="medium"              // string prop
  variant="ghost"            // string prop
  iconOnly                   // boolean true prop
  ariaLabel="Create new folder"
  onClick={() => setShowForm(true)} // inline arrow callback
/>                            // frontend/src/HomePage/Folders.jsx:258-275
```

Hooks:

```jsx
const [showForm, setShowForm] = useState(false); // array destructuring from a hook; frontend/src/HomePage/Folders.jsx:35
useEffect(() => { setFilteredData(folders); }, [folders]); // effect reruns when folders changes; frontend/src/HomePage/Folders.jsx:57-60
```

Class components:

```jsx
class HomePageComponent extends React.Component { // class-based React component; frontend/src/HomePage/HomePage.jsx:61-62
  constructor(props) {
    super(props);                                  // required before using this
    this.state = { isLoading: true };              // class component state object; lines 63-80
  }
}
```

Promises:

```js
folderService.create(newName, appType)
  .then((data) => { foldersChanged(); }) // success path
  .catch((error) => { handleHttpErrorMessages(error, 'folder'); }); // failure path
// frontend/src/HomePage/Folders.jsx:86-105
```

Async/await:

```ts
async create(@User() user, @Body() createFolderDto: CreateFolderDto) {
  return await this.foldersService.createFolder(user, createFolderDto);
} // server/src/modules/folders/controller.ts:21-23
```

Decorators:

```ts
@UseGuards(JwtAuthGuard, FeatureAbilityGuard) // run guards before method
@Post()                                      // HTTP POST route
async create(...) { ... }                    // server/src/modules/folders/controller.ts:18-23
```

TypeORM entities:

```ts
@Entity({ name: 'folders' }) // database table
@Unique(DataBaseConstraints.FOLDER_NAME_UNIQUE, ['name', 'organizationId', 'type']) // DB rule
export class Folder { ... } // server/src/entities/folder.entity.ts:17-19
```

Zustand store slices:

```js
export const createAppSlice = (set, get) => ({
  ...initialState,
  setApp: (app, moduleId = 'canvas') =>
    set((state) => { state.appStore.modules[moduleId].app = app; }, false, 'setApp'),
}); // frontend/src/AppBuilder/_stores/slices/appSlice.js:61-88
```

## Mental Translation Table

`const x = ...`: a variable that will not be reassigned. Example: `const AppWithProfiler = Sentry.withProfiler(App)` wraps the app for monitoring (`frontend/src/index.jsx:13`).

`let x = ...`: a variable that may be reassigned. Example: `let toastOptions = { ... }` is later replaced for dark mode (`frontend/src/App/App.jsx:199-215`).

`...props`: spread syntax, copying properties into another object or component. Example: `<WrappedComponent {...props} params={params} ... />` forwards original props plus router props (`frontend/src/_hoc/withRouter.jsx:16`).

`?.`: optional chaining, safely reading a property that might be missing. Example: `config?.SUB_PATH` reads only if config exists (`frontend/src/index.jsx:22`).

`??`: nullish fallback, use the right side only if left is `null` or `undefined`. Example: `this.props.useIndentedBlock ?? false` appears in JSON tree UI (`frontend/src/_ui/JSONTreeViewer/JSONTreeViewer.jsx:260`).

`condition ? a : b`: ternary expression. Example: folder label chooses workflows, modules, or apps in `frontend/src/HomePage/Folders.jsx:63-66`.

`async function`: returns a promise and allows `await`. Example: `bootstrap` starts the Nest server (`server/src/main.ts:37-143`).

`Promise.then`: older promise style used heavily in frontend services and components. Example: `folderService.getAll(...).then(...)` updates dashboard folders (`frontend/src/HomePage/HomePage.jsx:290-301`).

