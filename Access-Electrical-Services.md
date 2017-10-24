## 1.1 Access Electrical Services

## Intent
`access_electrical_services`

## Description
The access_electrical_services intent takes the location from the parent application and get an electrician.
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
    "categories" : "Electrical",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```