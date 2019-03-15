**Complete Swagger Documentation can be found here:** https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3/
***

**Notes:**
1. All endpoints below require user to be logged in. JWT token must be passed in on every request which is checked to see if it's valid. JWT token is received upon successful login and registration. Full token needs to be in the 'Authorization' header as 'Bearer Token'.
2. Each time `success` is returned from the endpoints below, user's `last_action` is updated in the database, which is then checked on every `tasks` call to see to ensure the same user is not making requests more frequent that 5 seconds. 
***
## 1. Get tasks
### Behind The Scenes:
Query variables are extracted from request URL and query string is built with limit, offset, ordeby and order. These are used for pagination, sorting etc.
* **watching** - default `null` (will bring back all), available: `yes, no`
* **limit** - default `10`
* **offset** - default `0` 
* **orderby** - default `taskid`, available: `taskid, task, date_created, date_updated`
* **order** - default `desc`, available: `asc, desc`

On `success`, array of tasks is returned.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/get_tasks

---

## 2. Create a task
### Requirements:
* Task details must exist in the payload and may not be empty.

### Behind The Scenes:
User provides task details in the request payload. If requirements above are met - task information is stored in the database. Full task is returned on `success`.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/post_tasks

---

## 3. Delete all tasks
### Behind The Scenes:
Deletes all tasks from database that this user has created.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/delete_tasks

---

## 4. Get a specific task
### Requirements:
* TaskID must be provided in the request URL.

### Behind The Scenes:
User provides taskID in the request URL. If requirements above are met - check if a task exists in the database for this userID and taskID. Full task is returned on `success`.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/get_tasks__taskid_

---

## 5. Update a specific task
### Requirements:
* TaskID must be provided in the request URL.
* Task details must exist in the payload and may not be empty.

### Behind The Scenes:
User provides task details in request payload and taskID in the request URL. If requirements above are met - check if a task exists in the database for this userID and taskID. If conditions are met, updated task details are stored in the database. Full task is returned on `success`.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/put_tasks__taskid_

---

## 6. Delete a specific task
### Requirements:
* TaskID must be provided in the request URL.

### Behind The Scenes:
User provides taskID in the request URL. If requirements above are met - check if a task exists in the database for this userID and taskID. If conditions are met, delete the task from the database. Message returned on `success`.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/delete_tasks__taskid_

---

## 7. Watch a specific task
### Requirements:
* TaskID must be provided in the request URL.
* User must not be watching this task already.

### Behind The Scenes:
User provides taskID in the request URL. If requirements above are met - check if a task exists in the database for this userID and taskID and check to make sure that user is not watching it already. If conditions are met, set `watching` to `no` for this task in the database. Full task is returned on `success`.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/put_tasks_watch__taskid_

---

## 8. Unwatch a specific task
### Requirements:
* TaskID must be provided in the request URL.
* User must be watching this task already.

### Behind The Scenes:
User provides taskID in the request URL. If requirements above are met - check if a task exists in the database for this userID and taskID and check to make sure that user is watching it already. If conditions are met, set `watching` to `no` for this task in the database. Full task is returned on `success`.

### Try it now on Swagger:
https://app.swaggerhub.com/apis/karolispx/golang-rh-todo/1.0.0-oas3#/tasks/put_tasks_unwatch__taskid_
