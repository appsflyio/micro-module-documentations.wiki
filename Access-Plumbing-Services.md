## 1.1 Access Plumbing Services

## Intent
`access_plumbing_services`

## Description
The access_plumbing_services intent takes the location from the parent application and get a plumber.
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
    "categories" : "plumbing",
    "username" : "$USERNAME",
    "address" : "$ADDRESS",
     
}
```