## 1.1 Print ticket

## Intent
`print_ticket`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| eventsignupId | MeraEvents ID for a signup for an event  |   
| userEmail | Email Addresss of attendee  | 

## Payload
```
{
    eventsignupId = $eventsignupId
    userEmail = $userEmail
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| eventsignupDetails | Event Sign up details object |
| id | Meraevents Id for a signed up event |
| barcodenumber  | Bar code Number |
| paymenttransactionid | Payment transaction ID |
| referralcode | Referral Code |
| promotercode | Meraevents Code for a promoter  |
| totalamount | Total Amount |
| convertedamount | Converted Amount |
| eventextrachargeamount | Event Extra Charge amount |
| signupdate | Date of sign up  |
| transactionstatus | Status of transaction  |
| paymentstatus | Status of Payment |
| extrafield  | Existence Extra Field  |
| extrainfo | Extra info |
| totalinternethandlingfee | total internet handling fee |
| currencyCode | Meraevents Code for currency |
| CurrencySymbol | Meraevents Code for symbol |
| viralReferralCode | Referral Code |
| paymentMode | Payment Mode |
| eventticketviralsetting | Event Ticket Viral settings object |
| id | MeraEvents Id for an event |
| eventid | Meraevents Id for an event |
| ticketid | Meraevents Id for a ticket |
| type | Type of offer |
| referrercommission  | Commission of referrer  |
| receivercommission | Commission of receiver |
| status | Status of viral setting of a ticket pertaining to the event |
| refferalCode | Refferal Code |
| tags | tags for search  |
| eventData | EventData object|
| location | Location of an event |
| availableTickets | Array containing Available Tickets  |
| eventData | Event Data Object |
| id | Event ID |
| ownerId | Meraevents Id for an owner | 
| startDate | Start Date of event  |
| endDate | End Date of event | 
| title | Title of an event | 
| eventUrl | EventUrl Link | 
| eventMode | Event Mode |
| fullAddress |  Full address of an event |
| location | Location of an event | 
| eventDetails | Event Details Object | 
| organizerDetails | Organizer Details Object | 
| userDetail | User Details Object | 
| attendees | Attendee Details Object | 
| displayonTicketFields |  Types of Selected Tickets | 
| ticketDetails | Ticket Details Object |

## Response Body 
```
{
  "response": {
    "eventSignupDetailData": {
      "eventsignupDetails": {
        "id": $id,
        "eventid": $eventid,
        "quantity": $quantity,
        "barcodenumber": $barcodenumber,
        "paymenttransactionid": $paymenttransactionid,
        "referralcode": $referralcode,
        "pcode": $pcode,
        "promotercode": $promotercode,
        "totalamount": $totalamount,
        "convertedamount":$convertedamount,
        "eventextrachargeamount": $eventextrachargeamount,
        "stagedstatus": $stagedstatus,
        "signupdate": $signupdate,
        "transactionstatus": $transactionstatus,
        "paymentstatus": $paymentstatus,
        "extrafield": $extrafield,
        "extrainfo": $extrainfo,
        "totalinternethandlingfee": $totalinternethandlingfee,
        "currencyCode": $currencyCode,
        "currencySymbol": $currencySymbol,
        "viralReferralCode": $viralReferralCode,
        "paymentMode": $paymentMode
      },
      "eventticketviralsetting": {
        "0": {
          "id": $id,
          "eventid": $eventid,
          "ticketid": $ticketid,
          "type": $type,
          "referrercommission": $referrercommission,
          "receivercommission": $receivercommission,
          "status": $status
        },
        "1": {
          "id":$id,
          "eventid": $eventid,
          "ticketid": $ticketid,
          "type": $type,
          "referrercommission": $referrercommission,
          "receivercommission": $receivercommission,
          "status": $status
        },
        ....
        "refferalCode": $refferalCode
      },
      "eventData": {
        "id": $id,
        "ownerId": $ownerId,
        "startDate": $startDate,
        "endDate": $endDate,
        "title": $title,
        "eventUrl": $eventUrl,
        "eventMode": $eventMode,
        "fullAddress": $fullAddress,
        "location": {
          "timezone": $timezone,
          "venueName": $venueName,
          "cityName": $cityName,
          "stateName": $stateName,
          "countryName": $countryName,
          "timeZoneName": $timeZoneName"
        },
        "eventDetails": {
          "contactdetails": $contactdetails",
          "contactdisplay": $contactdisplay,
          "customvalidationfunction": $customvalidationfunction,
          "customvalidationflag": $customvalidationflag,
          "stagedconfirmationmessage": $stagedconfirmationmessage,
          "tnc": $tnc,
          "displaytnconpass": $displaytnconpass
        }
      },
      "organizerDetails": {
        "id": $id,
        "name": $name,
        "email": $email,
        "phone": $phone,
        "mobile": $mobile
      },
      "userDetail": {
        "id": $id,
        "name": $name,
        "email": $email,
        "phone": $phone,
        "mobile": $mobile
      },
      "delegateCC": {
        "mobileno": [
          $mobileno
        ],
        "emails": [
          $emails
        ]
      },
      "attendees": {
        "otherAttendee": {
          "$attendeeId": {
            "Ticket Name": $Ticket Name,
            "Full Name": $Full Name
          }
        },
        "mainAttendee": [
          {
            "Ticket Name": $TicketName,
            "Full Name": $FullName
          }
        ],
        "primaryAttendee": [
          {
            "Full Name": $FullName
          }
        ]
      },
      "displayonTicketFields": [
        $TicketName,
        $FullName
      ],
      "ticketDetails": {
        "$primaryAttendee": {
          "ticketid": $ticketid,
          "eventsignupid": $eventsignupid,
          "amount": $amount,
          "totalamount": $totalamount,
          "ticketquantity": $ticketquantity,
          "bulkdiscountamount": $bulkdiscountamount,
          "discountamount": $discountamount,
          "referraldiscountamount": $referraldiscountamount,
          "name": $name,
          "description": $description,
          "ticketTaxes": [
            $ticketTaxes
          ]
        }
      }
    },
    "total": $total
  }
}
```

