## 1.1 Access Home Repair Services

## Intent
`access_home_repair_services`

## Description
The access_home_repair_services intent takes the location from the parent application and launches the Home Cleaning catalogue.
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
    "categories" : "HomeRepair",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```