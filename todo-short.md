setup!!!
* DELETE COOKIES
* DELETE TASKS TABLE 
* Disable gitlens
* move cursor to top on: index,task,vite,app
* stop npm run dev
* collapse folders in src explorer
* goto remult/react-todo

remember:
* get user on the api


Hi I’m Noam Honig, and in this short video I’ll introduce you to Remult.

Remult is a CRUD framework for full-stack TypeScript.

Let me show you what Remult can do using this example todo app, which you can find at github.com/remult/react-todo.

[ open terminal for npm run dev]

I’ve already cloned this project and run “npm install” so I can start by running 
“npm run dev”.

This is going to start both sides of this todo app - the frontend single-page-application, and the backend server that exposes a REST API.

[ focus on left file explorer BE FE ]

Now, if we look at the code base we can see it has a Backend folder and a Frontend folder, but, it also contains a “shared” folder, for code that is shared between the frontend and the backend.

You can use Remult together with any JavaScript web framework, any JavaScript frontend framework, and a wide selection of databases. 
This also means you can deploy apps that use Remult to any Node.js server or serverless cloud provider.

For this demo I’ve used a React frontend, an Express server, and a simple JSON file database.

[ goto browser 3000]

Let’s go to localhost:3000 to see the todo app.

There it is so let’s add a few groceries to the list. 

[ insert eggs and milk ]

We need eggs, and milk, 

[ open network tab]

and let’s see what’s going over the network while I’m doing this

[ insert water, cheese]

Water, Cheese

you can see that everything here is simple REST API requests

I can tick them, I can update, I can delete… 

Again standard REST API requests, handled by the backend.

Let’s review the source code.

[ open task.ts ]

First, let’s have a look at the Task entity class.

Using Remult, a TypeScript entity class becomes a single-source-of-truth for everything our application needs around that entity.

[ highlight entity decorator ]

The Entity decorator tells Remult that this class will be used as a model for both frontend and backend code, so Remult should create CRUD API endpoints and a database table for this entity. 

[ highlight allow api crud ]

As you can see I’ve told Remult to allow all CRUD operations for the Task entity. Later, I’ll restrict that.

[ highlight field decorators ]

We also have decorators for each field to control its datatype and behavior.

[ goto backend/index => highlight remult express ]

On the backend, all we have is a simple Express server, and Remult’s Express middleware, where the Task entity is registered.

[ goto app.tsx ]

Let’s look at the frontend App.tsx file. 

To use Remult in the frontend, all we need is to create a new Remult object. 


* app.tsx - new Remult
* vite config - There’s no configuration needed here because in this example I’ve used the proxy feature of vite dev server,
* app.tsx 
  * repo
  * fetch
  * add
  * setCompleted
  * delete
  * So, as you can see, using Remult I get full-stack, type-safe CRUD for this whole app, and I didn’t have to write or generate any boilerplate plumbing code.   All I needed to do is define the Task entity, register it on the backend, and use Remult’s Repository object on the frontend.
# fetch
* Let’s have a closer look at what we can do with this “find” method up here.
 Right now it just returns all the tasks from the database, but we can easily use it for paging.
* fetch (limit,page,orderby,where)
  These definitions go through the REST API request and into the database query on the backend.
# validation
* Now let’s see how, with Remult, I can add data validation to the Task entity, and have it affect both the frontend and the backend. 
* ... send an options object to the title field decorator
# backend method
* One of the nice things about Remult is that we can use the same CRUD syntax both in Frontend code, to interact with the API, and in Backend code, to interact directly with the database.

* Let’s look at the “setAll” function in the App component. It works but it’s not efficient, because it’s sending multiple requests to update all of these tasks. Let’s refactor this code to run on the backend instead.

* The BackendMethod decorator tells Remult that if I call this method from Frontend code, don’t run this code, but instead send an API request and run it on the 
# Authorization
The last thing I want to show you is how to use Remult to control access to the REST API using simple, declarative code.

Let’s say I want to restrict the API, so that only authenticated users can create, read and update tasks, and only users who have an “admin” role can delete tasks.
* [add allow.authenticated]
* show failure
* You can choose any way you like to implement an authentication flow. All you have to tell Remult is how to extract the current user from any incoming request.
* For this demo I’m going to use the Express “cookie-session” middleware,

* [ import session from “cookie-session”]
* I’ll add it here. And I’ll use an “auth” route I’ve already prepared in this “auth.ts” file. Let’s have a look at it.

* ...restrict update to title for admin
Well, there you have it. Full CRUD operations across the stack with no boilerplate, end-to-end type-safety, sharing code between Frontend  and Backend , and a single-source-of-truth - our TypeScript entity. These are the core features of Remult. 

If you want to find out more, go to remult.dev. 

Thanks for watching.
