# Bluebird Sample State

```js
{
  entities: {
    user: {
      1: {
        id: 1,
        Fname: "Cindy",
        Lname: "Gomez",
        email: "email@email.com",
        username: "cindygomez",
        author_id: 11,
      },
    },
    tasks: {
       1: {
        id: 1,
        body: "Get some sun!",
        completed: false,
        list_id: null
        // it is optional, task does not have to belong to a list
      },
       2: {
        id: 2,
        body: "Get some pasta",
        completed: false,
        list_id: 1
        // it is optional, task does not have to belong to a list
      },
       3: {
        id: 3,
        body: "Buy more rice",
        completed: true,
        list_id: 1
        // it is optional, task does not have to belong to a list
      }
    lists: {
      1: {
        id: 11,
        title: "Shopping",
        task_ids: [2,3]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    taskForm: ["Task body cannot be blank"],
  },
  session: { id: 20 }
}
```