## 1.1 Check Inventory

## Intent
`inventory_check`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| EventID | Unique identifier for an event|
| Price | Final price of the ticket as visible to the user. If the ticket price is discounted, it should be equal 
          to the discounted price as given in the Event JSON. Otherwise, this should be exactly same as ticket-
          original-price.|
| Original Price| The actual, non-discounted price of the ticket|
| Quantity| Quantity of the ticket selected. Must be non-zero.|
| Timestamp| Timestamp (in milliseconds) representing the start time of the event occurrence for which the ticket 
 was purchased.|


## Payload
```
{
  	"eventID" : "$EventID",
        "price" : "$Price",
        "originalPrice" : "$originalPrice",
        "quantity" : "$Quantity",
        "timestamp" : "$Timestamp",

}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| ok | 200 OK response code is returned. |

## Response Body 
```
{
  "ok": 1
}

```

## Error messages
Some error messages, you might get for an invalid search request.

| Status | Error message | Description |
| ---| ---|--- |
|202| sold_out | Event is sold out.|
|202| ticket_closed| Ticketing has been closed for this event. |
|202| ticket_limit_exceeded | Ticket selection is beyond allowed limit. |
|202| ticket_not_found | One of more ticket(s) are not found. |
|202| ticket_price_invalid | One or more ticket(s) has price mismatch. |
|202| invalid_request | Request has missing information. |
|500| Internal Server Error. |
|400| Bad Request Response. |

