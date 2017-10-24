## 1.1 Access Cleaning Services

## Intent
`access_cleaning_services`

## Description
The access_cleaning_services intent takes the location from the parent application and launches the Home Cleaning catalogue.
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
    "categories" : "homeClean",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```