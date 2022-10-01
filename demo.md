---
marp: true
paginate: true


---
# Setup

```sh
npm create vite
```
* name - `todo-demo`
* react
* typescript
```sh
cd todo-demo
```
install stuff
```sh
npm i express remult
```
```sh
npm i -D @types/express ts-node-dev
```
---

# configuration

1. `package.json` remove `type`: `module` -  For our node js server, we'll use common js, so we need to remove type-module from the package json***

2. Create `tsconfig.server.json`
```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "module": "commonjs",
    "esModuleInterop": true
  }
}
```

3. Edit `tsconfig.json`, under `compilerOptions` remove `"experimentalDecorators": true`

***If you don't like decorators or prefer javascript, see our docs on how to do so.***

---

# Create the Node JS server

1. create server express `src/server/index.ts`
   ```ts
   import express from "express";
   const app = express();
   app.listen(3002, () => console.log("Started"));
   ```
2. start the node server
   ```sh
   npx ts-node-dev -P tsconfig.server.json src/server
   ```
3. create `api.ts` file
4. register it on the server

---

* add `shared/Task.ts`
  * create the class with the members
  * Add the decorators
  * Indicate that we support also uuid
* Register to API
* Demo get
* Demo post:
  ```json
  { "title":"Setup","completed":true }
  ```
  * Entities
  * Paging, Sorting & Filtering
* Explain that data is saved by default to a json db, and we fully support all databases including ....

---

# vite
1. Open a new terminal and enter the right folder
2. Run `npm run dev`
   ***In our docs we explain how to use `concurrently` to run both vite and node js in one terminal***
3. Configure proxy `vite.config.ts`
   ```ts
   server: { proxy: { '/api': 'http://localhost:3002' } }
   ```
4. Demo proxy

---
# App.tsx

```tsx
function App() {
  const [tasks, setTasks] = useState<Task[]>([]);
  return <>
    <h2>Todos</h2>
    <main>
      <ul>
        {tasks.map(task => {
          return <li key={task.id}>
            {task.title}
          </li>
        })}
      </ul>
    </main>
  </>
}
```
---
# use remult to get the data from the server
```tsx
const taskRepo = remult.repo(Task);
```
***returns a `Repository` of type Task that we'll use to interact with the backend. That same repository can be used in the front end to interact with the backend via REST API, and on the backend to interact with the Database***
```tsx
useEffect(()=>{
  fetchTasks().then(setTasks)
},[])
```
Add Checkbox to indicate completed
```html
<input type="checkbox" checked={task.completed}/>
```

---
# styling
```css
body {
  font-family: Arial;
  background: #f5f5f5;
  display: flex;
  justify-content: center;
}
main {
  background-color: white;
  padding: 16px;
  box-shadow: 0 2px 4px #0003;
}
ul {
  list-style: none;
  padding: 4px;
  margin: 0;
}
li{
  padding: 4px 0;
  border-bottom: 1px solid #f5f5f5;
}
```

---
# Styling 2
```css
body {
  font-size: x-large;
}
input{
  font-size:x-large;
  min-width: 18px;
  min-height: 18px;
  margin:4px;
}
```
---

# Demo 
1. Show limit and page
   1. Show network tab
2. Show order by
3. Show Where

---
# Add new Task
```ts
const [newTask, setNewTask] = useState("");
```
```html
<input placeholder="What needs to be done"
  value={newTask}
  onChange={e => setNewTask(e.target.value)}
  onKeyDown={e => {
    if (e.key === "Enter")
      addTask()
  }} />
```
```ts
const addTask = async () => {
  if (newTask) {
    const task = await taskRepo.insert({
      title:newTask
    })
    setTasks([...tasks, task])
    setNewTask('');
  }
}
```


---

# Delete a task
```ts
const deleteTask = async () => {
  await taskRepo.delete(task);
  setTasks(tasks.filter(t => t !== task));
}
```
```tsx
<button onClick={deleteTask} >x</button>
```

```css
li>button{
  color:red;
  padding: 4px 8px;
  visibility: hidden;
}
li:hover>button,li:focus-within>button{
  visibility: visible;
}
```
---
# Add a few tasks
* Create
* Delete
* Update
* Validation
* Backend methods
* Authentication
* Authorization
* Database
* Deployment
---
# Set Completed
```ts
const setCompleted = async (completed: boolean) => {
  const updatedTask = await taskRepo.save({ ...task, completed });
  setTasks(tasks.map(t => t === task ? updatedTask : t));
}

```
```tsx
onChange={e => setCompleted(e.target.checked)}
```
---

# Edit Task

```ts
const setTitle = async (title: string) => {
  const t = { ...task, title };
  // refactor replace task
  replaceTask(t);
}
```
```ts
const replaceTask = (theTask: Task) => {
  setTasks(tasks.map(t => t === task ? theTask : t));
}
```
```html
<input
  value={task.title}
  onChange={e => setTitle(e.target.value)} 
  />
```
```css
input{
  border:0;
  margin:4px;
}
```

---
# Save Task Edit
```ts
const saveTask = async () => {
  replaceTask(await taskRepo.save(task));
}
```

```ts
onBlur={saveTask}
```


---
# Validation - `Task.ts`
```ts
@Fields.string({
    validate: Validators.required
})
title = '';
```
```ts
const saveTask = async () => {
  try {
    replaceTask(await taskRepo.save(task));
  } catch (err: any) {
    alert(err.message);
  }
}
```
* Demo
* Demo post call
* Refactor to Arrow Method
---

# Backend methods
```ts
const setAll = async (completed: boolean) => {
  for (const task of await taskRepo.find()) {
    await taskRepo.save({ ...task, completed });
  }
  setTasks(await taskRepo.find());
};
```
```html
  </ul>
  <button>Set All Completed</button>
  <button>Set All UnCompleted</button>
</main>
```
```css
button{
  font-size:large;
  padding: 8px 16px;
  margin: 4px;
}
```
---

# Backend method, refactor to backend
1. Add class `TasksController`
2. Copy setAll to class
3. Adjust syntax
4. Register on API
5. Call from front end
6. Show network tab

---
# Authentication 
```ts
@Entity("tasks", {
    allowApiCrud: Allow.authenticated
})
```
* Show request fail
  
Add session
```sh
npm i cookie-session
npm i --save-dev @types/cookie-session
```
```ts
import session from 'cookie-session';
//...
app.use(session({
    secret: "my secret"
}));
```
---

# create `server/auth.ts`
```ts
export const auth = Router();
auth.use(json());

export const validUsers = [
    { id: "1", name: "Jane", roles: [] },
    { id: "2", name: "Steve", roles: [] },
];
```
```ts
auth.post('/api/signIn', (req, res) => {
  const user = validUsers.find(user => user.name === req.body.username);
  if (user) {
    req.session!['user'] = user;
    res.json(user);
  } else {
    res.status(404).json("Invalid user, try 'Steve' or 'Jane'")
  }
});
```
---
# auth - continued
```ts
auth.post("/api/signOut", (req, res) => {
    req.session!['user'] = null;
    res.json("signed out");
});

auth.get("/api/currentUser", (req, res) =>
    res.json(req.session!['user'])
);
```
register the `auth` on the server

```ts
app.use(auth);
```

---

# Add `Auth.tsx` to `src`
```tsx
const Auth: React.FC<PropsWithChildren> = ({ children }) => {
  return <>{children}</>
}

export default Auth;
```
* In main.tsx, wrap with Auth
```ts
<React.StrictMode>
  <Auth>
    <App />
  </Auth>
</React.StrictMode>
```

---
# Back to Auth.tsx
```ts
const [currentUser, setCurrentUser] = useState<UserInfo>();
if (!currentUser)
  return <>
    <h2>Sign In</h2>
  </>
return <>{children}</>
```
```tsx
const [username, setUsername] = useState("");
  //...
<main>
  <input value={username}
    onChange={e => setUsername(e.target.value)}
    placeholder="Try Steve or Jane"
  />
  <button>Sign In</button>
</main>
```

---
# Sign in
```ts
const signIn = async () => {
  const result = await fetch('/api/signIn', {
    method: "POST",
    headers: {
      'Content-type': 'application/json'
    },
    body: JSON.stringify({ username })
  })
  if (result.ok) {
    setCurrentUser(await result.json())
    setUsername('');
  }
  else
    alert(await result.json());
}
```
```
<button onClick={signIn}>Sign In</button>
```

---
# Demo
1. Still no data
2. We need to tell remult who is the current user `api.ts`
```ts
getUser:request=>request.session!['user'],
```
---
# On refresh, it requires signing in again,
## server `auth.ts`
```ts
auth.get("/api/currentUser", (req, res) =>
    res.json(req.session!['user'])
);
```
## Client `Auth.tsx`
```ts
useEffect(() => {
  fetch('/api/currentUser').then(async r => {
    setCurrentUser(await r.json());
  })
}, []);
```

---
# Sign out
server `auth.ts`
```ts
auth.post("/api/signOut", (req, res) => {
  req.session!['user'] = null;
  res.sendStatus(200);
});
```
Client `Auth.tsx`
```tsx
const signOut = async () => {
  await fetch('/api/signOut', {method: "POST"});
  setCurrentUser(undefined);
}
```
* continue on the next page

---

```tsx
return <>
  <header style={{
    display: 'flex',
    justifyContent: 'space-between',
    alignItems: 'center'
  }}>
    Hello {currentUser.name} <button>Sign Out</button>
  </header>
  {children}
</>
```

---

# Role-based Authorization
```ts
@Entity("tasks", {
  //...
  allowApiDelete:"admin"
})
```
`auth.ts`
```ts
{ id: "1", name: "Jane", roles: ["admin"] },
```
---
# Database

```sh
npm i pg
```

```ts
//...
import { createPostgresConnection } from "remult/postgres";
export const api = remultExpress({
     //...
     dataProvider: createPostgresConnection({
         connectionString: "your connection string"
     }),
});
```
---
# Deployment - adjust the build
```json
{
  "compilerOptions": {
    //...
    "noEmit": false,
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": [
      "src/server/index.ts"
  ]
}
```
# Adjust package json
```
"build": "... && tsc -p tsconfig.server.json",
"start":"node dist/server/"
```
---

# Use express to return the react files
We want to use the same nodejs server to return the static files etc...
```ts
import path from 'path';
//...
app.use(express.static(path.join(__dirname, '../')));
app.get('/*', (_, res) => {
  res.send(path.join(__dirname, '../', 'index.html'));
})

```

--- 
# Build and test
1. Stop the server terminal
2. npm run build
3. npm run start
4. 





Get the connection string and session secret from environment variables


---
# Replace hard coded strings with environment variables
fix session secret 
```ts
secret: process.env['SESSION_SECRET'] || 'my secret'
```
```ts
app.listen(process.env["PORT"] || 3002
```
```ts
connectionString: process.env['DATABASE_URL'] || "...."
```
---

# Deploy to railway.app
1. Push to github as public repo
2. Open `railway.app`
3. Start new project
4. Provision databases
5. New, 
   1. github repo
6. Click on project,
   1. variables
      1. SESSION_SECRET - online uuid generator
   2. Settings
      1. Generate domain