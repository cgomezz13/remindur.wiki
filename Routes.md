# Bluebird Routes

## Frontend Routes
+ `/` - homepage
+ `/login`
+ `/signup`
+ `/tasks` - all of user's tasks
+ `/task/:taskId/edit` - edit a task
+ `/list/:listId` - view tasks belonging to particular list

---

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the user log in
+ `POST /api/users` - sign up

### `tasks`
+ `GET /api/tasks` - returns all of user's tasks
+ `GET /api/tasks/:id` - returns a task
+ `POST /api/tasks` - creates a new task
+ `PATCH /api/tasks/:id` - edit a task
+ `DELETE /api/tasks/:id` - remove a task

### `lists`
+ `POST /api/lists` - create a new list
+ `DELETE /api/lists` - remove a list