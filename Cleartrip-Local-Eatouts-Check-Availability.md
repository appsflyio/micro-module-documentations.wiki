## 2.6 Check Availability

## Intent

`check_eatout_available_slots`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| RATE_ID | rateid |

## Payload
```
{
  "rateId":"$RATE_ID"
}

```
## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| DATE | Available dates for an eatout |
| ADT_PRICE | Adult price for an eatout |
| CHD_PRICE | Child price for an eatout |
| MIN_QUANTITY| Minimum count of people for an eatout|
| MAX_QUANTITY | Maximum count of people for an eatout|

## Response Body
```
[
{
        "date": "$DATE",
        "adultPrice": "$ADT_PRICE",
        "childPrice": $CHD_PRICE,
        "minQuantity": $MIN_QUANTITY,
	"maxQuantity": $MAX_QUANTITY
    },
    ...
]
 ```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

|Status| Error message | Description |
| ---| ---|--- |
|400| Please specify the rate id | rate-id is a required field.|
