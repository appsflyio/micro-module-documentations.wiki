## 1.1 Search City 

## Intent
`search_city`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| FROM_CITY_ID | pick-up city name|

## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| CITYID | City Id for a city |
| CITY | City name |
| STATE | State name |



## Response Body 
```
[
  {
    "CityId": "$CITYID",
    "City": "$CITY",
    "State": "$STATE"
  }
]

```
