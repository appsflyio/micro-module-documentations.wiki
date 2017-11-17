## 1.1 Fetch Events List

## Intent
`fetching_events`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| CITY | city name to get list of events|


## Payload
```
{
  	"city" : "$CITY"
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| EVENT_ID | EventsHigh ID for an event |
| CITY | Event City |
| TITLE | Event Title |
| BANNER_IMAGE | Primary Event Image URL |
| EVENT_URL | URL gives complete details about the event|
| UPCOMING_OCCURENCE | List of all upcoming occurrences for the event |
| UPCOMING_OCCURENCE.START_DATE | Start date of an upcoming occurrence of the event with time|
| UPCOMING_OCCURENCE.END_DATE | End date an upcoming occurrence of the event with time |
| UPCOMING_OCCURENCE.TIME_ZONE | Name of the time zone |
| VENUE_NAME | Venue name of the event |
| VENUE_ADDRESS | Venue address of the event |
| LATITUDE | Latitude of the location |
| LATITUDE | Latitude of the location |






| PRICE | A JSON Array of different pricing tiers for an event |
| PRICE.ID | EventsHigh ID of one of the occurrence |
| PRICE.EID | EventsHigh ID of an event |
| PRICE.NAME | Name of the price tier |
| PRICE.CURRENCY | Currency of price. Default is INR |
| PRICE.VALUE | The ticket price value |
| PRICE.DISCOUNT_PCT | The discount percentage. Default is 0 |
| PRICE.DISCOUNT_VALUE | If discount_pct>0, this represents the new ticket price value. |
| PRICE.VALIDITY_START | This price tier is valid from this specified start date |
| PRICE.VALIDITY_END | This price tier is valid till this specified end date |
| PRICE.NOTE | A more descriptive note about the price tier. It is mandatory to display the note when available.|
| PRICE.CAPACITY | Total capacity for this price tier. 0 means capacity is unbounded. Note: capacity does not mean remaining inventory, it means total capacity available |
| PRICE.IS_MULTI | Ignore this field |
| PRICE.IS_INDIVIDUAL | Ignore this field |
| PRICE.DATE | The next upcoming date when this price tier is applicable  |
| PRICE.TIME | The next upcoming time when this price tier is applicable |
| PRICE.ALL_OCCURRENCE | The total occurrences for this event for which this price tier is applicable. Same as price.occurrences.size() |
| PRICE.TIME | The next upcoming time when this price tier is applicable |
| PRICE.OCCURRENCES | List of all date/time occurrences of this event for which this price tier is applicable. |
| BOOKING_URL | Ticketing end point for this event for users to buy tickets |
| BOOKING_ENQUIRY_URL | Any Booking related enquiry for this event for users to buy tickets |


## Response Body 
```

 {
        "event_id": "$EVENT_ID",
        "city" : "$CITY"
        "title": "$TITLE",
        "bannerImage": "$BANNER_IMAGE",
        "eventUrl": "$EVENT_URL",
        "upcoming_occurrences": [
            {
                "startDate": "$START_DATE",
                "endDate": "$END_DATE",
                "timezone": "$TIME_ZONE"
            }
        ],
        "venueName": "$VENUU_NAME",
        "venueAddress": "$VENUE_ADDRESS",
        "latitude": $LATITUDE,
        "longitude": $LON,
        "prices": [
            {
                "ticket_id": $TICKET_ID,
                "ticket_type": "$TICKET_TYPE",
                "ticket_price": $TICKET_PRICE,
                "discounted_price": $DISCOUNTED_PRICE
            }...,
        ]
    }....
]

```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| Please specify the city | city is missing.|