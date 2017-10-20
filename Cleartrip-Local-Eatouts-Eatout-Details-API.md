# 2.4 Eatout Details

## Intent
`fetch_eatout_details`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_ID | City ID  |
| VARIATION_ID| Selected Variant ID from activity list api |
| ACTIVITY_ID | Selected Activity ID from activity list api  |


###\ Payload
```
{
  	"city_id":"$CITY_ID",
  	"variationId":"$VARIATION_ID",
  	"activityId":"$ACTIVITY_ID"
}

```

## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| ISGSTAPPLICABLE | True or false (true represent GST applicable and false represent GST not applicable) |
| IMAGES | List of image for this activity or variant |
| IMAGES.IMAGE | Image for this activity or variant |
| IMAGES.ORDER_NO | No of the order |
| ACTIVITY_ID | Id of activity |
| CUISINE | Name of cuisine |
| INCLUSIONS | List of inclusions given to the activity |
| ADDRESS | Full activity address information |
| ADDRESS.COUNTRY | Country Name of the activity |
| ADDRESS.ADDRESS_TYPE | Address_type either will be activity address or pickup address of this activity |
| ADDRESS.ADDRESS2 | Secondary if activity exists in more than one place |
| ADDRESS.CITY | City of the activity |
| ADDRESS.ADDRESS1 | Primary address of the actvity |
| ADDRESS.LATITUDE | Latitude of the location of the activity  |
| ADDRESS.STATE | State of the activity  |
| ADDRESS.LONGITUDE | Longitude of the location of the activity  |
| ADDRESS.LOCALITY_NAME | locality name of activity  |
| ONE_LINE_DESCRIPTION | One line description of this activity or variant |
| DRESSCODE | Dress code for the actvity |
| INCLUSIONS | Inclusions for the activity |
| IS_VEG | True or false (true represent veg and false represent nonveg) |
| IS_NON_VEG | True or false (true represent nonveg and false represent veg) |
| MIN_PRICE | Minimun price os the activity |
| VARIATION_ID | This is variant id for for this activity if avaliable else null |
| EATOUT_NAME | Name of the Eatout |
| RATES | List of all rate available for this activity or variant |
| RATES.CHEAPEST_RATES | This is cheapest price we will use to show on ui for adult(adt) , child(chd) and group(un
| RATES.IS_UNIT_TYPE | True or false, true represent this activity is a group activity |
| RATES.RATE_ID | Id of rates |
| RATES.CANCELLATION | List of cancellation policy available |
| RATES.CANCELLATION.CHARGE_TYPE | 1 or 2, 1 represent flat cancellation charge in given currency and 2 represent flat cancellation in %. |
| RATES.CANCELLATION.LEAD_HOUR | From 0 to given hour value |
| RATES.CANCELLATION.VALUE | Cancellation value depends on charge_type currency or percentage |
| RATES.PRICES | List of pricing available for this activity like weekday and weekends price |
| RATES.WHEN | List of time and duration|
| RATES.WHEN.DURATION | Duration of the activity |
| RATES.WHEN.IS_AVALIABLE_TODAY | True or false (true represent actvity is avaliable for current date and false represent activity is not avaliable) |
| RATES.WHEN.EXPAND|True or false (true represent actvity can be expand than the timings and false represent can not expand |
| RATES.WHEN.TIMINGS | Timings of the activity |
| RATES.INCLUSIONS | Inclusions for the activity |
| RATES.RATE_NAME | Name of the rates |

### Response Body 
```
{	
    "isGstApplicable": $IS_GST_APPLICABLE,
    "images": [
        {
            "order_no": "$ORDER_NO",
            "image": "$IMAGE"
        }..],
    "activityId": $ACTIVITY_ID,
    "cuisine": [
        "$CUISINE"
         ...,
      ],
    "oneLineDescription": "$ONE_LINE_DESCRIPTION",
    "inclusions": [$INCLUSIONS],
    "isVeg": $IS_VEG,
    "isNonVeg": $IS_NON_VEG,
    "highlights": [
     $HIGHLIGHTS
      ...,
     ]
    "minPrice": $MINPRICE,
    "rates": [
        {
            "cheapest_rates": {
                "adt": $ADT,
                "unit": $UNIT,
                "chd": $CHD
            },
            "is_unit_type": $IS_UNIT_TYPE,
            "cancellation": [
                {
                    "charge_type": "$CHARGE_TYPE",
                    "rate_id": $RATE_ID,
                    "lead_hour": $LEAD_HOUR,
                    "value": $VALUE
                }
              ...,
            ],
            "rate_id": $RATE_ID,
            "about": [$ABOUT],
            "prices": [$PRICES],
            "when": {
                "duration": "$DURATION",
                "isAvailableToday": $IS_AVALIABLE_TODAY,
                "expand": $EXPAND,
                "timings": "$TIMINGS"
            },
            "inclusions": [$INCLUSIONS],
            "rate_name": "{$RATE_NAME}",
       
        }
    ],
    "variationId": $VARIATION_ID,
    "eatOutName": "$EATOUT_NAME",
    "address": {
        "country": "$COUNTRY",
        "address_type": "$ADDRESS_TYPE",
        "address2": $ADDRESS2,
        "city": "$CITY",
        "address1": "$ADDRESS1",
        "pin_code": "$PINCODE",
        "latitude": "$LATITUDE",
        "state": "$STATE",
        "longitude": "$LONGITUDE",
        "city_id": $CITY_ID,
        "locality_name": "$LOCALITY_NAME"
    },
    "ratings": {$RATINGS}   
}
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

|Status| Error message | Description |
|---| ---|--- |
|400| Please specify the city | city-id is missing.|
|400| Please specify the variant id | variant-id is a required field.|
|400| Please specify the activity id | activity-id is a required field.|
