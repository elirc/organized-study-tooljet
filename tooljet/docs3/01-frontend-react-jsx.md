# Frontend React And JSX Syntax

## Imports

Look at `frontend/src/HomePage/Folders.jsx:1-18`:

```jsx
import React, { useState, useEffect, useContext } from 'react'; // default import React + named hook imports
import cx from 'classnames';                                    // default import named locally as cx
import { folderService, authenticationService } from '@/_services'; // named imports from project alias
import { useNavigate, useLocation } from 'react-router-dom';    // router hooks
```

Syntax notes:

- `React` is the default export from the package.
- `{ useState, useEffect, useContext }` are named exports.
- `@/` is an alias for `frontend/src`, so `@/_services` points into `frontend/src/_services`.
- `cx` is just a local name; the package is `classnames`.

## Function Components And Props

`Folders` is a function component at `frontend/src/HomePage/Folders.jsx:20-32`:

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
```

Syntax notes:

- `export const Folders = ...` makes this component available to other files.
- `function Folders(...)` gives the function a readable name for stack traces.
- The parameter is destructured. Instead of writing `props.folders`, the function pulls out `folders` directly.
- Callback props like `folderChanged` and `foldersChanged` are functions passed by the parent. The parent passes them in `frontend/src/HomePage/HomePage.jsx:1797-1809`.

Parent call site:

```jsx
<Folders
  foldersLoading={this.state.foldersLoading} // expression prop from class state
  folders={this.state.folders}               // array/object data prop
  currentFolder={currentFolder}              // local render variable
  folderChanged={this.folderChanged}         // method reference
  foldersChanged={this.foldersChanged}       // method reference
  appType={this.props.appType}               // prop passed through
/> // frontend/src/HomePage/HomePage.jsx:1797-1809
```

## useState

`useState` appears in `frontend/src/HomePage/Folders.jsx:33-46`:

```jsx
const [showForm, setShowForm] = useState(false);
const [newFolderName, setNewFolderName] = useState('');
const [errorText, setErrorText] = useState('');
```

Syntax notes:

- `useState(false)` returns a pair: current value and setter function.
- `[showForm, setShowForm]` is array destructuring.
- Naming convention: `showForm` is the value; `setShowForm` updates it.
- Calling `setShowForm(true)` schedules React to rerender with the new value.

Real usage:

```jsx
onClick={() => {
  setNewFolderName(''); // reset input
  setShowForm(true);    // open modal
}} // frontend/src/HomePage/Folders.jsx:263-271
```

## useEffect

`useEffect` synchronizes local state when props change:

```jsx
useEffect(() => {
  setFilteredData(folders);
}, [folders]); // frontend/src/HomePage/Folders.jsx:57-60
```

Syntax notes:

- First argument is a function React runs after render.
- Second argument is a dependency array.
- `[folders]` means “rerun when `folders` changes.”
- This keeps `filteredData` aligned with parent-provided folder data.

Another effect:

```jsx
useEffect(() => {
  const noFolder = !currentFolder || _.isEmpty(currentFolder);
  const label = noFolder
    ? `All ${appType === 'workflow' ? 'workflows' : appType === 'module' ? 'modules' : 'apps'}`
    : currentFolder.name;

  updateSidebarNAV(label);
  setActiveFolder(currentFolder || {});
}, [appType, currentFolder, location.pathname]); // frontend/src/HomePage/Folders.jsx:62-70
```

Syntax notes:

- `!currentFolder` checks absence.
- `_.isEmpty(currentFolder)` comes from Lodash.
- Nested ternary chooses the label.
- The dependency array includes `appType`, `currentFolder`, and `location.pathname`.

## JSX Conditional Rendering

In JSX, `{condition && <Thing />}` means “render `<Thing />` only when condition is truthy.”

```jsx
{canCreateFolder && (
  <>
    <Button ... />
    <Button ... />
  </>
)} // frontend/src/HomePage/Folders.jsx:256-294
```

Syntax notes:

- `&&` is JavaScript logical AND.
- `<>...</>` is a React Fragment: it groups multiple elements without adding a DOM node.
- This code renders create/search buttons only when the user can create folders.

Ternary rendering:

```jsx
{!showInput ? (
  <>folder header buttons</>
) : (
  <SearchBox ... />
)} // frontend/src/HomePage/Folders.jsx:249-307
```

Syntax notes:

- `condition ? A : B` chooses one of two branches.
- Use ternaries when you need an either/or UI.
- Use `&&` when you only need optional UI.

## Event Handlers

Event handlers use functions. If you call the function immediately, it runs during render, which is wrong.

Correct:

```jsx
onClick={() => handleFolderChange(folder)} // frontend/src/HomePage/Folders.jsx:347-349
```

Why:

- `() => ...` creates a function React can call later.
- `handleFolderChange(folder)` inside that function receives the current folder row.

Stopping propagation:

```jsx
onClick={(e) => {
  e.stopPropagation(); // Stop the click event from bubbling up to the <a> tag
}} // frontend/src/HomePage/Folders.jsx:360-364
```

This prevents clicking the folder menu from also selecting the folder row.

## Class Component Syntax

`HomePageComponent` is class-based:

```jsx
class HomePageComponent extends React.Component {
  constructor(props) {
    super(props);
    this.fileInput = React.createRef();
    this.state = {
      currentUser: {
        id: currentSession?.current_user?.id,
        organization_id: currentSession?.current_organization_id,
      },
      isLoading: true,
    };
  }
} // frontend/src/HomePage/HomePage.jsx:61-80
```

Syntax notes:

- `extends React.Component` means this class is a React component.
- `constructor(props)` runs when the component is created.
- `super(props)` calls React’s parent constructor.
- `this.state = { ... }` initializes state.
- `currentSession?.current_user?.id` uses optional chaining so missing session data does not crash.

Class methods as arrow properties:

```jsx
fetchFolders = (searchKey) => {
  this.setState({ foldersLoading: true });
  folderService.getAll(appSearchKey, this.props.appType).then((data) => {
    this.setState({ folders: data.folders, foldersLoading: false });
  });
}; // frontend/src/HomePage/HomePage.jsx:283-302
```

Syntax notes:

- `fetchFolders = (...) => {}` preserves `this`.
- `this.setState(...)` updates class state.
- `.then((data) => { ... })` handles promise success.

## Router Syntax

Top-level routing is in `frontend/src/App/App.jsx:258-518`.

```jsx
<Route
  exact
  path="/:workspaceId/apps/:slug/:pageHandle?/*"
  element={
    <AppsRoute componentType="editor" darkMode={darkMode}>
      <AppLoader switchDarkMode={this.switchDarkMode} darkMode={darkMode} />
    </AppsRoute>
  }
/> // frontend/src/App/App.jsx:264-271
```

Syntax notes:

- `:workspaceId` and `:slug` are URL parameters.
- `:pageHandle?` is optional.
- `/*` means nested path segments can follow.
- `element={...}` is React Router v6 style.
- `AppsRoute` wraps `AppLoader`, so the route checks app access before loading the builder.

## Higher-Order Component Syntax

`withRouter` wraps a class component so it can receive router data from hooks:

```jsx
export const withRouter = (WrappedComponent) => (props) => {
  const params = useParams();
  const location = useLocation();
  const navigate = useNavigate();

  return <WrappedComponent {...props} params={params} location={location} navigate={navigate} />;
}; // frontend/src/_hoc/withRouter.jsx:5-17
```

Syntax notes:

- `(WrappedComponent) => (props) => { ... }` is a function that returns another function.
- Hooks can only run in function components, not class components.
- `{...props}` forwards existing props.
- `params`, `location`, and `navigate` are injected as extra props.

