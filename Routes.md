# Remindur Routes

## HTML
+ `GET /` - StaticPagesController#root

---


## Frontend Routes
+ `/` - homepage
+ `/login`
+ `/signup`
+ `/tasks` - all of user's tasks, homepage
+ `/tasks/:taskId` - when highlight particular task from main all task page
+ `/tasks/today` - task due that day 
+ `/list/:listId` - view tasks belonging to particular list
+ `/list/:listId/:taskId` - when highlight particular task from specific list page

* 
+ `/tasks` - all of user's tasks, homepage
+ `/list/:listId` - view tasks belonging to particular list
  + `/completed` - to see all completed tasks

+ `/tasks/completed` - all of the completed tasks from list of all tasks
---

## API Endpoints

### Users
+ `GET /api/users` - returns the user information for the user log in
+ `POST /api/users` - sign up

### Session
+ `POST /api/session` - log in user
+ `DELETE /api/session` - log out user

### Tasks
+ `GET /api/tasks` - returns all of user's tasks
+ `GET /api/tasks/:id` - returns a task
+ `POST /api/tasks` - creates a new task
+ `PATCH /api/tasks/:id` - edit a task
+ `DELETE /api/tasks/:id` - remove a task

### Lists
+ `GET /api/lists/:id` - returns a list and all of its tasks
+ `POST /api/lists` - create a new list
+ `PATCH /api/lists/:id` - rename a list
+ `DELETE /api/lists` - remove a list