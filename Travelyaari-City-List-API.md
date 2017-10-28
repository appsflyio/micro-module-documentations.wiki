## 1.1 Fetch City List

## Intent
`fetching_cities`

## Request Params Description

None

## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| CITYID | City Id for a city |
| CITY | City name |


## Response Body 
```
[
  {
    "cityId": "$CITYID",
    "city": "$CITY"
  }
]

```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| Please specify the city | city is missing.|