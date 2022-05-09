# Setup
```sh
md remult-react-todo
cd remult-react-todo
git init
git pull https://github.com/remult/remult-react-todo.git
npm i
npm i swagger-ui-express
npm i --save-dev @types/swagger-ui-express

```
1. Review server/index.ts
2. Review common.ts
3. Add Swagger

```ts
import swaggerUi from 'swagger-ui-express';
```
```ts
let api = remultExpress();
app.use(api);
app.use('/api/docs', swaggerUi.serve,
    swaggerUi.setup(api.openApiDoc({ title: 'remult-react-todo' })));
```

# Agenda
```
Agenda:
* Create a Task Entity
* Define the API
* Add CRUD functionality in the ReactApp
* Paging, Sorting and Filtering
* Validation
* Authorization
* Server side Logic
```

## pre
In this video, we will create a full-stack app, using react as the front end and Node js as the backend with remult.
Remult allows you to write your CRUD code once and reuse it as the model both for the frontend and backend.

## Entity
The @Entity decorator tells remult that this class is an entity class – it’ll be used as a model for the front-end code, back-end code, API endpoints, and the database. 


# Task - create in shared
```ts
import { Entity, Fields } from "remult";

@Entity("tasks", { allowApiCrud: true })
export class Task {
    @Fields.uuid()
    id!: string;
    @Fields.string()
    title = '';
    @Fields.boolean()
    completed = false;
}
```
# create rows variation
```ts
let api = remultExpress({
    initApi: async remult => {
        const taskRepo = remult.repo(Task);
        if (await taskRepo.count() == 0) {
            taskRepo.insert([
                { title: "Task a" },
                { title: "Task b", completed: true },
                { title: "Task c" },
                { title: "task d" },
                { title: "task e", completed: true }
            ]);
        }

    }
});
```

2. Add to `server/index.ts`
3. Show swagger
4. Add allowApiCrud
5. post in swagger

# App.tsx
1. add `taskRepo`

## Get List
```ts
const taskRepo = remult.repo(Task);
function fetchTasks() {
  return taskRepo.find();
}

  const [tasks, setTasks] = useState<Task[]>([]);
 
  useEffect(() => { fetchTasks(); }, []);
```
```tsx
{tasks.map(task => (
  <div key={task.id}>
    <input checked={task.completed} type="checkbox" />
    {task.title}
  </div>))}
```
# Sorting and Filtering
limit, page, orderby, where

# crud
add setTaskInfo
```ts
const handleChange = (task: Task, values: Partial<Task>) => {
  setTasks(tasks.map(t => t === task ? { ...task, ...values } : t));
}
```

## add save
```ts
const saveTask = async (task: Task) => {
  const updatedTask = await taskRepo.save(task);
  setTasks(tasks.map(t => t === task ? updatedTask : t));
}
```

## add new task
```ts
const addTask = () => {
  setTasks([...tasks, new Task()]);
}
```

## delete task
```ts
const deleteTask = async (task: Task) => {
  await taskRepo.delete(task);
  setTasks(tasks.filter(t => t !== task));
}
```

# Validation
```ts
@Fields.string({
   validate: Validators.required
})
```
Stage 1
```ts
const save = async (task: Task) => {
  try {
    const updatedTask = await taskRepo.save(task);
    setTasks(tasks.map(t => t === task ? updatedTask : t));
  }
  catch (error: any) {
    console.error(error);
  }
}
```
Stage 2
```ts
const [tasks, setTasks] = useState<(Task & { error?: ErrorInfo<Task> })[]>([]);
...
catch (error: any) {
  setTasks(tasks.map(t => t === task ? { ...task, error } : t));
}
...
<span>{task?.error?.modelState?.title}</span>
```


## Custom Validation
```ts
@Fields.string<Task>({
    validate: (task) => {
        if (task.title.length < 3)
            throw Error("Too Short");
    }
})
```

## lastUpdated
```ts
@Fields.Date({ allowApiUpdate: false })
lastUpdated = new Date();
```
```ts
@Entity<Task>("tasks", {
    allowApiCrud: true,
    saving: task => {
        task.lastUpdated = new Date()
    }
})
```


## Authorization
```ts

allowApiInsert: Allow.authenticated,
allowApiUpdate: "admin",
allowApiDelete: (remult, task) => r.authenticated() && !task?.completed,
```

### setup
```sh
npm i jsonwebtoken jwt-decode express-jwt
npm i --save-dev @types/jsonwebtoken 
```

package.json
```json
"browser": {
   "jsonwebtoken": false
}
```

### server/index.ts
```ts
import { expressjwt } from 'express-jwt';

app.use(expressjwt({
    secret: 
      process.env.NODE_ENV === "production"
        ? process.env.TOKEN_SIGN_KEY!
        : "my secret key",
    credentialsRequired: false,
    algorithms: ['HS256']
}));
```
### common.ts
```ts
import axios from 'axios';
import jwtDecode from 'jwt-decode';
import { Remult } from "remult";

export const remult = new Remult(axios);

const AUTH_TOKEN_KEY = "authToken";

export function setAuthToken(token: string | null) {
   if (token) {
      remult.setUser(jwtDecode(token));
      sessionStorage.setItem(AUTH_TOKEN_KEY, token);
   }
   else {
      remult.setUser(undefined!);
      sessionStorage.removeItem(AUTH_TOKEN_KEY);
   }
}

// Initialize the auth token from session storage when the application loads
setAuthToken(sessionStorage.getItem(AUTH_TOKEN_KEY));

axios.interceptors.request.use(config => {
   const token = sessionStorage.getItem(AUTH_TOKEN_KEY);
   if (token)
      config.headers!["Authorization"] = "Bearer " + token;
   return config;
});

```
### authController.ts
```ts
import * as jwt from 'jsonwebtoken';
import { BackendMethod } from 'remult';

export class AuthController {
    @BackendMethod({ allowed: true })
    static async signIn(username: string) {
        const validUsers = [
            { id: "1", name: "Jane", roles: [] },
            { id: "2", name: "Steve", roles: [] }
        ];
        const user = validUsers.find(user => user.name === username);
        if (!user)
            throw new Error("Invalid User");
        return jwt.sign(user, 
        process.env.NODE_ENV === "production" 
          ? process.env.TOKEN_SIGN_KEY!
          : "my secret key");
    }
}
```
###
### common.ts
```ts
import axios from 'axios';
import jwtDecode from 'jwt-decode';
import { Remult } from "remult";

export const remult = new Remult(axios);

const AUTH_TOKEN_KEY = "authToken";

export function setAuthToken(token: string | null) {
   if (token) {
      remult.setUser(jwtDecode(token));
      sessionStorage.setItem(AUTH_TOKEN_KEY, token);
   }
   else {
      remult.setUser(undefined!);
      sessionStorage.removeItem(AUTH_TOKEN_KEY);
   }
}

// Initialize the auth token from session storage when the application loads
setAuthToken(sessionStorage.getItem(AUTH_TOKEN_KEY));

axios.interceptors.request.use(config => {
   const token = sessionStorage.getItem(AUTH_TOKEN_KEY);
   if (token)
      config.headers!["Authorization"] = "Bearer " + token;
   return config;
});
```
### app.tsx
```ts
  const [username, setUsername] = useState("");
  const signIn = async () => {
    setAuthToken(await AuthController.signIn(username));
    fetchTasks().then(setTasks);
  }
  const signOut = () => {
    setAuthToken(null);
    setTasks([]);
  }
  if (!remult.authenticated())
    return (<div>
      <p>
        <input value={username} onChange={e => setUsername(e.target.value)} />
        <button onClick={signIn}>Sign in</button> <span style={{ color: 'green' }}></span>
      </p>
    </div>);

  return (
    <div>
      <p>
        Hi {remult.user.name} <button onClick={signOut}>Sign out </button>
      </p>
```
## Backend methods
```ts

 add to use effect
...
const setAll = async (completed: boolean) => {
  for (const task of await taskRepo.find()) {
    task.completed = completed;
    await taskRepo.save(task);
  }
  fetchTasks().then(setTasks);
}
```
**DON'T FORGET TO ALLOW API UPDATE**
```tsx
<div>
   <button onClick={() => setAll(true)}>Set all as completed</button>
   <button onClick={() => setAll(false)}>Set all as uncompleted</button>
</div>
```

```ts
export class TasksController {
    @BackendMethod({ allowed: true })
    static async setAll(completed: boolean, remult?: Remult) {
        const taskRepo = remult!.repo(Task);
        for (const task of await taskRepo.find()) {
          await taskRepo.save({ ...task, completed });
        }
    }
}
```
### Optional regular Post
```ts
app.post('/api/mySetAll', async (req, res) => {
    const remult = await api.getRemult(req);
    const taskRepo = remult!.repo(Task);
    for (const task of await taskRepo.find()) {
        task.completed = req.body.completed;
        await taskRepo.save(task);
    }
    res.send();
});
```
* DON'T FORGET TO PLACE THIS AFTER `app.use(api)`

```ts
await axios.post('/api/mySetAll', { completed });
```