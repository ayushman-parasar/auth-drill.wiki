## Student

### Signup route
`/api/v1/students/signup`<br>
**expectaion :** Register a student into the database<br>
**output**<br>
`
{
    "_id": "5ea32f39ba22b12a83a99d68",<br>
    "name": "student2",
    "emailId": "s2@gmail.com",
    "password": "$2a$10$pr9O3e4xlIE2o2Q1knUSBOovP.9jsPb32FGfZeqiE9BF7QbB3oZcy",
    "__v": 0
}
`

### Signin route
`/api/v1/students/login`<br>
**expectaion :** Loging in a student into the database<br>
**output**<br>
`
{
    "succes": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySUQiOiI1ZWEzMmQ4Y2Q5ZGVlNTI4YzNkOWYyNzYiLCJpYXQiOjE1ODc3NTI3NzB9.nGT8KlX0bdmCnjRO7ExCciMqd5FdzDhmvF2bwZutE9g",
    "student": {
        "id": "5ea32d8cd9dee528c3d9f276"
    }
}
`

### Show Tasks
`/api/v1/students`<br>
**expectaion :** Display all the tasks<br>
**output**<br>
`
{
    "showTasks": [
        {
            "isCompleted": false,
            "_id": "5ea2db1a5bc02975e3a14154",
            "name": "tsk1",
            "__v": 0
        },
        {
            "isCompleted": false,
            "_id": "5ea2db975bc02975e3a14156",
            "name": "tsk1",
            "__v": 0
        },
        {
            "isCompleted": false,
            "_id": "5ea33a3ea9336934f6cbe133",
            "name": "task1",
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
    "succes": true,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySUQiOiI1ZWEzMzkzZmE5MzM2OTM0ZjZjYmUxMzAiLCJpYXQiOjE1ODc3NTUzMzd9.llbqwNFMBMerFRyAJcCQYmDYA3Cc86rR4mm6rHG9CN8",
    "mentor": {
        "id": "5ea3393fa9336934f6cbe130",
        "email": "m2@gmail.com"
    }
}
`

### Create Task
`/api/v1/mentors/create`<br>
**expectaion :** Creating a task (only by the mentor)<br>
**output**<br>
`
{
    "isCompleted": false,
    "_id": "5ea33a3ea9336934f6cbe133",
    "name": "task1",
    "__v": 0
}
`

### Show Tasks
`/api/v1/mentors`<br>
**expectaion :** Display all the tasks<br>
**output**<br>
`
{
    "showTasks": [
        {
            "isCompleted": false,
            "_id": "5ea2db1a5bc02975e3a14154",
            "name": "tsk1",
            "__v": 0
        },
        {
            "isCompleted": false,
            "_id": "5ea2db975bc02975e3a14156",
            "name": "tsk1",
            "__v": 0
        },
        {
            "isCompleted": false,
            "_id": "5ea33a3ea9336934f6cbe133",
            "name": "task1",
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
    "mentor": {
        "_id": "5ea3393fa9336934f6cbe130",
        "name": "Suraj",
        "emailId": "m2@gmail.com",
        "password": "$2a$10$ENxHNoTYxvm1TPD1p2JiHOFJEyx5gdcpgMRIh3YL5DUByWHF3qCQK",
        "__v": 0
    }
}
`
or
`{
    "student": {
        "_id": "5ea32d8cd9dee528c3d9f276",
        "name": "student2",
        "emailId": "s1@gmail.com",
        "password": "$2a$10$Ig3.D8NV4XieN./.8ANIAOuBDMpuksNvU5tVONmzN7LHLyMQZC1Mi",
        "__v": 0
    }
}`

