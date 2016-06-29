## Locations
### Get all locations
`GET /locations`

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```
{
  "data": [
    {
      "average_duration": 246.14285714285714,
      "changed_at": "Fri, 17 Jun 2016 03:39:59 GMT",
      "id": 1,
      "name": "Toilet downstairs",
      "occupied": false
    },
    {
      "average_duration": 131.6590909090909,
      "changed_at": "Fri, 17 Jun 2016 10:24:39 GMT",
      "id": 2,
      "name": "Toilet upstairs",
      "occupied": false
    }
  ]
}
```

### Get a location
`GET /locations/:location_id`

##### Response
```
Status: 200 OK
Content-Type: application/json
```

```
{
  "data": {
    "average_duration": 246.14285714285714,
    "changed_at": "Fri, 17 Jun 2016 03:39:59 GMT",
    "id": 1,
    "name": "Toilet downstairs",
    "occupied": false
  }
}
```

### Get all visits by location
`GET /locations/:location_id/visits`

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

### Get all visits by location id in a certain period
`GET /locations/:location_id/visits/:from/:to`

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

### Toggle the status of a location
`PUT /locations/:location_id/toggle`

##### Response
```
Status: 204 No Content
Content-Type: application/json
```