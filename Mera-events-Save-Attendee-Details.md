## 1.1 Save Attendee Details

## Intent
`save_attendee_details`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| orderId | MeraEvents Id for an order  | 
| custom field array | Array with custom fields related to user | 
  
## Payload
```
{
    orderId=$orderId
    customfieldarray=$customfieldarray
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| status | Status Messages |
| statusCode | Status Code |
| response | response |
| seatingLayout | Seating Status Layout |
| totalPurchaseAmount | Total Purchase Amount |
| orderId | MeraEvents Id for an order |
| userDetails | Details of user |
| eventSignupId | MeraEvents ID for a signup |
| addressStr | Email address |


## Response Body 
```
{
status : $status
statusCode : $statusCode
response : $response
seatingLayout : $seatingLayout
totalPurchaseAmount : $totalPurchaseAmount
orderId : $orderId
userDetails : $userDetails
eventSignupId : $eventSignupId
addressStr : $addressStr
}
```

