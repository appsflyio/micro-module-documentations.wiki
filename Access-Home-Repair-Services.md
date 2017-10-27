## 1.1 Access Home Repair Services

## Intent
`access_home_repair_services`

## Description
The access_home_repair_services intent takes the location from the parent application and launches the Home Cleaning catalogue.
Context Required:Lat and Long, categories


## Data Description

| KEYWORD | DESCRIPTION | MANDATORY
| ---|---|--- |
| LAT | Latitude value of the location| Yes
| LONG | Longitude value of the location| Yes
| USERNAME | User's name| No
| PHONE | User's phone number| No
| EMAIL | User's Email ID| No
| ADDRESS | User's address| No

```
{
    "lat" : "$LAT",
    "long" : "$LONG",
    "username" : "$USERNAME",
    "phone" : "$PHONE",
    "email" : "$EMAIL",
    "address" : "$ADDRESS"
     
}
```