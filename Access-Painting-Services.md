## 1.1 Access Painting Services

## Intent
`access_painting_services`

## Description
The access_painting_services intent takes the location from the parent application and get a painter.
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
    "categories" : "getSlots",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```