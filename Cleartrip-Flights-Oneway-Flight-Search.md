##  3.1 Fetch Oneway Flights

##  Intent
`oneway_flight_search`

## Request Params Description
| KEY | DESCRIPTION |
| ---|--- |
| ORIGIN | Name of city |
| DESTINATION | Name of city |
| JOURNEY_DATE | Name of city |
| ADULTS | Name of city |
| CHILDREN | Name of city |
| INFANTS | Name of city |


## Payload
```
{
	"Origin":"$ORIGIN",
        "Destination":"$DESTINATION",
        "JourneyDate":"$JOURNEY_DATE",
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
| MR |	Mini Rule |

## Response Body 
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
             "BLR": "$BLR",
             "DEL": "$DEL",
             "flexiSearch": $FLEX_SEARCH,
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

}
```

## Error messages
Some error messages, you might get an invalid search request. The HTTP response code, in this case, will be 400.

|Status | Error message | Description |
| ---| ---|--- |
| 400 | city_name is required field | City is missing. |
| 400 | There are no collections available. Please try another city | Collections List is not available for searched city or wrong city name. |
 
 