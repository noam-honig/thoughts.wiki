# Setup
```sh
md remult-angular-todo
cd remult-angular-todo
git init
git pull https://github.com/remult/remult-angular-todo.git
npm i
npm i swagger-ui-express
npm i --save-dev @types/swagger-ui-express
```
1. Review server/index.ts
2. Review common.ts
3. Add Swagger

```ts
import * as swaggerUi from 'swagger-ui-express';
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

# Task
```ts
export class Task {
    id: string = '';
    title: string = '';
    completed: boolean = false;
}
```
1. Decorators `@Entity` `@Field` & `@UuidField`
2. Add to `server/index.ts`
3. Show swagger
4. Add allowApiCrud
5. post in swagger

# create rows variation
```ts
let api = remultExpress({
    initApi: async remult => {
        if (await remult.repo(Task).count() == 0) {
            remult.repo(Task).insert([
                { title: "Task a" },
                { title: "Task b", completed: true },
                { title: "Task c" },
                { title: "task d" },
                { title: "task f", completed: true }
            ]);
        }
    }
});
```

# app.component.ts
1. add `taskRepo`
2. Add textbox and button
```tsx
  title = '';
  constructor(private remult: Remult) { }
  taskRepo = this.remult.repo(Task);
  async createTask() {
    try {
      await this.taskRepo.save({ title: this.title });
      this.title = '';
    } catch (err) {
      console.log(err);
    }
  }
```
```html
<input [(ngModel)]="title">
<button (click)="createTask()">Create new task</button>
```
## Get List
```ts
  tasks: Task[] = [];
  async loadTasks() {
    this.tasks = await this.taskRepo.find();
  }
  ngOnInit() {
    this.loadTasks();
  }
```
```html
<ul>
   <li *ngFor="let task of tasks">
      {{task.title}}
   </li>
</ul>
```
1. Add `loadTasks` to `createTask`
## Make it updatable
```html
    <input [(ngModel)]="task.completed" type="checkbox">
    <input [(ngModel)]="task.title" 
      [style.textDecoration]="task.completed?'line-through':''">
    <button (click)="taskRepo.save(task)">Save</button>
```

# Sorting and Filtering
limit, page, orderby, where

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
  error?: ErrorInfo<Task>;
```
```ts
  async createTask() {
    try {
      this.error = undefined;
      await this.taskRepo.save({ title: this.title });
      this.title = '';
      this.loadTasks();
    } catch (err: any) {
      this.error = err;
      console.log(err);
    }
  }
```
```html
<div>{{error?.modelState?.title}}</div>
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
allowApiDelete: (r, task) => r.authenticated() && !task?.completed,
```
## Backend methods
```ts
  async setAll(completed: boolean) {
    for (const task of await this.taskRepo.find()) {
      task.completed = completed;
      await this.taskRepo.save(task);
    }
    this.loadTasks();
  }
```
**DON'T FORGET TO ALLOW API UPDATE**
```html
<div>
  <button (click)="setAll(true)">Set all as completed</button>
  <button (click)="setAll(false)">Set all as uncompleted</button>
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
```ts
constructor(private remult: Remult,private http:HttpClient) { }
```
```ts
this.http.post('/api/mySetAll', { completed }).subscribe();
```