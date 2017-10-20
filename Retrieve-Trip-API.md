### 1.9 Retrieve Trip

#### Intent
`fetch_booking_details`

#### Request Params Description
| KEYWORD | DESCRIPTION |
| ---|--- |
| TRIP_ID | trip id from book itinerary api |

#### Payload
```
{
  	"tripid": "${TRIP_ID}"
}
```
### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| TRIP | JSON object with all trip details |
| TRIP.ACTIVITY | Number of the activity |
| TRIP.BOOKING_STATUS | Status of Booking. Either P or F |
| TRIP.CREATED_AT | Booking created time |
| TRIP.CURRENCY | The currency in which the prices of activites are displayed |
| TRIP.END_DATE_TIME | Activity end date and time |
| TRIP.EXPRESS_CHECKOUT | Express Checkout if avaliable else null|
| TRIP.HAS_WALLET_PROMOTION | Wallet promotion if available else null |
| TRIP.HOTEL | Number of hotel for the activity |
| TRIP.ITINERARY_ID | Itinerary Id of the actvity |
| TRIP.START_DATE_TIME | Activity start date and time |
| TRIP.TRIP_KEY | Key of the trip |
| TRIP.TRIP_NAME | Name of the trip  |
| TRIP.TRIP_REF | Reference of the trip  |
| TRIP.TRIP_TYPE | Type of the trip  |
| TRIP.CONTACT_DETAILS | List of the contact details given in previous bookin itinerary  |
| TRIP.TRAVELLERS_DETAILS | List of the Travellers  |
| TRIP.ACTIVITIES_BOOKINGS | List of the Activity Location which is already booked  |
| TRIP.ACTIVITIES_BOOKINGS.ACTIVITY_INFOS | List of activity booking status, voucher number, etc  |
| TRIP.ACTIVITIES_BOOKINGS.ACTIVITY_ORGANISER_DETAILS | List of details about organiser of the activity  |

### Response Body
```
{  "trip": {
                "activity": ${ACTIVITY},
                "amount": "${AMOUNT}",
                "booking_status": "${BOOKING_STATUS}",
                "created_at": "${CREATED_TIME}",
                "currency": "${CURRENCY}",
                "end_date_time": "${END_DATE_TIME}",
                "express_checkout": ${EXPRESS_CHECKOUT},
                "has_wallet_promotion": ${HAS_WALLET_PROMOTION},
                "hotel": ${HOTEL},
                "itinerary_id": "${ITINERARY_ID}",
                "start_date_time": "${START_DATE_TIME}",
                
                "trip_key": ${TRIP_KEY},
                "trip_name": "${TRIP_NAME}",
                "trip_ref": "${TRIP_REF}",
                "trip_type": ${TRIP_TYPE},
             
                "contact_detail": {
                    "address": "${ADDRESS}"",
                    "email": "${USER_NAME}",
                    "first_name": "${FIRST_NAME}",
                    "landline": ${LANDLINE},
                    "last_name": "${LAST_NAME}",
                    "mobile": "${MOBILE_NUMBER}",
                    "title": "${TITLE}"
                },
                "travellerDetails": {
                    "ADT": ${NO_OF_ADULTS},
                    "CHD": ${NO_OF_CHILDREN}
                },
                "gst_charged_by_supplier": true,
                "gst_charged_by_cleartrip": true,
                "is_reviewed": false,
                "activities_bookings": {
                    "address": "${ADDRESS}",
                    "children": ${NO_OF_CHILDREN},
                    "latitude": "${LATITUDE}",
                    "adults":${NO. OF ADULTS}, ,
                    "activity_booking_infos": [
                        {
                            "booking_status": "${BOOKING_STATUS}",
                            "pax_info_seq_no": ${PAX_INFO_SEQ_NO},
                            "seq_no": ${SEQ_NO},
                            "voucher_number": "${VOUCHER_NUMBER}",
                            "class_schedules": [

                            ]
                        }
                    ],
                    "activity_organiser_detail": {
                        "first_name": "${FIRST_NAME}",
                        "last_name": "${LAST_NAME}",
                        "image_url": "${IMAGE}",
                        "email": "${USER_NAME}",
                        "phone": "${MOBILE_NUMBER]"
                    }
                    "inclusions": "${INCLUSIONS}",
                    "longitude": "${LONGITUDE}"
                }
            }
}
```

### Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |
| Booking failed | Booking failed |
