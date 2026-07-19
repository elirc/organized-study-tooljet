# Services, Promises, And HTTP Syntax

## Service Object Syntax

`folderService` exports an object of functions:

```js
export const folderService = {
  create,
  deleteFolder,
  getAll,
  addToFolder,
  removeAppFromFolder,
  updateFolder,
}; // frontend/src/_services/folder.service.js:4-11
```

Syntax notes:

- This is object shorthand. `create` means `create: create`.
- Other files import `folderService` and call `folderService.create(...)`.
- The function definitions appear later in the same file (`frontend/src/_services/folder.service.js:13-82`).

## Building A GET Request

```js
function getAll(searchKey = '', type = 'front-end') {
  const requestOptions = { method: 'GET', headers: authHeader(), credentials: 'include' };
  return fetch(`${config.apiUrl}/folder-apps?searchKey=${searchKey}&type=${type}`, requestOptions).then(handleResponse);
} // frontend/src/_services/folder.service.js:13-16
```

Syntax notes:

- `searchKey = ''` is a default parameter.
- `type = 'front-end'` is another default.
- `const requestOptions = { ... }` creates an object literal.
- Template strings use backticks and `${...}` interpolation.
- `fetch(...).then(handleResponse)` passes the response to a shared parser.

## Building A POST Request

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
} // frontend/src/_services/folder.service.js:18-30
```

Syntax notes:

- `const body = { name, type }` is shorthand for `{ name: name, type: type }`.
- `JSON.stringify(body)` turns a JS object into a JSON string for HTTP.
- `credentials: 'include'` allows cookies to travel with the request.
- `headers: authHeader()` adds JSON content type, workspace id, and possibly PAT token (`frontend/src/_helpers/auth-header.js:5-38`).

## Auth Header Syntax

```js
export function authHeader(isMultipartData = false, current_organization_id) {
  let session = authenticationService.currentSessionValue;
  const wid = current_organization_id || session?.current_organization_id;

  const headers = {
    ...(!isMultipartData && {
      'Content-Type': 'application/json',
    }),
    ...(wid && {
      'tj-workspace-id': wid,
    }),
  };

  return headers;
} // frontend/src/_helpers/auth-header.js:5-38
```

Syntax notes:

- `let session` can be reassigned later.
- `current_organization_id || session?.current_organization_id` chooses the explicit organization id first, then session value.
- `...(...)` inside an object is object spread.
- `!isMultipartData && { 'Content-Type': 'application/json' }` returns the object only when not multipart.
- This conditional spread pattern is common in modern JS.

Expanded mentally:

```js
const headers = {};
if (!isMultipartData) headers['Content-Type'] = 'application/json';
if (wid) headers['tj-workspace-id'] = wid;
```

## Promise Chains In Components

Folder creation uses `.then` and `.catch`:

```js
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
  }); // frontend/src/HomePage/Folders.jsx:86-105
```

Syntax notes:

- `.then((data) => { ... })` runs only when the promise resolves.
- `.catch((error) => { ... })` runs when the promise rejects.
- Both branches clear `isCreating` through `setCreationStatus(false)`.
- `foldersChanged()` asks the parent to refetch folder data (`frontend/src/HomePage/HomePage.jsx:313-315`).

## Async/Await In Components

App creation uses `async` and `await`:

```js
createApp = async (appName, type, prompt) => {
  appName = appName?.trim().replace(/\s+/g, ' ');
  this.setState({ creatingApp: true });
  try {
    const data = await appsService.createApp({
      icon: sample(iconList),
      name: appName,
      type: this.props.appType,
      prompt,
    });
    const workspaceId = getWorkspaceId();
    this.props.navigate(`/${workspaceId}/apps/${data.id}`, {
      state: { commitEnabled: this.state.commitEnabled, prompt },
    });
  }
}; // frontend/src/HomePage/HomePage.jsx:325-350
```

Syntax notes:

- `async` means the method returns a promise.
- `await appsService.createApp(...)` pauses this function until the request resolves.
- `try { ... }` is used because awaited promises can throw.
- `appName?.trim()` avoids crashing if `appName` is null or undefined.
- `.replace(/\s+/g, ' ')` collapses repeated whitespace.

## Response Handling Syntax

```js
export function handleResponse(response, avoidRedirection = false, queryParamToUpdate = null, avoidUpgradeModal = false) {
  return response.text().then((text) => {
    const data = text && JSON.parse(text);
    if (!response.ok) {
      const error = (data && data.message) || response.statusText;
      return Promise.reject({ error, data, statusCode: response?.status });
    }
    return data;
  });
} // frontend/src/_helpers/handle-response.js:17-117
```

Syntax notes:

- `response.text()` returns a promise.
- `text && JSON.parse(text)` means parse only when text exists.
- `!response.ok` checks HTTP status outside the 200-299 range.
- `Promise.reject(...)` creates a failed promise for callers’ `.catch`.
- `{ error, data, statusCode: response?.status }` returns a structured error object.

## Switch Syntax

`appsService.createApp` chooses endpoint by app type:

```js
function createApp(body = {}) {
  const requestOptions = { method: 'POST', headers: authHeader(), credentials: 'include', body: JSON.stringify(body) };
  switch (body.type) {
    case 'workflow':
      return createWorkflow(requestOptions);
    case 'module':
      return createModule(requestOptions);
    default:
      return fetch(`${config.apiUrl}/apps`, requestOptions).then(handleResponse);
  }
} // frontend/src/_services/apps.service.js:69-83
```

Syntax notes:

- `switch` compares one value against multiple cases.
- `return` exits the function, so no `break` is needed.
- Workflows and modules use different backend endpoints; regular apps use `/apps`.

