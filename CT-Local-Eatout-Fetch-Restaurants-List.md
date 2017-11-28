## 2.3 Fetch Restaurants List

## Intent
`fetch_restaurants_collections`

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
| CHAIN_IMAGE| URL path of the image (Image can be obtained by prefixing "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base url) |
| PRICE | Eatout price in requested currency format |
| CHAIN_NAME | Name of an eatout |
| RATING | Rating of eatout |
| VARIATION_ID | Cleartrip ID of the variant |
| CITY_ID | Cleartrip ID of the city |
| LOCALITY | locality name of eatout |
| VARIANTS | List of Variats of eatout |
| VARIANTS.IMAGE | URL path of the image of Variants|
| VARIANTS.PRICE | Price of Variants of an eatout |
| VARIANTS.NAME | Name of Variants of an eatout |
| VARIANTS.CUISINE | List of cuisines in variant |
| VARIANTS.VARIATION_ID | Cleartrip ID of the Variant.  |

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
  },
 ....
]
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

|Status| Error message | Description |
|---| ---|--- |
|400| Please specify the city | city-id is missing.|
|400| Please specify the collection-id | collection-id is a required field.|
