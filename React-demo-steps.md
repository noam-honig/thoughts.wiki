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

# Task
```ts
export class Task {
    id: string = '';
    title: string = '';
    completed: boolean = false;
}
```
1. Decorators `@Entity` `@Field@ & @`
2. Add to `server/index.ts`
3. Show swagger
4. Add allowApiCrud
5. post in swagger

# App.tsx
1. add `taskRepo`
2. Add textbox and button
```tsx
  const [title, setTitle] = useState('');
  const createTask = async () => {
    try {
      await taskRepo.save({ title });
      setTitle('');

    } catch (err: any) {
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
## Get List
```ts
  const [tasks, setTasks] = useState([] as Task[]);

  const loadTasks = useCallback(async () => {
    const tasks = await taskRepo.find();
    setTasks(tasks);
  }, []);
  useEffect(() => { loadTasks() }, [loadTasks]);
```
```tsx
      <ul>
        {tasks.map(task => (
          <li key={task.id}>
            {task.title}
          </li>))}
      </ul>
```