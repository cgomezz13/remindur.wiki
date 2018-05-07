# Bluebird Component Hierarchy

## Home Page
* Route: `/#/`


[[/images/remindur_home_page.png]]

---

## Sign Up Page
* Route: `/#/signup`

+ Session Form

[[/images/remindur_login_page.png]]

---

## Log In Page
* Route: `/#/login`

+ Session Form

[[/images/remindur_login.png]]

---

## Main Page

---
+ App
  + NavBar
    + Search Bar



## Task Page
* Route: `/#/tasks` if 'tasks' is selected
* Route: `/#/list/:listId` if a 'list' is selected

+ `TaskShowContainer`
  + `TaskShow`

[[/images/remindur_task.png]]

---

## List Page
* Route: `/#/tasks/:taskId` if a 'task' is selected
* Route: `/#/list/:listId/:taskId` if a 'task' is selected from a particular 'list'

+ `ListShowContainer`
  + `ListShow`
    + `TaskShow`

[[/images/remindur_new_show.png]]
