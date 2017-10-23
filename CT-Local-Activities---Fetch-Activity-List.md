## 1.3 Fetch Activity List

## Intent
`fetching_activities`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_ID | Cleartrip ID for a city  |
| COLLECTION_ID | Cleartrip ID for a Collection  |    

## Payload
```
{
  	"cityId":"$CITY_ID,
  	"collectionId":"$COLLECTION_ID"
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| IMAGE| URL path of the image (Image can be obtained by prefixing "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base url)|
| PRICE | Activity price in requested currency format |
| NAME | Name of the activity |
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
    "name": "$NAME",
    "activityId": $ACTIVITY_ID,
    "variationId": $VARIATION_ID,
    "cityid": "$CITY_ID",
    "locality": "$LOCALITY"
  },
  ...  
]
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| Please specify the city | city-id is missing.|
|400| Please specify the collection-id | collection-id is a required field.|