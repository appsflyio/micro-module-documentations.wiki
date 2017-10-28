## 1.1 Fetch Event Details

## Intent
`fetch_event_details`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| eventId | MeraEvents ID for a event  |   

## Payload
```
{
    "eventId": $eventId
  }
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| IMAGE| URL path of the image (Image can be obtained by prefixing "http://ui.cltpstatic.com/" or 

## Response Body 
```

```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| Please specify the city | city-id is missing.|
|400| Please specify the collection-id | collection-id is a required field.|