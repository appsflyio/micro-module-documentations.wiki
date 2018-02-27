##  3.2 Fetch Roundtrip Flights

##  Intent
`roundtrip_flight_search`

## Request Params Description
| KEY | DESCRIPTION |
| ---|--- |
| ORIGIN | Name of origin city |
| DESTINATION | Name of destination city |
| START_DATE | Start Date of the Journey |
| RETURN_DATE | Return Date of the Journey |
| ADULTS | No. of Adults |
| CHILDREN | No. of Children |
| INFANTS | No. of Infants |


## Payload
```
{
	"Origin":"$ORIGIN",
        "Destination":"$DESTINATION",
        "startDate":"$START_DATE",
        "returnDate":"$RETURN_DATE",
        "adults":"$ADULTS",
        "children":"$CHILDREN",
        "infants":"$INFANTS"
}
```

## Response Params Description
| KEY | DESCRIPTION |
| ---|--- |
| fare | The fare breakup for each segment. Each segment is identified by a unique number.|
| R or N | R stands for 'Refundable' and N stands for the 'Non-Refundable' |
| HBAG | hand baggage Fare details.|
| SPLRT | Special round-trip fare|
| ABP |	Adult Base Price |
| ADF |	Airport Development Fee |
| ADFEE | Air Dev Fee |
| ADTBP | Original Adult Base Fare |
| AGC |	Agency Commission |
| AGM |	Agency Service Fee |
| AGT |	Agency Commission Tax |
| AGTF |Agency Transaction Fee |
| AGTFT |Agency Transaction Fee Tax |
| BC |	Booking Class |
| BP |	Base Price |
| CB |	Total Cash Back |
| CF |	Congestion Fee |
| CTF |	Cute Fee |
| DS| 	Discount |
| FB| 	Fare Basis Code |
| FK| 	Fare Key |
| FS| 	Fuel Surcharge |
| FT| 	Fare Type |
| JNF| 	JN fee |
| NCIB| No Check In Baggage Allowed |
| NF| 	Next Fare |
| OC| 	Other Charges |
| OCT| 	Other Charges And Taxes |
| OTD| 	Onward Total Duration |
| PC| 	Promo Code |
| PR| 	Total Price |
| PSF| 	Passenger Service Fee |
| PV| 	Policy Violated |
| RTD| 	Return Total Duration |
| SF |	Service Fee |
| ST |	Service Tax |
| T |	Total Tax |
| TTF |	ttf |
| UDF_ARR | User Dev Fee Arrival |
| UDF_DEP | User Dev Fee|
| CNF |	Cheapest Normal Fare |
| PCL |	Promo Codes List |
| CP |	Cheapest Fare |
| OP |	Original Price |
| CC |	Combo Code |
| BSFL |Bs Filtered |
| CHPL |Change Planes |
| INTLCHPL |Intl Change Planes |
| CID |	Credential Id |
| RRS |	Rate Rules |
| BW |	Baggage Weight |
| SBC |	Swacha Bharat Cess |
| SBCT |Cleartrip Swacha Bharat Cess |
| CFEE |Convinience Fee |
| CORP |CORP Fare|
| PASSENGERS |	No. of passengers |
| JSONS | Object which has info about airline names, source, destination etc |
| JSONS.SEARCH_TYPE | Object gives complete info the journey type, search type etc |
| JSONS.SEARCH_TYPE.DIAPLAY_CURRENCY_TEXT | Tells the currency type text, Ex: Rs., etc |
| JSONS.SEARCH_TYPE.IS_INTL | Refers boolean value |
| JSONS.SEARCH_TYPE.MULTY_CITY | Refers the boolean value where 'true' represents the multi city and 'false' represents journey is not multi city |
| JSONS.SEARCH_TYPE.DISP_CURRENCY | Type of the currency, Ex: INR, USD etc |
| JSONS.SEARCH_TYPE.SRC | Source city code  |
| JSONS.SEARCH_TYPE.DEST | Destination city code  |
| JSONS.SEARCH_TYPE.COUNTRY | Where source and destination located |
| JSONS.AP | Object which contains airport name, code and location |
| JSONS.AP.AIRPORT_CODE | Airport code of the respective airports |
| JSONS.AP.AIRPORT_CITY | City of the airport located |
| SID | Cleartrip ID for Supplier |
| A |	Arrival Time |
| AD |	Arrival Date |
| AT |	Arrival Terminal |
| DD |	Day Difference |
| DR |	Duration |
| DT |	Departure terminal |
| FK |	Flight Key |
| FR |	From City |
| OA |	Operating Airline |
| SA |	Seats Available |
| TO |	To City |
| V |	Via Details |
| OAL |	Opaque Airline |
| C |	Domestic |
| PCR |	Plating Carriers |
| CT |	Cabin Type |
| DFD |	Default Display |
| OAC |	Operating Airline Code |
| BG |	Free Baggage Info |
|MAPPING| Mapping provides the details for mapping of the segments with the fare to build the solution for onward and return|
|MAPPING.ONWARD/RETURN|Mapping will be onward/return in case of domestic roundtrip |
|MAPPING.ONWARD/RETURN.NO_OF_LEGS|No of Stops in the onward/return journey. EX: Non-stop, 1 stop etc. |
|MAPPING.ONWARD/RETURN.SID|Cleartrip Id for the onward/return Supplier|
|MAPPING.ONWARD/RETURN.START_TIME|Start time of onward/return the journey |
|MAPPING.ONWARD/RETURN.END_TIME|End time of onward/return the journey |
|MAPPING.ONWARD/RETURN.SOURCE_CITY|Source City of the onward/return journey |
|MAPPING.ONWARD/RETURN.DESTINATION_CITY|Destination City of the onward/return journey |
|MAPPING.ONWARD/RETURN.SOURCE_CITY_CODE|Source City Code of the onward/return journey |
|MAPPING.ONWARD/RETURN.DESTINATION_CITY_CODE|Destination City Code of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS| Array. Details of onward/return flights in mapped with content |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.CONTENT_ID| Cleartrip ID for the onward/return content |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.ITINERARY| Via details for the onward/return flight |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.SRC| Source of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.DEST|Destination of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.SRC_AIRPORT_NAME| Source airport name of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.DEST_AIRPORT_NAME | Destination airport name of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.ARR_TIME | Arrival Time of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.FLIGHT_KEY | Flight Key of the onward/return flight |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.DURATION | Duration of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.DEPARTURE_DATE | Departure Date of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.SOURCE_CITY | Source City of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.DESTINATION_CITY | Destination City of the onward/return journey |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.AIRLINE_CODE | Airline Code of the onward/return airline |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.AIRLINE |Onward/Return Airline Name |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.FLIGHT_IMAGE | Onward/Return Airline Image |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.FLIGHT_NUMBER | Onward/Return Flight Number of the flight |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.DEPT_TIME | Departure Time of the Onward/Return flight |
|MAPPING.ONWARD/RETURN.CONTENT_DETAILS.LAYOFFTIME | Layover Time of the onward/return Journey |
|MAPPING.ONWARD/RETURN.FARE_DETAILS| Object. Details of fare of onward/return flights by mapping with fare |
|MAPPING.ONWARD/RETURN.FARE_DETAILS.FARE_KEY| Fare key of the onward/return fare|
|MAPPING.ONWARD/RETURN.FARE_DETAILS.TICKET_AMOUNT| Ticket Price of the onward/return journey |
|MAPPING.ONWARD/RETURN.FARE_DETAILS.REFUNDABLE_STATUS| 'Refundable' if the amount is refundable else 'Non-Refundable' onward/return flight|

```
 "fare": {
        "1": {
            "R": {
                "ttf": $TTF,
                "sf": $SF,
                "agc": $AGC,
                "fs": $FS,
                "otd": $OTD,
                "udf_arr": $UDF_ARR,
                "agt": $AGT,
                "jnf": $JNF,
                "pv": $PV,
                "sbc": $SBC,
                "kiwiintlrout": $KIWIINTLROUT,
                "oct": $OCT,
                "sbct": $SBCT,
                "adfee": $ADFEE,
                "pc": $PC,
                "ncib": $NCIB,
                "bc": "$BC",
                "pr": $PR,
                "agm": $AGM,
                "agtf": $AGTF,
                "fk": "$FK",
                "fb": "$FB",
                "ft": "$FT",
                "nf": $NF,
                "st": $ST,
                "cns": "$CNS",
                "bp": $BP,
                "abp": $ABP,
                "agtft": $AGTFT,
                "kiwibagrecheck": $KIWIBAGRECHECK,
                "rtd": $RTD,
                "gst": $GST,
                "t": $T,
                "adf": $ADF,
                "ctf": $CTF,
                "cfee": $CFEE,
                "udf_dep": $UDF_DEP,
                "psf": $PSF,
                "adtbp": $ADTBP,
                "cf": $CF,
                "agc_gst": $AGC_GST,
                "oc": $OC,
                "ds": $DS
            },
            "dfd": "$DFD"
        }....,
          "passengers": "$PASSENGERS",
    "jsons": {
             "newGdsSplrtFare": $NEW_GDS_SPLRT_FARE,
             "minDuration": $MIN_DURATION,
             "sgNewCCLogic": $SG_NEW_CC_LOGIC,
             "searchType": {
             "roundTrip": $ROUNDTRIP,
             "displayCurrencyText": "$DISPLAY_CURRENCY_TEXT",
             "isIntl": $IS_INTL,
             "multiCity": $MULTI_CITY,
             "disp_currency": "$DISP_CURRENCY",
             "sellingCountry": "$SELLING_COUNTRY",
             "currJsonPath": "$CURR_JSONS_PATH",
             "$SRC": "$COUNTRY",
             "$DEST": "$COUNTRY",
             "flexiSearch": $FLEXI_SEARCH,
             "sellCurr": "$SELL_CURR"
    },
    "expiredSuppliers": {
      
    },
    "cbc": $CBC,
    "emiJson": "{}",
    "deadLinkForKiwi": "$DEAD_LINK_FOR_KIWI",
    "cfilter": $CFILTER,
    "msfilter": $MSFILTER,
    "zrcb": $ZRCB,
    "minLayoverTime": $MIN_LAYOVER_TIME,
    "ap": {
      "$AIRPORT_CODE": {
        "c": "$AIRPORT_CITY",
        "n": "$AIRPORT_NAME"
      }...,
    },
    "airline_names": {
    },
    "topLevelRateRules": "$TOP_LEVEL_RATE_RULES",
    "cbt": $CBT,
    "maxLayoverTime": $MAX_LAYOVER_TIME,
    "rememberfilter": $REMEMBER_FILTER,
    "sessionfilter": $SESSION_FILTER,
    "jsonVer": "$JSONVER",
    "fanf": $FANF,
    "faof": $FAOF,
    "maxDuration": $MAX_DURATION,
    "nbs": "$NBS"
  },
  "sid": "$SID",
  "expiredSupplier": $EXPIRED_SUPPLIER,
"mapping": {
    "onward": [
     {
        "contentDetails": [
          {
            "contentId": "$CONTENT_ID",
            "itinerary": "$ITINERARY",
            "src": "$SRC",
            "dest": "$DEST",
            "srcAirportName": "$SRC_AIRPORT_NAME",
            "destAirportName": "$DEST_AIRPORT_NAME",
            "arrTime": "$ARR_TIME",
            "flightKey": "$FLIGHT_KEY",
            "duration": $DURATION,
            "departureDate": "$DEPARTURE_DATE",
            "sourceCity": "$SOURCE_CITY",
            "destinationCity": "$DESTINATION_CITY",
            "supplier": "$SUPPLIER",
            "airlineCode": "$AIRLINE_CODE",
            "airline": "$AIRLINE",
            "flightNumber": "$FLIGHT_NUMBER",
            "flightImage": "$FLIGHT_IMAGE",
            "deptTime": "$DEPT_TIME",
            "layOffTime": "$LAYOFFTIME"
          }...,
        ],
        "fareDetails": {
          "fareKey": "$FARE_KEY",
          "ticketAmount": $TICKET_AMOUNT,
          "refundableStatus": "$REFUNDABLE_STATUS" 
        },
        "noOfLegs": "$NO_OF_LEGS",
        "sid": "$SID",
        "startTime": "$START_TIME",
        "endTime": "$END_TIME",
        "sourceCity": "$SOURCE_CITY",
        "destinationCity": "$DESTINATION_CITY",
        "sourceCityCode": "$SOURCE_CITY_CODE",
        "destinationCityCode": "$DESTINATION_CITY_CODE"
      }...,
   ],
"return": [
     {
        "contentDetails": [
          {
            "contentId": "$CONTENT_ID",
            "itinerary": "$ITINERARY",
            "src": "$SRC",
            "dest": "$DEST",
            "srcAirportName": "$SRC_AIRPORT_NAME",
            "destAirportName": "$DEST_AIRPORT_NAME",
            "arrTime": "$ARR_TIME",
            "flightKey": "$FLIGHT_KEY",
            "duration": $DURATION,
            "departureDate": "$DEPARTURE_DATE",
            "sourceCity": "$SOURCE_CITY",
            "destinationCity": "$DESTINATION_CITY",
            "supplier": "$SUPPLIER",
            "airlineCode": "$AIRLINE_CODE",
            "airline": "$AIRLINE",
            "flightNumber": "$FLIGHT_NUMBER",
            "flightImage": "$FLIGHT_IMAGE",
            "deptTime": "$DEPT_TIME",
            "layOffTime": "$LAYOFFTIME"
          }...,
        ],
        "fareDetails": {
          "fareKey": "$FARE_KEY",
          "ticketAmount": $TICKET_AMOUNT,
          "refundableStatus": "$REFUNDABLE_STATUS" 
        },
        "noOfLegs": "$NO_OF_LEGS",
        "sid": "$SID",
        "startTime": "$START_TIME",
        "endTime": "$END_TIME",
        "sourceCity": "$SOURCE_CITY",
        "destinationCity": "$DESTINATION_CITY",
        "sourceCityCode": "$SOURCE_CITY_CODE",
        "destinationCityCode": "$DESTINATION_CITY_CODE"
      }...,
   ]
},
"content": {
    "1": {
      "sa": $SA,
      "dd": $DD,
      "tsa": $TSA,
      "cpt": $CPT,
      "cet": $CET,
      "fr": "$FR",
      "to": "$FR",
      "fk": "$FK",
      "v": "$V",
      "ad": "$AD",
      "at": "$AT,
      "oa": "$OA",
      "a": "$A",
      "dr": $DR
    }...,
 }
}
```

## Error messages
Some error messages, you might get an invalid search request. The HTTP response code, in this case, will be 400.

|Status | Error message | Description |
| ---| ---|--- |
| 400 | Depart-date date cannot be less than today's date | Depart date should be same as or greater than current date |
| 400 | Total number of passengers in a booking cannot exceed 9. | No of adults, children and infants should not be greater than 9 |
| 400 |Origin is a required field. | Origin is missing |
| 400 |Destination is a required field. | Destination is missing |
 