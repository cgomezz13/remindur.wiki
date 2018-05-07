# Remindur Sample State

```js
{
  entities: {
    tasks: {
       1: {
        id: 1,
        body: "Get some sun!",
        completed: false,
        due_date: null,
        list_id: null,
        // it is optional, task does not have to belong to a list
      },
       2: {
        id: 2,
        body: "Get some pasta",
        completed: false,
        due_date: 06/01/2018,
        list_id: 1,
        // it is optional, task does not have to belong to a list
      },
       3: {
        id: 3,
        body: "Buy more rice",
        completed: true,
        due_date: 06/01/2018,
        list_id: 1
        // it is optional, task does not have to belong to a list
      }
    lists: {
      1: {
        id: 11,
        title: "Shopping"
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
  session: {
        id: 1,
        Fname: "Cindy",
        Lname: "Gomez",
        email: "email@email.com",
        username: "cindygomez"
    }
}
```