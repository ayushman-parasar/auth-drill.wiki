## Student

### Signup route
`/api/v1/students/signup`<br>
**expectaion :** Register a student into the database<br>
**output**<br>
`
{
    "_id": "5ea471a43571df4f48b9eee8",
    "name": "s1",
    "emailId": "st1@gmail.com",
    "password": "$2a$10$WgQfsEtahkSPRtKv1tBrm.YhJR4yqbcaEiS/RcSgavQYg4OJ4Ljaq",
    "__v": 0
}
`

### Signin route
`/api/v1/students/login`<br>
**expectaion :** Loging in a student into the database<br>
**output**<br>
`
{
    "success": true,
    "student": {
        "_id": "5ea471a43571df4f48b9eee8",
        "name": "s1",
        "emailId": "st1@gmail.com",
        "password": "$2a$10$WgQfsEtahkSPRtKv1tBrm.YhJR4yqbcaEiS/RcSgavQYg4OJ4Ljaq",
        "__v": 0
    }
}

### Show Tasks
`/api/v1/students`<br>
**expectaion :** Display all the tasks<br>
**output**<br>
`
{
    "success": true,
    "tasks": [
        {
            "isCompleted": false,
            "_id": "5ea472281f59ea505fff5024",
            "name": "task 45",
            "__v": 0
        }
    ]
}
`
<br>

## Mentor

### Login
`/api/v1/mentors/login`<br>
**expectaion :** Loging in a mentor after signingup all the mentors into the database<br>
**output**<br>
`
{
    "success": true,
    "recheckMentor": {
        "_id": "5ea471e52c0359502a6aa561",
        "name": "prashant",
        "emailId": "m3@gmail.com",
        "password": "$2a$10$6UZcvH.xJC7JqtBTr8VUE.YLyVJ2TSgGqBZ6sXGH8AopMhrOkM.Se",
        "__v": 0
    }
}
`

### Create Task
`/api/v1/mentors/task`<br>
**expectaion :** Creating a task (only by the mentor)<br>
**output**<br>
`
{
    "success": true,
    "task": {
        "isCompleted": false,
        "_id": "5ea472281f59ea505fff5024",
        "name": "task 45",
        "__v": 0
    }
}
`

### Show Tasks
`/api/v1/mentors`<br>
**expectaion :** Display all the tasks<br>
**output**<br>
`
{
    "success": true,
    "listTasks": [
        {
            "isCompleted": false,
            "_id": "5ea472281f59ea505fff5024",
            "name": "task 45",
            "__v": 0
        }
    ]
}
`


## Identification
`/api/v1/identify`<br>
**expectaion :** Get Current User<br>
**output**<br>
`
{
    "success": true,
    "currentUser": {
        "mentor": {
            "_id": "5ea471e52c0359502a6aa561",
            "name": "prashant",
            "emailId": "m3@gmail.com",
            "password": "$2a$10$6UZcvH.xJC7JqtBTr8VUE.YLyVJ2TSgGqBZ6sXGH8AopMhrOkM.Se",
            "__v": 0
        }
    }
}
`
or
`{
    "success": true,
    "currentUser": {
        "student": {
            "_id": "5ea471a43571df4f48b9eee8",
            "name": "s1",
            "emailId": "st1@gmail.com",
            "password": "$2a$10$WgQfsEtahkSPRtKv1tBrm.YhJR4yqbcaEiS/RcSgavQYg4OJ4Ljaq",
            "__v": 0
        }
    }
}`

