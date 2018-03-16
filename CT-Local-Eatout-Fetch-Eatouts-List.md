## 2.3 Fetch Eatouts List

## Intent
`fetch_eatouts`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_ID | City ID  |
| COLLECTION_ID | Collection ID from collection list API |    

### Payload
```
{
  	"city_id":"$CITY_ID,
  	"collection_id":"$COLLECTION_ID"
}
```
### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CHAIN_IMAGE| URL path of the image (Image can be obtained by prefixing "http://ui.cltpstatic.com/" or "http://apistaging.cleartrip.com/" as base URL) |
| PRICE | Eatout price in requested currency format |
| CHAIN_NAME | Name of an eat out |
| RATING | Rating of eat out |
| VARIATION_ID | Cleartrip ID of the variant |
| CITY_ID | Cleartrip ID of the city |
| LOCALITY | locality name of eat out |
| VARIANTS | List of Variants of eat out |
| VARIANTS.IMAGE | URL path of the image of Variants|
| VARIANTS.PRICE | Price of Variants of an eat out |
| VARIANTS.NAME | Name of Variants of an eat out |
| VARIANTS.CUISINE | List of cuisines in variant |
| VARIANTS.VARIATION_ID | Cleartrip ID of the Variant.|
| WEB_URL | Cleartrip website page for eatout list |
| EATOUT_DETAIL_URL | Cleartrip website page for eatout details page |

### Response Body 
```
[
   {
    "chain_image": "$CHAIN_IMAGE",
    "price": $PRICE,
    "chain_name": "$CHAIN_NAME",
    "activity_id": $ACTIVITY_ID,
    "rating": "$RATING",
    "city_id": "$CITY_ID",
    "locality": "$LOCALITY",
    "variants": [
      {
        "image": "$IMAGE",
        "price": $PRICE,
        "variation_name": "$NAME",
        "cuisine": [
          "$CUISINE"
        ],
        "variation_id": $VARIATION_ID,
         "eatout_detail_url": "$EATOUT_DETAIL_URL"
      }
    ]
  },
 ....
{
   "web_url": "$WEB_URL"
}]
```

## Error messages
Some error messages, you might get an invalid search request. The HTTP response code, in this case, will be 400.

|Status| Error message | Description |
|---| ---|--- |
|400| city_id & collection_id are required field | city_id and collection_id are missing |
|400| collection_id is required field | collection_id is missing.|
|400| city_id is required field | city_id is missing.|
