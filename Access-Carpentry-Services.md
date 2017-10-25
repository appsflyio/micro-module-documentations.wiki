## 1.1 Access Carpentry Services

## Intent
`access_carpentry_services`

## Description
The access_carpentry_services intent takes the location from the parent application and get a carpenter.
Context Required:Lat and Long, categories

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
    "categories" : "Carpentry",
    "username" : "$USERNAME",
    "mobile" : "$MOBILE",
    "email" : "$EMAIL",
    "address" : "$ADDRESS"
}
```