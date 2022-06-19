```sh
git clone https://github.com/noam-honig/todo-mvc.git
cd todo-mvc
npm i
```
TODO:
noam-todo:
3. Manually create api, common and index.
5. consider having postman ready with put request




1. Review App.tsx.
2. Review Setup:

*src/backend/index.ts*
```ts
const app = express();

app.listen(3002, () => console.log("Server started"));
```
*src/backend/api.ts*
```ts
import { remultExpress } from 'remult/remult-express';

export const api = remultExpress();
```


3. Entity:
   1. Class & Decorators - The @Entity decorator tells remult that this class is an entity class –
 
   **it’ll be used as a model for the front-end code, back-end code, API endpoints, and the database.** 

   1. initApi

*src/frontend/common.ts*
```ts
export const remult = new Remult(axios); 
```
   2. fetchTasks

5. Paging, Sorting and Filtering 
   1. completed: hideCompleted ? false : undefined
6. CRUD
   1. setCompleted
   2. createNewTask
   3. deleteTask
   4. saveTask
7. Validation
   ```tsx
   useState<Task & { error?: ErrorInfo<Task> }>();
   <span> {editingTask.error?.modelState?.title}</span>
   ```
8. BackendMethod - TasksController
9. authorization
      ```ts
      @Entity<Task>("tasks", {
            allowApiRead: Allow.authenticated,
            allowApiUpdate: Allow.authenticated,
            allowApiInsert: Roles.admin,
            allowApiDelete: Roles.admin
      })
      ```
      ```ts
      @Fields.string({
         validate: Validators.required,
         allowApiUpdate: Roles.admin
      })
      title = '';
      ```
11. postgres


```sh
heroku create
heroku config:set JWT_SECRET=random-secret
heroku addons:create heroku-postgresql:hobby-dev
git push heroku master
heroku apps:open
```



## Authentication
   ```ts
   allowApiCrud: Allow.authenticated
   ```
   1. `server/index.ts`
      ```ts
      app.use(expressjwt({
          secret: process.env['JWT_SECRET'] || "my secret",
          credentialsRequired: false,
          algorithms: ['HS256']
      }));
      ``` 
   2. `common.ts`
      ```ts
      export function setAuthToken(token: string | null) {
         if (token) {
            remult.setUser(jwtDecode(token));
            sessionStorage.setItem("Authorization", token);
         }
         else {
            remult.setUser(undefined!);
            sessionStorage.removeItem("Authorization");
         }
      }
      
      axios.interceptors.request.use(config => {
         const token = sessionStorage.getItem("Authorization");
         if (token)
            config.headers!["Authorization"] = "Bearer " + token;
         return config;
      });

      // Initialize the auth token from session storage when the application loads
      setAuthToken(sessionStorage.getItem("Authorization"));
      ```
   3. `AuthController` 
      ```ts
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
               throw new Error("Invalid user, try 'Steve' or 'Jane'");
            return (await import('jsonwebtoken')).sign(user, process.env['JWT_SECRET'] || "my secret");
         }
      }
      ```
   4. Sign in   
      ```tsx
      const [username, setUsername] = useState("");
      if (!remult.authenticated()) {
        const signIn = async () => {
          try {
            setAuthToken(await AuthController.signIn(username));
            window.location.reload();
          }
          catch (error: any) {
            alert(error.message);
          }
        }
        return (<div className="signIn">
          <h1>Sign In</h1>
          <input
            value={username}
            onChange={e => setUsername(e.target.value)}
            placeholder="Username, try Steve or Jane" />
          <button onClick={signIn}>Sign in</button>
        </div>);
      }
      const signOut = () => {
        setAuthToken(null);
        window.location.reload();
      }
      ```    
      ```tsx
      <p>Hello {remult.user.name} <a onClick={signOut}>sign out</a></p>
      ```
   5. authorization   
      ```tsx
      export const Roles = {
         admin: 'admin'
      }
      ```
      ```ts
      @Entity<Task>("tasks", {
            allowApiRead: Allow.authenticated,
            allowApiUpdate: Allow.authenticated,
            allowApiInsert: Roles.admin,
            allowApiDelete: Roles.admin
      })
      ```
      ```ts
      @Fields.string({
         validate: Validators.required,
         allowApiUpdate: Roles.admin
      })
      title = '';
      ```
## Postgres
```ts
import { createPostgresConnection } from "remult/postgres";

export const api = remultExpress({
   dataProvider: async () => {
      if (process.env["NODE_ENV"] === "production")
            return createPostgresConnection({ configuration: "heroku" });
      return undefined;
   },
```

## Deployment
```ts
app.use(sslRedirect());
app.use(helmet({ contentSecurityPolicy: false }));
app.use(compression())
```

```ts
app.use(express.static(path.join(__dirname, '../')));
app.get('/*', function (req, res) {
   res.sendFile(path.join(__dirname, '../', 'index.html'));
});

app.listen(process.env["PORT"] || 3002, () => console.log("Server started"));
```