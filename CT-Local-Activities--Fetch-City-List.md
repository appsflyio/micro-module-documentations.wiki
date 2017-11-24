## 1.1 Fetch City List

## Intent
fetch_cities

## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CITYNAME | Name of city |
| TTD | True or false ( True represents 'Things To Do' available is the city ) |
| FNB | True or false ( True represents 'Food And Beverage' available is the city ) |

## Response Body
```
[
    "$CITYNAME": {
        "ttd": $TTD,
        "fnb": $FNB
    },
    ...
]
```

