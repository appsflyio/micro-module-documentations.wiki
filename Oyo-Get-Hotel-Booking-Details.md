
## 1.5 Get Hotel Booking Details

## Intent
`hotel_booking_details`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| bookingid | Oyo Id for Booking |

## Payload
```
{
    "bookingid":$bookingid
  }
```

## Response Params Description
```
{
    "id": $id,
    "checkin": "$checkin",
    "checkout": "$checkin",
    "invoice": "$invoice",
    "no_of_guest": $no_of_guest,
    "roomCount": $roomCount,
    "final_amount": $final_amount,
    "status": "$status",
    "guest_name": "$guest_name",
    "guest_phone": "$guest_phone",
    "guest_email": "$guest_email",
    "country_name": "$country_name",
    "currency_symbol": "$currency_symbol",
    "external_reference_id": "$external_reference_id"
}
```

| Response Key | Description |
| ---|--- |
| Confirm Booking | Confirmed Booking |  
| Checked In | Checked In booking |
| Checked Out | Checked Out Booking |
| Cancelled Booking | Cancelled Booking |
| No Show | Booking guest did not turn up on checkin date |
| Provisional Booking | (valid for 10 minutes from booking creation) |
| Void Booking | Auto Cancelled provisional booking. |













## Response Body 
```
{
  "id": 1181859,
  "checkin": "2015-12-06",
  "checkout": "2015-12-07",
  "invoice": "MGVX3258",
  "no_of_guest": 2,
  "roomCount": 1,
  "status": "Confirm Booking",
  "guest_name": "Abc",
  "country_name": "India",
  "currency_symbol": "₹",
  "cancellation_charge": 0
}
```




