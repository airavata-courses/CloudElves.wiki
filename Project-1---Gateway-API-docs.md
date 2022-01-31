# APIs provided by gateway

**Note: All the apis must include the following headers:**
```
id_token: google authentication token
name: username ACC. to google
email: user's gmail id
```

## /getUser

api provides user details

**sample usage**: http://localhost:8082/getUser?userId=madhkr

**Request parameters:**

userId: userId for whom details is requested for.

**Response:**

```
{
    "userId": "madhkr",
    "userEmail": "madhkr@iu.edu",
    "name": "madhavan",
    "timestamp": "2022-01-31",
    "active": true
}
```

## /getLogs

api provides a list of user activity logs

**sample usage**: http://localhost:8082/getLogs?userId=madhkr

**Request parameters:**

userId: userId for whom details is requested for.

**Response:**

```
[
    {
        "id": "4864b6ef-c3ef-4c6c-a03f-db255a7ed8ab",
        "userId": "madhkr",
        "serviceId": "registry",
        "action": "addUser",
        "timestamp": "2022-01-31",
        "comments": "successfully added user",
        "status": 0
    },
    {
        "id": "91acdc6f-a7b3-4940-8e11-d7220166e0fa",
        "userId": "madhkr",
        "serviceId": "registry",
        "action": "getUser",
        "timestamp": "2022-01-31",
        "comments": "successfully queried user details",
        "status": 0
    },
    {
        "id": "93e26d4d-639d-4d3d-82d9-21438163b986",
        "userId": "madhkr",
        "serviceId": "registry",
        "action": "getUser",
        "timestamp": "2022-01-31",
        "comments": "successfully queried user details",
        "status": 0
    }
]
```