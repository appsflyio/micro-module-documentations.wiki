## 1.6 Check Availability

## Intent

`fetch_activity_availability_slots`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| RATE_ID | Rate id (rate_id) from activity details API |

## Payload
```
{
  "rate_id":"$RATE_ID"
}

```
## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| DATE | Available dates for an activity |
| ADT_PRICE | Adult price for an activity |
| ADT_MRP | Adult MRP for an activity |
| CHD_PRICE | Child price for an activity |
| CHD_MRP | Child MRP for an activity |
| UNIT_PRICE | Unit price for an activity |
| UNIT_MRP | Unit MRP for an activity |
| MIN | Minimum count of people for an activity|
| MAX | Maximum count of people for an activity|
| TIMESLOTS | List of time slot on different date for an activity|

## Response Body
```
[
 {
        "date": "$DATE",
        "adult_price": "$ADT_PRICE",
        "adult_mrp": "$ADT_MRP",
        "child_price": "$CHD_PRICE",
        "child_mrp": "$CHD_MRP",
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
|400| rate_id is required field | rate_id is missing |
