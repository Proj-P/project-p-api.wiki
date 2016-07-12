### Insert a visit
`POST /visits`

##### Parameters
| Name       | Type | Description             |
|------------|------|-------------------------|
| start_time | int  | Start time in UNIX time |
| end_time   | int  | End time in UNIX time   |

##### Response
```
Status: 201 Created
Content-Type: application/json
```

### Get all visits
`GET /visits`

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```
{
  "data": [
    {
      "duration": 189,
      "end_time": "Wed, 22 Jun 2016 14:34:50 GMT",
      "id": 1,
      "location_id": 2,
      "start_time": "Wed, 22 Jun 2016 14:31:41 GMT"
    },
    {
      "duration": 86,
      "end_time": "Wed, 22 Jun 2016 14:37:48 GMT",
      "id": 2,
      "location_id": 2,
      "start_time": "Wed, 22 Jun 2016 14:36:22 GMT"
    }
  ]
}
```

### Get a visit
`GET /visits/:id`

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```
{
  "data": {
      "duration": 189,
      "end_time": "Wed, 22 Jun 2016 14:34:50 GMT",
      "id": 1,
      "location_id": 2,
      "start_time": "Wed, 22 Jun 2016 14:31:41 GMT"
    }
}
```

### Get all visits in a certain period
`GET /visits/:from/:to`

_Date format is `YYYY-MM-DD`_

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```
{
  "data": [
    {
      "duration": 189,
      "end_time": "Wed, 22 Jun 2016 14:34:50 GMT",
      "id": 1,
      "location_id": 2,
      "start_time": "Wed, 22 Jun 2016 14:31:41 GMT"
    },
    {
      "duration": 86,
      "end_time": "Wed, 22 Jun 2016 14:37:48 GMT",
      "id": 2,
      "location_id": 2,
      "start_time": "Wed, 22 Jun 2016 14:36:22 GMT"
    }
  ]
}
```

### Get all visits from the past day
`GET /visits/recent`

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```
{
  "data": [
    {
      "duration": 189,
      "end_time": "Wed, 22 Jun 2016 14:34:50 GMT",
      "id": 1,
      "location_id": 2,
      "start_time": "Wed, 22 Jun 2016 14:31:41 GMT"
    },
    {
      "duration": 86,
      "end_time": "Wed, 22 Jun 2016 14:37:48 GMT",
      "id": 2,
      "location_id": 2,
      "start_time": "Wed, 22 Jun 2016 14:36:22 GMT"
    }
  ]
}
```
