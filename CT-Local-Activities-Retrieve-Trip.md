## 1.9 Retrieve Trip

## Intent
`fetch_booking_details`

## Request Params Description
| KEYWORD | DESCRIPTION |
| ---|--- |
| TRIP_ID | Trip id from book itinerary API |
| contactDetails | Object with name and email |
| contactDetails.EMAIL | Email of the user where booking information will be sent |
| contactDetails.NAME | Name of the user |
| PAYMENT_METHOD | Mode of the payment specified by the user |
## Payload
```
{
  	"trip_id": "$TRIP_ID",
  	"$contactDetails":{
  		"email":"$EMAIL",
  		"name":"$NAME"
  	},
  	"payment_method":"$PAYMENT_METHOD"
}
```
## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| TRIP | JSON object with the trip's details |
| TRIP.ACTIVITY | Number of the activities selected |
| TRIP.BOOKING_STATUS | Status of Booking.(Pass/Fail)(P/F) |
| TRIP.CREATED_AT | Time of booking |
| TRIP.CURRENCY | The currency in which the prices of activities are displayed |
| TRIP.END_DATE_TIME | Activities end date and time |
| TRIP.EXPRESS_CHECKOUT | Express Checkout availability.Returns null if not available|
| TRIP.HAS_WALLET_PROMOTION | Wallet promotion availability.Returns null if not available |
| TRIP.HOTEL | Number of hotels for the activity(if exists) |
| TRIP.ITINERARY_ID | Cleartrip ID for generated itinerary ID |
| TRIP.START_DATE_TIME | Activity start date and time |
| TRIP.TRIP_KEY | Cleartrip Key for the trip |
| TRIP.TRIP_NAME | Name of the trip  |
| TRIP.TRIP_REF | Cleartrip Reference for the trip  |
| TRIP.TRIP_TYPE | Type of the trip  |
| TRIP.CONTACT_DETAILS |  Contact details Provided at itinerary creation  |
| TRIP.TRAVELLERS_DETAILS | List of the Travellers  |
| TRIP.ACTIVITIES_BOOKINGS | List of the Activity Locations  |
| TRIP.ACTIVITIES_BOOKINGS.ACTIVITY_INFOS | List of activity Booking related information  |
| TRIP.ACTIVITIES_BOOKINGS.ACTIVITY_ORGANISER_DETAILS | List of details about organizer of the activity  |

## Response Body
```
{  "trip": {
                "activity": $ACTIVITY,
                "amount": "$AMOUNT",
                "booking_status": "$BOOKING_STATUS",
                "created_at": "$CREATED_TIME",
                "currency": "$CURRENCY",
                "end_date_time": "$END_DATE_TIME",
                "express_checkout": $EXPRESS_CHECKOUT,
                "has_wallet_promotion": $HAS_WALLET_PROMOTION,
                "hotel": $HOTEL,
                "itinerary_id": "$ITINERARY_ID",
                "start_date_time": "$START_DATE_TIME",
                "trip_key": $TRIP_KEY,
                "trip_name": "$TRIP_NAME",
                "trip_ref": "$TRIP_REF",
                "trip_type": $TRIP_TYPE,
                 "contact_detail": {
                    "address": "$ADDRESS",
                    "email": "$USER_NAME",
                    "first_name": "$FIRST_NAME",
                    "landline": $LANDLINE,
                    "last_name": "$LAST_NAME",
                    "mobile": "$MOBILE_NUMBER",
                    "title": "$TITLE"
                },
                "travellerDetails": {
                    "ADT": $NO_OF_ADULTS,
                    "CHD": $NO_OF_CHILDREN
                },
                "gst_charged_by_supplier": $GST_CHARGED_BY_SUPPLIER,
                "gst_charged_by_cleartrip": $GST_CHARGED_BY_CLEARTRIP,
                "is_reviewed": ${IS_REVIEWED},
                "activities_bookings": {
                    "address": "$ADDRESS",
                    "children": $NO_OF_CHILDREN,
                    "latitude": "$LATITUDE",
                    "adults":$NO_OF_ADULTS, ,
                    "activity_booking_infos": [
                        {
                            "booking_status": "$BOOKING_STATUS",
                            "pax_info_seq_no": $PAX_INFO_SEQ_NO,
                            "seq_no": $SEQ_NO,
                            "voucher_number": "$VOUCHER_NUMBER",
                            "class_schedules": [

                            ]
                        }
                    ],
                    "activity_organiser_detail": {
                        "first_name": "$FIRST_NAME",
                        "last_name": "$LAST_NAME",
                        "image_url": "$IMAGE",
                        "email": "$USER_NAME",
                        "phone": "$MOBILE_NUMBER"
                    }
                    "inclusions": "$INCLUSIONS",
                    "longitude": "$LONGITUDE"
                }
            }
}
```

## Error messages
Some error messages, you might get an invalid search request. The HTTP response code, in this case, will be 400.

|Status| Error message | Description |
|---| ---|--- |
|400| Missing trip_id | Trip Id is missing |
|400| Booking failed | Booking failed |
