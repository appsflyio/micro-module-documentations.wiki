### 1.4 Activity Details

#### Intent
`fetch_activity_details`

#### Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY_ID | City ID  |
| VARIATION_ID | Selected variant id of the activity list api |  

### Payload
```
{
  	"cityId":"${CITY_ID},
  	"variationId":"${VARIATION_ID}"
}

```

### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| IS_GST_APPLICABLE | True or false (true represent GST applicable and false represent GST not applicable) |
| IMAGES | List of image for this activity or variant |
| IMAGES.IMAGE | Image for this activity or variant |
| IMAGES.ORDER_NO | No of the order |
| ACTIVITY_ID | Id of activity |
| ACTIVITY_NAME |Name of activity |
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
| CHILD_AGE_RESTRICTION | Minimum age of the child for entry  |
| DESCRIPTION | Full description of this activity or variant |
| SINGLE_LINE_DESCRIPTION | One line description of this activity or variant |
| RATINGS.BAD | Array of bad ratings |
| RATINGS.GOOD | Array of good ratings |
| RATINGS.AVG_RATING | Average of the overall ratings |
| RATINGS.RATINGS_COUNT | Total number of the ratings |
| RATINGS.REVIEW_COUNT | Total no of reviews |
| RATINGS.REVIEW | Array of review |
| PUBLISHED_TIME | Date and time of the activity published |
| MEETINGPOINT | Meeting point of the activity if avaliable else null |
| PICKUP_POINTS | Pickup points of the activity if avaliable else null |
| OPEN_ACTIVITY | True or false (true represent unschedule activity and false represent schedule activity) |
| DRESSCODE | Dress code for the actvity |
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
| RATES.ORDER | Order of the rates |
| RATES.ABOUT | About the rates |
| HIGHLGHTS | List of highlights for an activity |
| MIN_PRICE | Minimun price os the activity |
| VARIATION_ID | This is variant id for for this activity if avaliable else null |
| GROUP_ACTIVITY | True or false (true represent actvity is group activity  and false represent activity is not group activity)|

### Response Body 
```
{
	"isGstApplicable": ${IS_GST_APPLICABLE},
	"images": [{
      		"order_no": "${ORDER_NO}",
      		"image": "${IMAGE}"
   	}..],
	"activityId": ${ACTIVITY_ID},
  	"activityName": "${ACTIVITY_NAME}",
	"inclusions": [
        		"${INCLUSIONS}",...
		      ],
        "address": {
        	   "country": "${COUNTRY}",
       		   "address_type": "${ADDRESS_TYPE}",
        	   "address2": "${ADDRESS2},
        	   "city": "${CITY}",
        	   "address1": "${ADDRESS1}",
        	   "pin_code": "${PINCODE]",
                   "latitude": "${LATITUDE}",
                   "state": "${STATE}",
                   "longitude": "${LONGITUDE}",
        	   "city_id": ${CITY_ID},
                   "locality_name": "${LOCALITY_NAME}"
    },
    "childAgeRestriction": "${CHILD_AGE_RESTRICTION}",
    "description": "${DESCRIPTION}"
    "singleLineDescription": "${SINGLE_LINE_DESCRIPTION]",
    "ratings": {
        "bad": [],
        "review": ${REVIEW},
        "avg_rating": ${AVG_RATING},
        "ratings_count": ${RATINGS_COUNT},
        "good": [],
        "reviews_count": ${REVIEW_COUNT}
    },
     "publishedTime": "${PUBLISHED_TIME}",
    "meetingPoint": ${MEETING_POINT},
    "pickUpPoints": ${PICKUP_POINTS},
    "open_activity": ${OPEN_ACTIVITY},
    "dressCode": [
    	${DRESSCODE}...],
    "rates": [
        {
            "cheapest_rates": {
                "adt": ${ADT},
                "unit": ${UNIT},
                "chd": ${CHD}
            },
            "is_unit_type": false,
            "cancellation": [
                {
                    "charge_type": "${CHARGE_TYPE}",
                    "rate_id": ${RATE_ID},
                    "lead_hour": ${LEAD_HOUR},
                    "value": ${VALUE}
                }...,
            ],
            "rate_id": ${RATE_ID},
            "about": [${ABOUT}],
            "prices": [${PRICES}],
            "when": {
                "duration": "${DURATION}",
                "isAvailableToday": ${IS_AVALIABLE_TODAY},
                "expand": ${EXPAND},
                "timings": "${TIMINGS}"
            },
            "inclusions": [${INCLUSIONS}],
            "rate_name": "{${RATE_NAME}}",
            "order": ${ORDER}
        }
    ],
    "highlights": [${HIGHLIGHTS}...,
    ],
    "minPrice": ${MIN_PRICE},
    "variationId": ${VARIATION_ID},
    "groupActivity": ${GROUP_ACTIVITY}    
}
```

### Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |

| Please specify the city | city-id is missing.|
| Please specify the variant id | variant-id is a required field.|
