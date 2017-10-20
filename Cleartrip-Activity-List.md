### 1.3 Activity List

#### Intent
`fetch_activity`

#### Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_ID | City ID  |
| COLLECTION_ID | Collection ID from collection list API |    

### Payload
```
{
  	"cityId":"${CITY_ID},
  	"collectionId":"${COLLECTION_ID}"
}
```
### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| IMAGE|Image Image link we can use by adding "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base url |
| PRICE | Activity price in requested currency format |
| NAME | Name of the activity |
| ACTIVITY_ID | Id of activity |
| VARIATION_ID | Id of variant |
| CITY_ID | Id of the city |
| LOCALITY | locality name of activity |

### Response Body 
```
[
   {
    "image": "${IMAGE}",
    "price": ${PRICE},
    "name": "${NAME}",
    "activityId": ${ACTIVITY_ID},
    "variationId": ${VARIATION_ID},
    "cityid": "${CITY_ID}",
    "locality": "${LOCALITY}"
  }...  
]
```

### Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |
| Please specify the city | city-id is missing.|
| Please specify the collection-id | collection-id is a required field.|