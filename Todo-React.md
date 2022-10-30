# Prepare:
* test insert with subscribe
* remove console log
* http request includes limit 200 and the subscribe action with client id
* sign in as railway on laptop
* talk to yoni about post - should original array be already json complient or not

# Before start:
```sh
git clone https://github.com/noam-honig/todo-app
cd todo-app
npm i

```
* check if 127.0.0.1 works better than localhost
* disable gitlens
* activate autohide
* fix tab size to 2
* active zen mode
* drop task table on pg
* delete COOKIES
* git remote remove heroku
* delete tasks.json
* Delete shared and backend folders
* make sure network tab has only method and s correctly scaled
* Size the terminal window


# חגי
התשתית משמשת מערכות פרודקשן כבר כמה שנים, 
כשהפרוייקט הכי משמעותי שלנו איתה הוא 
חגי - אפליקציה לחלוקת סלי מזון המשמשת עשרות אלפי מתנדבים
 לחלוקה של כחצי מיליון סלי מזון לנזקקים בשנה, 
 שימשה גם את פיקוד העורף בגלים הראשונים של הקורונה 
 וזכתה על כך בפרס נשיא המדינה להתנדבות.


Setup remult on Frontend
```
{ provide: Remult, useClass: Remult, deps: [HttpClient] }
```

## Entity
* Using Remult, a TypeScript entity class becomes a single-source-of-truth for everything our application needs around that entity.
* The Entity decorator tells Remult that this class will be used as a model for both frontend and backend code, so Remult should create CRUD API endpoints and a database table 


## Done crud
* So, as you can see, using Remult I get full-stack, type-safe CRUD for this whole app, and I didn’t have to write or generate any boilerplate plumbing code.  All I needed to do is define the Task entity, register it on the backend, and use Remult’s Repository object on the frontend.


# Validation
# backend
* One of the nice things about Remult is that we can use the same CRUD syntax both in Frontend code, to interact with the API, and in Backend code, to interact directly with the database.
* The BackendMethod decorator tells Remult that if I call this method from Frontend code, don’t run this code, but instead send an API request and run it on the 

# Authorization

* Now, you can choose any way you like to implement an authentication flow. All you have to tell Remult is how to extract the current user from any incoming request.
