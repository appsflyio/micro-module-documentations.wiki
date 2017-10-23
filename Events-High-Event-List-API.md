## 1.1 Fetch Evnts List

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
| EVENTS | |
| ID | EventsHigh ID for an event |
| CITY | Event City |
| TITLE | Event Title |
| DESCRIPTION | Event Description |
| IMG_URL | Primary Event Image URL |
| UPCOMING_OCCURENCE | List of all upcoming occurrences for the event |
| UPCOMING_OCCURENCE.OCCURRENCE_ID | EventsHigh ID for an upcoming event |
| UPCOMING_OCCURENCE.DATE | Date of an upcoming occurrence of the event |
| UPCOMING_OCCURENCE.START_TIME | Start time an upcoming occurrence of the event |
| UPCOMING_OCCURENCE.END_TIME | End time an upcoming occurrence of the event |
| UPCOMING_OCCURENCE.SINGLE_OCCURENCE | Count of single occurrence of the event |
| UPCOMING_OCCURENCE.TIME_ZONE | Name of the time zone |
| UPCOMING_OCCURENCE.ENABLE_TICKETING | True or False (True represents ticket can be enable and false represents ticket cannot be enable) |
| URL | URL gives complete details about the event|
| URL | URL gives complete details about the event|
| URL | URL gives complete details about the event|
## Response Body 
```
{
  [
    "id": "$ID",
      "city": "$CITY",
      "title": "$TITLE",
      "description": "$DESCRIPTION",
      "img_url": "$IMG_URL",
      "upcoming_occurrences": [
      {
        "occurrence_id": $OCCURRENCE_ID,
        "date": "$DATE",
        "start_time": "$START_TIME",
        "end_time": "$END_TIME",
        "end_date": "$END_DATE",
        "single_occurrence": $SINGLE_OCCURANCE,
        "timezone": "$TIMEZONE",
        "enable_ticketing": $ENABLE_TICKETING
      },
     "url":"$URL",
     "cats": [
      "$CATS",
      ...  
    ],
    "venue": {
      "name": "$NAME",
      "address": "$ADDRESS",
      "lat": $LATITUDE,
      "lon": $LONGITUDE,
      "city": "$CITY"
    },
      ...
     ]
  ]
...  
}

```

## Error messages
Some error messages, you might get for an invalid search request. The HTTP response code in this case will be 400.

| Status | Error message | Description |
| ---| ---|--- |
|400| Please specify the city | city-id is missing.|
|400| Please specify the collection-id | collection-id is a required field.|