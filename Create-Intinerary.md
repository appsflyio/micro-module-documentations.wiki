### 1.7 Create Itinerary

#### Intent

`create_itinerary`

#### Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| ITINERARY_DATA | Object with Itinerary Data |
| ITINERARYDATA.DATE | Date  |
| ITINERARYDATA.ACTIVITY_ID | Activity ID |
| ITINERARYDATA.PRICING | Pricing type |
| NO_OF_CHILDREN/ NO_OF_ADULTS / NO_OF_UNITS | No of adults / children / units |
| ITINERARYDATA.RATEID | rate_id |
| ITINERARYDATA.VARIANTID | Variant ID  |
| ITINERARYDATA.SCR | Currency of city ex -  INR (india) |
| ITINERARYDATA.SCT | City initials ex - IN (india) |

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
| CRC | Currency in which the activity price are display. |
| DUR_H | Activity duration in hour |
| DUR_M | Activity duration in mins |
| DUR_D | activity duration in day |
| TT | Total tax on this activity |
| ITINERARY_ID | Itinerary id of this activity |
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
