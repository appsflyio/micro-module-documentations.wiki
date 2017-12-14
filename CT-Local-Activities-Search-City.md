
## 1.5 Search City

## Intent
`search_city`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_NAME | City string |

## Payload
```
{
	"city": "$CITY_NAME"
}

```
## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CITY_NAME | Name of the city searched |
| TTD | Contains True/False based on availability in the corresponding city |
| FNB | Contains True/False based on availability in the corresponding city |

## Response Body
```
[

    "$CITY_NAME": {
        "ttd": $TTD,
        "fnb": $FNB
    }

    ...
]
 ```
## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| There are no cities found | If search results is empty |
