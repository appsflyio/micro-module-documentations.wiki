### 1.6 Check Availability

#### Intent

`get_available_slots`

#### Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| RATE_ID | rateid |

### Payload
```
{
  "rateId":"${RATE_ID}"
}

```
### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| DATE | Avaliable dates for the activity |
| ADT_PRICE | Adult price for the activity |
| CHD_PRICE | Child price for the activty |
| MIN | Minimum count of people |
| MAX | Maximum count of people |
| TIMESLOTS | List of time slot on different date |

### Response Body
```
[
 {
        "date": "${DATE}",
        "adult_price": "${ADT_PRICE}",
        "child_price": "${CHD_PRICE}",
        "min": ${MIN_COUNT},
        "max": ${MAX_COUNT}",
        "timeSlots": [${TIMESLOTS]..]
    }...,
]
 ```
### Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |
| Please specify the rate id | rate-id is a required field.|
