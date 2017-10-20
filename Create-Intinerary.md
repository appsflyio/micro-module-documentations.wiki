### 1.7 Create Itinerary

#### Intent

`create_activity_itinerary`

#### Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| ITINERARY_DATA | Object with required itinerary data |
| ITINERARYDATA.DATE | Date of the activity  |
| ITINERARYDATA.ACTIVITY_ID | Cleartrip ID for the activity |
| ITINERARYDATA.PRICING | Pricing type (adults / children / units) |
| NO_OF_CHILDREN/ NO_OF_ADULTS / NO_OF_UNITS | No of (adults / children / units) |
| ITINERARYDATA.RATEID | Cleartrip ID for rate (In response of activity Details) |
| ITINERARYDATA.VARIANTID |Cleartrip ID for the variant  |
| ITINERARYDATA.SCR | Currency of country ex -  INR (India) |
| ITINERARYDATA.SCT | City initials ex - IN (India) |

### Payload
```
{
  "itineraryData":{
  		 "date":"${DATE}",
		 "activityId":${ACTIVITY_ID},
		 "pricing":"${PRICING}",
		 "rateId":${RATEID},
		 "variantId":${VARIANTID},
		 "scr":"${SCR}",
		 "sct":"${SCT}",
		 "noOfChildren":${NO_OF_CHILDREN},
		 "noOfAdults":${NO_OF_ADULTS}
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


### Response Body
```
{
	bf : "${BF}",
	ItineraryId : "${ITINERARY_ID}",
	tot : "${TOT}",
	end_time : "${END_TIME}",
	start_time : "${START_TIME}",
	tt : "${TT}",
	dur_m : "${DUR_M}",
	dur_d : "${DUR_D}",
	dur_h : "${DUR_H}",
	crc : "${CRC}",
	displayNames : "${DISPLAY_NAMES}"
}
 ```

### Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |
| Please specify the date | Date is required |
| Please specify the activity id | Missing activity id |
| Please specify the pricing | Missing pricing |
| Please specify the rate id | Missing rate id |
| Please specify the variant id | Missing variant id |
