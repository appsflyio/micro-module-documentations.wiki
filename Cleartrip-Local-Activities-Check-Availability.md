## 1.6 Check Availability

## Intent

`check_activity_available_slots`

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
| DATE | Available dates for an activity |
| ADT_PRICE | Adult price for an activity |
| CHD_PRICE | Child price for an activity |
| MIN | Minimum count of people for an activity|
| MAX | Maximum count of people for an activity|
| TIMESLOTS | List of time slot on different date for an activity|

## Response Body
```
[
 {
        "date": "$DATE",
        "adult_price": "$ADT_PRICE",
        "child_price": "$CHD_PRICE",
        "min": $MIN_COUNT,
        "max": $MAX_COUNT",
        "timeSlots": [$TIMESLOTS]..]
    },
    ...
]
 ```
## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

|Status| Error message | Description |
| ---| ---|--- |
|400| Please specify the rate id | rate-id is a required field.|
