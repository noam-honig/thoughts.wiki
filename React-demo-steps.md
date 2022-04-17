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
  const [tasks, setTasks] = useState<Task[]>([]);
  const loadTasks = useCallback(
    () => taskRepo.find().then(setTasks)
    , []);
  useEffect(() => {
    loadTasks();
  }, [loadTasks]);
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
const setTaskInfo = (task: Task, updateValue: Partial<Task>) => {
  setTasks(tasks.map(t => t === task ? { ...task, ...updateValue } : t));
}
```

## add save
```ts
const save = async (task: Task) => {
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
@Field<Task, string>({
    validate: (task, fieldRef) => {
        if (task.title.length < 3)
            fieldRef.error = "Too Short";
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
## Backend methods
```ts
const [reload, setReload] = useState({});
 add to use effect
...
const setAll = async (completed: boolean) => {
  for (const task of await taskRepo.find()) {
    task.completed = completed;
    await taskRepo.save(task);
  }
  setReload({});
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