## 1.7 Create Itinerary

## Intent

`create_activity_itinerary`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| itinerary_data | Object with required itinerary data |
| itinerary_data.DATE | Date of the activity  |
| itinerary_data.ACTIVITY_ID | Cleartrip ID for the activity |
| itinerary_data.PRICING | Pricing type (adults / children / units) |
| itinerary_data.NO_OF_CHILDREN | No of adults |
| itinerary_data.NO_OF_ADULTS | No of children |
| itinerary_data.NO_OF_UNITS| No of units |
| itinerary_data.RATE_ID | Cleartrip ID for rate (In response of activity Details) |
| itinerary_data.VARIANTION_ID |Cleartrip ID for the variant  |
| itinerary_data.SCR | Currency of country ex -  INR (India) |
| itinerary_data.SCT | City initials ex-IN (India) |
| itinerary_data.WEB_URL | Cleartrip website page for create Itinerary |

## Payload
```
{
  "$itinerary_data":{
  		 "date":"$DATE",
		 "activity_id":$ACTIVITY_ID,
		 "pricing":"$PRICING",
		 "rate_id":$RATE_ID,
		 "variantion_id":$VARIANTION_ID,
		 "scr":"$SCR",
		 "sct":"$SCT",
		 "no_of_children":$NO_OF_CHILDREN,
		 "no_of_adults":$NO_OF_ADULTS,
                 "web_url": "$WEB_URL"

  	}
}
```
### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| CRC | Currency in which the activity price is displayed |
| DUR_H | Activity duration in hours |
| DUR_M | Activity duration in mins |
| DUR_D | Activity duration in days |
| TT | Total tax on this activity |
| ITINERARY_ID | Cleartrip ID for itinerary generated |
| START_TIME | Start time of this activity |
| END_TIME | End time of this activity |
| TOT | Total price of this activity |
| DISPLAY_NAMES | Display name for this activity |


## Response Body
```
{
	bf : "$BF",
	ItineraryId : "$ITINERARY_ID",
	tot : "$TOT",
	end_time : "$END_TIME",
	start_time : "$START_TIME",
	tt : "$TT",
	dur_m : "$DUR_M",
	dur_d : "$DUR_D",
	dur_h : "$DUR_H",
	crc : "$CRC",
	displayNames : "$DISPLAY_NAMES"
}
 ```

## Error messages
Some error messages, you might get an invalid search request. The HTTP response code, in this case, will be 400.

| Status| Error message | Description |
| --- | ---|--- |
| 400 | Fields are missing | If request params are missing |
| 400 | Date is required field | Date is missing |
| 400 | Missing activity_id | Activity id is missing |
| 400 | One of the parameters adults or children is required | no_of_children or no_of_adults is missing|
| 400 | Missing pricing category | Pricing is missing  |
| 400 | Missing rate_id | Rate id is missing |
| 400 | Missing variantion_id | Variant id is missing |
