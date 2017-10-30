## 1.5 Fetch Order ID

## Intent
`fetch_order_id`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| eventId | Meraevents ID for an event  |   
| ticketArray | Array of Ticket Json Objects  |
| discountCode | Discount Code if Any|
| referralCode | Referral Code if Any|

## Payload
```
{
    "eventId": $eventId
    "ticketArray": $ticketArray,
    "discountCode": $discountCode,
    "referralCode": $referralCode
  }
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| orderId | Meraevents Generated ID for an order |
| messages | Status Message |

## Response Body 
```
{
"orderId":$orderId,
"messages":$messages
}
```