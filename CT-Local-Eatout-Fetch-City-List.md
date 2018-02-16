## 2.1 Fetch City List

## Intent
fetch_cities

## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CITY_NAME | Name of city |
| TTD | 'true' or 'false' ( True represents 'Things To Do' is available in the city ) |
| FNB | 'true' or 'false' ( True represents 'Food And Beverage' is available in the city ) |

## Response Body
```
[
    "$CITY_NAME": {
        "ttd": $TTD,
        "fnb": $FNB
    },
    ...
]
```

