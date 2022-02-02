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
        "id": "87ae0e08-4c71-4f7c-bba4-afee1633727f",
        "userId": "madhkr",
        "serviceId": "registry",
        "action": "getAppLogs",
        "timestamp": "2022-01-31",
        "comments": "successfully queried logs",
        "status": 0
    }
]
```


# APIs provided by the data ingestor microservice

## /getdata

API gets the data from the S3 bucket for further processing

**sample usage**: http://localhost:8000/getdata?year=2000&month=03&day=31&starttime=17&endtime=19&radar=KTLX&id=292

**Request parameters:**

year : year for the data requested

month : month for the data requested

day : day for the data requested

starttime : starttime for the data requested

endtime : endtime for the data requested

radar : radar (station) for the data requested

id : id for the data requested


**Response:**

```{
    "data": "id.png"
}```

## /getimage

API gets the filename of the image 

**sample usage**: http://localhost:8000/getimage?

**Request parameters:**

filename : name of the file

**Response:**

The output will be the id.png file


# APIs provided by weather forecasting microservice

## /stormclustering

API returns a random boolean value to detect storm clustering

**sample usage**: http://localhost:8001/stormclustering

**Request parameters:**

No request parameters

**Response:**

```
{
    "storm_detected": true
}
```

Response will switch between true and false

## /forecast

API returns weather data

**sample usage**: http://localhost:8001/forecast

**Request parameters:**

No request parameters

**Response:**


```
{
    "weather data": {
        "min_temp": 60,
        "max_temp": 108,
        "pressure": 0,
        "humidity": 160
    }
}
```

