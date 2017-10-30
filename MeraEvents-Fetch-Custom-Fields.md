## 1.4 Fetch Custom Fields

## Intent
`fetch_custom_fields`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| orderId | MeraEvents ID for an order  |   

## Payload
```
{
    orderId = $orderId
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| id | Meraevents Id for an event |
| ticketName | Name of the ticket |
| formFields | Custom Fields of a user for an event |
| customFieldValues  | Custom field Values |
| messages | Status Messages |

## Response Body 
```
customFields {
id : $id
ticketName : $ticketName
formFields : $formFields
customFieldValues  : $customFieldValues
messages : $messages
}
```

