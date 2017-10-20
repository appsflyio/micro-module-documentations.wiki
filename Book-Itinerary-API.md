### 1.8 Book Itinerary

#### Intent
`confirm_booking`

#### Request Params Description
| KEYWORD | DESCRIPTION |
| ---|--- |
| USER_DETAILS | Id of the created user details |
| TITLE | User Title Ex: Mr or Ms or Mrs |
| FIRS_TNAME | User's first name |
| LAST_NAME | User's last name |
| USER_NAME | User's email. Booking confirmation will be sent to this email |
| MOBILE_NUMBER | User's mobile number. SMS Confirmation will be sent to this mobile number |
| BOOKING_REF | Any booking reference value from your end to map with our details |

#### Payload
```
{
  "user_details":{
  	 	"title" : "${TITLE}",
		"firstName": "${FIRST_NAME}",
		"lastName" : "${LAST_NAME}",
		"userName" : "${USER_NAME}",
		"mobileNumber" : "${MOBILE_NUMBER}",
		"bookingRef" : "${BOOKING_REF}"
  }
  
}
```
### Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| trip | JSON object with all trip details |

### Response Body
```
{“success”:
 	{
	“trip_id”:“${TRIP_ID}”,
	“voucher_no”:“${VOUCHER_NO}”
	}
}
```

### Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Error message | Description |
| ---|--- |
| Booking failed | Booking failed |
