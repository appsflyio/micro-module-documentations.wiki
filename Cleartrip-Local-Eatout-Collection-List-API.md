# 2.2 Collections List

## Intent
`fetch_eatout_collections`

## Request Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CITY_NAME | Name of city |

#### Payload
```
{
	"cityName":"$CITY_NAME"   
}
```

## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| IMAGE |Image Image link we can use by adding "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base url|
| COUNT | Number of activities available for this collections |
| COLLECTION_NAME| Name of the collection |
| COLLECTION_ID | Collection id of the collection |
| CITY_ID | Id of the city |

#### Response Body 
```
[
 {
    "image": "$IMAGE",
    "count": $COUNT,
    "collectionName": "$COLLECTION_NAME",
    "collectionId": $COLLECTION_ID,
    "cityId": $CITY_ID
  }...
]
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

|Status| Error message | Description |
|---| ---|--- |
|400| Please specify the city | City is missing. |
 