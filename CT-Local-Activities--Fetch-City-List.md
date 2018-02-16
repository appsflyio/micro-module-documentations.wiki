## 1.1 Fetch City List

## Intent
fetch_cities

## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CITY_NAME | Name of city |
| TTD | 'true' or 'false' ( True represents 'Things To Do' available is the city ) |
| FNB | 'true' or 'false' ( True represents 'Food And Beverage' available is the city ) |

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

