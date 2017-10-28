## 1.1 Fetch Ticket Calculations

## Intent
`fetch_ticket_calculations`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| eventId | MeraEvents ID for an event  | 
| ticketArray | Array of Ticket Json Objects | 
| donateTicketArray | Donations if Any  | 
| discountCode | discountCode if any  |   

## Payload
```
{
    "eventId":$eventId,
    "ticketArray":$ticketArray
    "donateTicketArray":$donateTicketArray,
    "discountCode":$discountCode
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| messages | Status Messages |
| calculationDetails | Price calculations |

## Response Body 
```
{
messages : $messages
calculationDetails : $CalculationDetails
}
```

