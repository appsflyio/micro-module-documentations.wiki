## 1.1 Access All Housejoy Services

## Intent
`access_all_housejoy_services`

## Description
The access_all_housejoy_services intent takes the location from the parent application and launches categories screen with all the available categories in the provided location.
Context Required:Lat and Long, categories.

## Data Description

| KEYWORD | DESCRIPTION | OPTIONAL
| ---|---|--- |
| LAT | Latitude value of the location| No
| LONG | Longitude value of the location| No
| CATEGORIES | Category name| No
| USERNAME | User's name| Yes
| MOBILE | User's mobile number| Yes
| EMAIL | User's Email ID| Yes
| ADDRESS | User's address| Yes

```
{
    "lat" : "$LAT",
    "long" : "$LONG",
    "categories" : "All",
    "username" : "$USERNAME",
    "mobile" : "$MOBILE",
    "email" : "$EMAIL",
    "address" : "$ADDRESS",
     
}
```