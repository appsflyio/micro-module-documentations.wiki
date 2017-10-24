## 1.1 Access All Housejoy Services

## Intent
`access_all_housejoy_services`

## Description
The access_all_housejoy_services intent takes the location from the parent application and launches categories screen with all the available categories in the provided location.
Context Required:Lat and Long, categories.

## Data Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| LAT | Latitude value of the location|
| LONG | Longitude value of the location|
| CATEGORIES | Category name|
| USERNAME | User's name (optional)|
| ADDRESS | User's address (optional)|

```
{
    "lat" : "$LAT",
    "long" : "$LONG",
    "categories" : "All",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```