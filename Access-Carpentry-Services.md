## 1.1 Access Carpentry Services

## Intent
`access_carpentry_services`

## Description
The access_carpentry_services intent takes the location from the parent application and get a carpenter.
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
    "categories" : "Carpentry",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```