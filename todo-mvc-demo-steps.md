setup!!!
* DELETE COOKIES
* DELETE TASKS TABLE IN POSTGRES

remember:
* index => api => task
* Talk about proxy
* get user on the api

Neglect:
* error info


```sh
git clone https://github.com/noam-honig/todo-mvc.git
cd todo-mvc
npm i
```
**MongoDb**
```sh
git clone https://github.com/noam-honig/todo-mvc-mongo.git
cd todo-mvc-mongo
npm i
```
# intros
## Me
1. Founder & CEO of Firefly Migration - my Day job.
2. Done a lot of .NET code, today do typescript and node
3. Volunteer Full Stack developer, most significant project Hagai App
4. 55K 4Inch
   
## what
5. Most of my career, business/enterprise applications(banking, insurance, accounting, retail)
6. Desktop to web
7. Large applications with scattered logic
8. For every entity i needed several endpoints and lots of code, with many entities it became too big
9. Boilerplate, GET, PUT, POST, Delete, authentication, validation
10. Limited my agility and constant errors
## Hagai
10. Decided to build what i wanted
11. Created the Hagai app, back office and volunteer web app
12. Open source from day one
13. Covid came, idf etc..
14. Validate remult at scale (also security, penetration testing etc../)
15. For this I received the presidential award for volunteering 

## remult
1. Together with yoni my pair programmer, we named it `remult`, polished the api, wrote tutorials and docs and posted on Hacker createNewTask
2. Got great feedback and 500 stars - and we push forward

# Dev Demo

1. Review App.tsx & **Task.ts**.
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

9. postgres
   ```ts
   import { MongoClient } from 'mongodb';
   import { MongoDataProvider } from 'remult/remult-mongo';
   app.use(remultExpress({
     dataProvider: async () => {
        const client = new MongoClient("mongodb://localhost:27017/local");
        await client.connect();
        return new MongoDataProvider(client.db('test'), client);
    }
   }));
   ```

11. postgres
12. auth
13. **fix postgres before deployment**

# Others:
* Meteor - non standard build etc... no typing etc...
* Next.js, Nuxt.hs, SvelteKit, Remix - focus on SSR
* Apollo - only GraphQL, Typing in Client code is generated, only server side validation, declarative authorization
* TRPC - no CRUD, ORM etc... no single source of truth
* Nest JS - backend component based server, lot's of boiler plate etc... - we play nice
* Express, fastify,KOA - we play nice with them
* Redwood, Amplicfication, Blitz - all too opinionated, with lots of custom concepts
* Firebase, Supabase, AppWrite, AWS Amplify - backend as a service.
* Adonis, Feathers, salis, chiselStrike - backend


```sh
heroku create
heroku config:set JWT_SECRET=random-secret
heroku addons:create heroku-postgresql:hobby-dev
git push heroku master
heroku apps:open
```


