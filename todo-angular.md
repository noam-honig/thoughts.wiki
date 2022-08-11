# Prepare:

# Before start:
* drop task table on pg
* delete COOKIES
* delete tasks.json
* make sure network tab has only method nad s correctly scaled


Setup remult on Frontend
```
{ provide: Remult, useClass: Remult, deps: [HttpClient] }
```