# 2.3 Restaurants List

## Intent
`fetch_eatout_restaurants`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_ID | City ID  |
| COLLECTION_ID | Collection ID from collection list API |    

### Payload
```
{
  	"cityId":"$CITY_ID,
  	"collectionId":"$COLLECTION_ID"
}
```
### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CHAIN_IMAGE|Image link we can use by adding "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base url |
| PRICE | Activity price in requested currency format |
| CHAIN_NAME | Name of the activity |
| RATING | Rating of activity |
| VARIATION_ID | Id of variant |
| CITY_ID | Id of the city |
| LOCALITY | locality name of activity |
| VARIANTS | List of Variats of activity |
| VARIANTS.IMAGE | Image of Variats of activity |
| VARIANTS.PRICE | Price of Variats of activity |
| VARIANTS.NAME | Name of Variats of activity |
| VARIANTS.CUISINE | List of cuisines in variant |
| VARIANTS.VARIATION_ID | Variant Id of the Variant.  |

### Response Body 
```
[
   {
    "chain_image": "$CHAIN_IMAGE",
    "price": $PRICE,
    "chainName": "$CHAIN_NAME",
    "activityId": $ACTIVITY_ID,
    "rating": "$RATING",
    "cityId": "$CITY_ID",
    "locality": "$LOCALITY",
    "variants": [
      {
        "image": "$IMAGE",
        "price": $PRICE,
        "name": "$NAME",
        "cuisine": [
          "$CUISINE"
        ],
        "variationId": $VARIATION_ID
      }
    ]
  }....
]
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |
| Please specify the city | city-id is missing.|
| Please specify the collection-id | collection-id is a required field.|
