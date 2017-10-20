# 2.6 Check Availability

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
| DATE | Available dates for the activity |
| ADT_PRICE | Adult price for an activity |
| CHD_PRICE | Child price for an activity |
| MIN_QUANTITY| Minimum count of people for an activity|
| MAX_QUANTITY | Maximum count of people for an activity|

## Response Body
```
[
{
        "date": "${DATE}",
        "adultPrice": "${ADT_PRICE}",
        "childPrice": ${CHD_PRICE},
        "minQuantity": ${MIN_QUANTITY},
	"maxQuantity": ${MAX_QUANTITY}
    }
  ...,
]
 ```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

|Status| Error message | Description |
| ---| ---|--- |
|400| Please specify the rate id | rate-id is a required field.|
