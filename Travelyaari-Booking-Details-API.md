## 1.7 Booking Details

## Intent
`booking_details`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| PNR | PNR number for the journey|
| TICKET_NO | Ticket number for the journey|

## Payload
```
{
        "PNR”:”$PNR”,
        "TicketNo”:”$TICKET_NO” 
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| IS_CANCELLED | True or false. True represents the seat is cancelled or not|
| REFUND_AMOUNT | Amount that is refunded once seat is cancelled |
| TOTAL_FARE | Total fare for the journey |
| PICKUP_INFO | Object represents the pickup details |
| PICKUP_INFO.ADDRESS | Pickup address of the customer |
| PICKUP_INFO.PHONE  | Phone number of the pickup-assistant |
| PICKUP_INFO.LANDMARK | Landmark for the pickup address |
| PICKUP_INFO.PICKUP_NAME | Name of the pickup assistant |
| PASSENGERS | Object gives the passenger details |
| PASSENGERS.IS_AC_SEAT | Describes whether type of seat is ac or non-Ac |
| PASSENGERS.AGE | Passenger age |
| PASSENGERS.FARE | Fare paid by the passenger |
| PASSENGERS.SEAT_TYPE | Type of seat selected by passenger |
| PASSENGERS.SEAT_NO | Seat number for the journey |
| PASSENGERS.GENDER | Gender of the passenger |
| PASSENGERS.NAME | Name of the passenger |
| CONTACT_INFO | Information Array about contact details of passenger |
| CONTACT_INFO.MOBILE | Mobile number of passenger |
| CONTACT_INFO.PHONE  | Phone Number of passenger |
| CONTACT_INFO.EMAIL | Email info of passenger |
| CONTACT_INFO.CUSTOMER_NAME | Name of passenger |
| BOOKING_DATE | Booking date of journey |
| BUS_TYPE_NAME | Name of bus type |
| DEPARTURE_DATE_TIME | Departure time and date of journey |
| ARRIVAL_DATE_TIME | Arrival time and date |
| TO_CITY_NAME | To city name |
| FROM_CITY_NAME | From city name  |
| COMPANY_NAME | Company name |
| TICKET_NO | Ticket number |
| PNR_NO | PNR Number |

## Response Body 
```
{
        "IsCancelled": $IS_CANCELLED,
        "RefundAmount": $REFUND_AMOUNT,
        "TotalFare": $TOTAL_FARE,
        "TotalSeats": $TOTAL_SEATS,
        "PickupInfo": {
            "PickupTime": “$PICKUP_TIME”,
            "Address": “$ADDRESS”,
            "Phone": “$PHONE”,
            "Landmark": “$LANDMARK”,
            "PickupName": “$PICKUP_NAME”
        },

        "Passengers": [
            {
                "IsAcSeat": $IS_AC_SEAT,
                "Age": $AGE,
                "Fare": $FARE,
                "SeatType": “$SEAT_TYPE”,
                "SeatNo": “$SEAT_NO”,
                "Gender": “$GENDER”,
                "Name": “$NAME”
            },...
        ],

        "ContactInfo": {
            "Mobile": “$MOBILE”,
            "Phone": “$PHONE”,
            "Email": “$EMAIL”,
            "CustomerName": “$CUSTOMER_NAME”
        },

        "BookingDate": “$BOOKING_DATE”,
        "BusTypeName": “$BUS-TYPE_NAME”,
        "DepartureDateTime": “$DEPARTURE_DATE_TIME”,
        "ArrivalDateTime": “$ARRIVAL_DATE_TIME”,
        "JourneyDate": “$JOURNEY_DATE”,
        "ToCityName": “$TO_CITY_NAME”,
        "FromCityName": “$FROM_CITY_NAME”,
        "CompanyName": “$COMPANY_NAME”,
        "TicketNo": “$TICKET_NO”,
        "PNRNo": “$PNR_NO”
}
```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
| 400 | PNR is missing | PNR is missing.|
| 400 | Ticket No is missing | Ticket No is missing.|