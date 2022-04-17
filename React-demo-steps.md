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

# Task - create in shared
```ts
export class Task {
    id: string = '';
    title: string = '';
    completed: boolean = false;
}
```
1. Decorators `@Entity` `@Field` & `@UuidField`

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
  const [tasks, setTasks] = useState<Task[]>([]);
  const loadTasks = useCallback(
    () => taskRepo.find().then(setTasks)
    , []);
  useEffect(() => {
    loadTasks();
  }, [loadTasks]);
```
```tsx
<ul>
  {tasks.map(task => (
    <li key={task.id}>
    <input checked={task.completed} type="checkbox" />
      {task.title}
    </li>))}
</ul>
```
# Sorting and Filtering
limit, page, orderby, where

# Insert and crud 
1. remember allow api crud

2. Add textbox and button
```tsx
const [title, setTitle] = useState('');
const createTask = async () => {
  try {
    await taskRepo.insert({ title });
    setTitle('');
    loadTasks()

  } catch (err: any) {
    console.log(err);
  }
}
return (
  <div>
    <input value={title}
      onChange={(e) =>
        setTitle(e.target.value)}
    />
    <button onClick={createTask}>Create Task</button>
  </div>
)
```

## Task Editor
```ts
import { useEffect, useState } from "react";
import { Task } from "./shared/Task";
import { remult } from './common';

export const TaskEditor: React.FC<{ task: Task }> = ({ task }) => {
    const [title, setTitle] = useState(task.title);
    const [completed, setCompleted] = useState(task.completed);
    useEffect(() => {
        setCompleted(task.completed);
    }, [task]);

    const save = async () => {
        try {
            await remult.repo(Task).save({ ...task, title, completed });
        } catch (err: any) {
            console.log(err);
        }
    };
    return <span>
        <input
            checked={completed}
            type="checkbox"
            onChange={e =>
                setCompleted(e.target.checked)
            }
        />
        <input
            value={title}
            onChange={e =>
                setTitle(e.target.value)
            }
            style={{ textDecoration: completed ? 'line-through' : undefined! }}
        />
        <button onClick={() => save()}
        >save</button>
    </span>
}
```
```tsx
<TaskEditor task={task} />
```


# Validation
```ts
@Field({
   validate: Validators.required
})
```
1. Show client side validation (**Refresh before**) and show console.
2. Show on swagger
## Show error in react
```ts
const [error, setError] = useState('');
```
```ts
const createTask = async () => {
  try {
    setError('');
    await taskRepo.save({ title });
    setTitle('');
    setLoadTasks(true);
  } catch (err: any) {
    setError(err.message);
  }
}
```
```tsx
<div>{error}</div>
```
#### optional variation
```ts
const [error, setError] = useState<ErrorInfo<Task>>();
```
```ts
const createTask = async () => {
  try {
    setError(undefined);
    await taskRepo.save({ title });
    setTitle('');
    setLoadTasks(true);
  } catch (err: any) {
    setError(err);
  }
}
```
```tsx
<div>{error?.modelState?.title}</div>
```

## Custom Validation
```ts
@Field<Task, string>({
    validate: (task, fieldRef) => {
        if (task.title.length < 3)
            fieldRef.error = "Too Short";
    }
})
```

## lastUpdated
```ts
@Field()
lastUpdated: Date = new Date();
```
```ts
@Entity<Task>("tasks", {
    allowApiCrud: true,
    saving: task => {
        task.lastUpdated = new Date()
    }
})
```
Prevent user update
```ts
@Field({ allowApiUpdate: false })
lastUpdated: Date = new Date();
```

## Authorization
```ts

allowApiInsert: Allow.authenticated,
allowApiUpdate: "admin",
allowApiDelete: (remult, task) => r.authenticated() && !task?.completed,
```
## Backend methods
```ts
const setAll = async (completed: boolean) => {
  for (const task of await taskRepo.find()) {
    task.completed = completed;
    await taskRepo.save(task);
  }
  setLoadTasks(true);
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
export class TaskService {
    @BackendMethod({ allowed: true })
    static async setAll(completed: boolean, remult?: Remult) {
        const taskRepo = remult!.repo(Task);
        for (const task of await taskRepo.find()) {
            task.completed = completed;
            await taskRepo.save(task);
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