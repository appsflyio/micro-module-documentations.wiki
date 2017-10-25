## 1.1 Access Beauty Services

## Intent
`access_beauty_services`

## Description
The access_beauty_services intent takes the location from the parent application and launches the beauty services catalogue.
Context Required:Lat and Long, categories



## Data Description

| KEYWORD | DESCRIPTION | OPTIONAL
| ---|---|--- |
| LAT | Latitude value of the location| No
| LONG | Longitude value of the location| No
| CATEGORIES | Category name| No
| USERNAME | User's name| Yes
| PHONE | User's phone number| Yes
| EMAIL | User's Email ID| Yes
| ADDRESS | User's address| Yes

```
{
    "lat" : "$LAT",
    "long" : "$LONG",
    "categories" : "Beauty",
    "username" : "$USERNAME",
    "phone" : "$PHONE",
    "email" : "$EMAIL",
    "address" : "$ADDRESS"
     
}
```