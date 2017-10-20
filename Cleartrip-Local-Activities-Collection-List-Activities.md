#  1.2 Collections List

##  Intent
`fetching_activities_collections`

## Request Params Description
| KEY | DESCRIPTION |
| ---|--- |
| cityName | Name of city |

## Payload
```
{
	"cityName":"$cityName"   
}
```

## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| IMAGE |Image Image link we can use by adding "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base url|
| COUNT | Number of activities available for the relative collection |
| COLLECTION_NAME| Name of the activity collection |
| COLLECTION_ID | Collection ID of the activity collection |
| CITY_ID | Cleartrip city ID |

#### Response Body 
```
[
 {
    "image": "$IMAGE",
    "count": $COUNT,
    "collectionName": "$COLLECTION_NAME",
    "collectionId": $COLLECTION_ID,
    "cityId": $CITY_ID
  },...
]
```

### Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |
| Please specify the city | City is missing. |
 