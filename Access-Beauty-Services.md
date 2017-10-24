## 1.1 Access Beauty Services

## Intent
`access_beauty_services`

## Description
The access_beauty_services intent takes the location from the parent application and launches the beauty services catalogue.
Context Required:Lat and Long, categories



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
    "categories" : "Beauty",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```