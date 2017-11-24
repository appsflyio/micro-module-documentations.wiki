## 1.3 Fetch Activity List

## Intent
`fetch_activities`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_ID | Cleartrip ID for a city  |
| COLLECTION_ID | Cleartrip ID for a Collection  |    

## Payload
```
{
  	"city_id":"$CITY_ID,
  	"collection_id":"$COLLECTION_ID"
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| IMAGE| URL path of the image (Image can be obtained by prefixing "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base url)|
| PRICE | Activity price in requested currency format |
| ACTIVITY_NAME | Name of the activity |
| ACTIVITY_ID |Cleartrip ID for an activity |
| VARIATION_ID | Cleartrip ID for a variant |
| CITY_ID | Cleartrip ID for a city |
| LOCALITY | locality name of the activity |

## Response Body 
```
[
   {
    "image": "$IMAGE",
    "price": $PRICE,
    "activity_name": "$NAME",
    "activity_id": $ACTIVITY_ID,
    "variation_id": $VARIATION_ID,
    "city_id": "$CITY_ID",
    "locality": "$LOCALITY"
  },
  ...  
]
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| city_id & collection_id are required field | city_id and collection_id are missing |
|400| collection_id is  required field | collection_id is missing.|
|400| city_id is  required field | city_id is is missing.|