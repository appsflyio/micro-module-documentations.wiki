## 1.3 Fetch Available Seats

## Intent
`bus_chart`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| FROM_CITY_ID | pick-up city name|
| TO_CITY_ID | destination city name|
| JOURNEY_DATE | date of the journey|
| ROUTE_BUS_ID | route Id of bus|

## Payload
```
{
  	"fromCityId" : "$FROM_CITY_ID",
        "toCityId" : "$TO_CITY_ID",
        "journeyDate" : "$JOURNEY_DATE",
        "routeBusId" : "$ROUTE_BUS_ID",
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| CHART_LAYOUT | Object which the information about the layout of the seats available |
| CHART_LAYOUT.INFO | Object gives the information about the total count of the seats and layout|
| CHART_LAYOUT.INFO.TOTAL_SEMI_SLEEPER | Total number of the semi sleeper seats |
| CHART_LAYOUT.INFO.TOTAL_SLEEPER | Total number of the sleeper seats |
| CHART_LAYOUT.INFO.TOTAL_SEATER | Total number of the seaters |
| CHART_LAYOUT.INFO.TOTAL_SEATES  | Total number of the seates |
| CHART_LAYOUT.INFO.DECKS | Total number of decks available |
| CHART_LAYOUT.INFO.LOWER | Object gives the maximum number of columns and rows in the lower deck |
| CHART_LAYOUT.INFO.LAYOUT_NAME | Name of the layout name |
| CHART_LAYOUT.LAYOUT | Object containing the lower and upper deck information |
| CHART_LAYOUT.LAYOUT.LOWER | Object which has all the information about lower deck seats available |
| UPCOMING_OCCURENCE.SINGLE_OCCURENCE | Count of single occurrence of the event |
| UPCOMING_OCCURENCE.TIME_ZONE | Name of the time zone |
| UPCOMING_OCCURENCE.ENABLE_TICKETING | True or False (True represents ticket can be enable and false represents ticket cannot be enable) |
| URL | URL gives complete details about the event|
| CATS | JSON Array of list of categories associated with this event |
| VENUE | Event Venue JSON Object. Includes venue name, address, latitude, longitude, and city|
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
| CHART_LAYOUT | Object which the information about the layout of the seats available |
| CHART_LAYOUT.INFO | Object gives the information about the total count of the seats and layout|
| CHART_LAYOUT.INFO.TOTAL_SEMI_SLEEPER | Total number of the semi sleeper seats |
| CHART_LAYOUT.INFO.TOTAL_SLEEPER | Total number of the sleeper seats |
| CHART_LAYOUT.INFO.TOTAL_SEATER | Total number of the seaters |
| CHART_LAYOUT.INFO.TOTAL_SEATES  | Total number of the seates |
| CHART_LAYOUT.INFO.DECKS | Total number of decks available |
| CHART_LAYOUT.INFO.LOWER | Object gives the maximum number of columns and rows in the lower deck |
| CHART_LAYOUT.INFO.LAYOUT_NAME | Name of the layout name |
| CHART_LAYOUT.LAYOUT | Object containing the lower and upper deck information |
| CHART_LAYOUT.LAYOUT.LOWER | Object which has all the information about the lower deck |
| CHART_LAYOUT.LAYOUT.LOWER.SEQ_NO | Sequence number of the lower deck seat |
| CHART_LAYOUT.LAYOUT.LOWER.ROW | Row of the lower deck  |
| CHART_LAYOUT.LAYOUT.LOWER.COL | Column of the lower deck |
| CHART_LAYOUT.LAYOUT.LOWER.WIDTH | Width of the lower deck |
| CHART_LAYOUT.LAYOUT.LOWER.HEIGHT | Height of the lower deck |
| CHART_LAYOUT.LAYOUT.LOWER.SEAT_TYPE | Type of the seat. Seat Type can be 1.Seating 2.Sleeper 3.Semi Sleeper |
| CHART_LAYOUT.LAYOUT.UPPER | Object which has all the information about the upper deck |
| CHART_LAYOUT.LAYOUT.UPPER.SEQ_NO | Sequence number of the lower deck seat |
| CHART_LAYOUT.LAYOUT.UPPER.ROW | Row of the lower deck  |
| CHART_LAYOUT.LAYOUT.UPPER.COL | Column of the lower deck |
| CHART_LAYOUT.LAYOUT.UPPER.WIDTH | Width of the lower deck |
| CHART_LAYOUT.LAYOUT.UPPER.HEIGHT | Height of the lower deck |
| CHART_LAYOUT.LAYOUT.UPPER.SEAT_TYPE | Type of the seat. Seat Type can be 1.Seating 2.Sleeper 3.Semi Sleeper |
| CHART_SEATS | Contains all seat_no of the Layout. ChartSeats is an array. A seat’s seat_no which is string, can be get using seq_no like this seat_no = ChartLayout.ChartSeats[seq_no] |
| SEAT_STATUS.STATUS | Status of the seats it can be 
0: Not Available 
1: Available for all
2: Available only for male
3: Available only for female
-2: Booked by male
-3: Booked by female|



  "chartSeats": {
      "Seats": [
        $SEATS...,
      ]
    },
    "seatsStatus": {
      "Status": [
         $SEAT_STATUS...,
      ],
      "Fares": [
        [
          $TOTAL_FARE,
          $BASE_FARE,
          0,
          0,
          0,
          0
        ]...,
      ],
      "UniqFares": [
        $UNIQ_FARES
      ],
      "profiler": "$PROFILWR"
    },
    "pickups": [
      {
        "Contact": "$CONTACT",
        "Landmark": "$LANDMARK",
        "Address": "$ADDRESS",
        "PickupTime": "$PICKUP_TIME",
        "PickupArea": "$PICKUP_AREA",
        "PickupName": "$PICKUP_NAME",
        "PickupCode": "$PICKUP_CODE"
      }...,
    ],
    "dropoffs": [
      {
        "Contact": "$CONTACT",
        "Landmark": "$LANDMARK",
        "Address": "$ADDRESS",
        "DropoffTime": "$DROPOFF_TIME",
        "DropoffArea": "$DROPOFF_AREA",
        "DropoffName": "$DROPOFF_NAME",
        "DropoffCode": "$DROPOFF_CODE"
      }
    ],
    "availSeats": {
      "Upper": $UPPER,
      "Lower": $LOWER
    }
  }
]



 contains all seat_no of the Layout. ChartSeats is an array. A seat’s seat_no which is string, can be get using seq_no like this



| CHART_LAYOUT.LAYOUT.UPPER | Object which has all the information about the upper deck |





[
  {
    "chartLayout": {
      "Info": {
        "TotalSleeper": $TOTAL_SLEEPER ,
        "TotalSemiSleeper": $TOTAL_SEMI_SLEEPER
        "TotalSeater": $TOTAL_SEATER,
        "TotalSeats": $TOTAL_SEATES,
        "Decks": $DECKS,
        "Lower": {
          "MaxRows": $MAX_ROWS,
          "MaxCols": $MAX_COLUMNS
        },
        "Upper": {
          "MaxRows": $MAX_ROWS,
          "MaxCols": $MAX_COLUMNS
        },
        "LayoutName": "$LAYOUT_NAME"
      },
      "Layout": {
        "Lower": [
          [
            $SEQ_NO,
            $ROW,
            $COL,
            $WIDTH,
            $HEIGHT,
            $SEAT_TYPE
          ] ...,
        ],
        "Upper": [
          [
            $SEQ_NO,
            $ROW,
            $COL,
            $WIDTH,
            $HEIGHT,
            $SEAT_TYPE
          ]..,
        ]
      }
    },
    "chartSeats": {
      "Seats": [
        $SEATS...,
      ]
    },
    "seatsStatus": {
      "Status": [
         $SEAT_STATUS...,
      ],
      "Fares": [
        [
          $TOTAL_FARE,
          $BASE_FARE,
          0,
          0,
          0,
          0
        ]...,
      ],
      "UniqFares": [
        $UNIQ_FARES
      ],
      "profiler": "$PROFILWR"
    },
    "pickups": [
      {
        "Contact": "$CONTACT",
        "Landmark": "$LANDMARK",
        "Address": "$ADDRESS",
        "PickupTime": "$PICKUP_TIME",
        "PickupArea": "$PICKUP_AREA",
        "PickupName": "$PICKUP_NAME",
        "PickupCode": "$PICKUP_CODE"
      }...,
    ],
    "dropoffs": [
      {
        "Contact": "$CONTACT",
        "Landmark": "$LANDMARK",
        "Address": "$ADDRESS",
        "DropoffTime": "$DROPOFF_TIME",
        "DropoffArea": "$DROPOFF_AREA",
        "DropoffName": "$DROPOFF_NAME",
        "DropoffCode": "$DROPOFF_CODE"
      }
    ],
    "availSeats": {
      "Upper": $UPPER,
      "Lower": $LOWER
    }
  }
]
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| Please specify the city | city is missing.|