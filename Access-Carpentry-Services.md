## 1.1 Access Carpentry Services

## Intent
`access_carpentry_services`

## Description
The access_carpentry_services intent takes the location from the parent application and get a carpenter.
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