## 1.1 Fetch Event Details

## Intent
`fetch_event_details`

## Request Params Description

| KEYWORD | DESCRIPTION |
| ---|--- |
| eventId | MeraEvents ID for an event  |   

## Payload
```
{
    eventId = $eventId
}
```
## Response Params Description

| KEY | DESCRIPTION |
| ---|--- |
| id | Meraevents Id for an event |
| ownerId | Meraevents Id for an owner |
| startDate | Start date of an event |
| endDate  | End Date of an event |
| title | Title of an event |
| description | description of an event |
| localityId | Meraevents Id for a location |
| url | Url  |
| thumbnailfileid | Meraevents Id for a thumnail |
| bannerfileid | Meraevents Id for a banner |
| categoryId | Meraevents Id for a catergory |
| subcategoryId | Meraevents Id for a subcategory |
| pincode | Area Pin code |
| registrationType | Type of registration  |
| eventMode | Mode of an event |
| timeZoneId  | Meraevents Id for a timezone |
| venueName | Venue of an event |
| private | private value |
| status | Status Messages |
| acceptmeeffortcommission | Effort Commision Value |
| latitude | Latitude of an event |
| longitude | Longitude of an event |
| bannerPath | Banner path  of an event|
| thumbnailPath | Thumbnail path of an event|
| eventDetails | event details of an event |
| ownerId | Meraevents Id for a owner |
| categoryName | Category Name of an event |
| categoryThemeColor  | Category Theme color of an event |
| defaultthumbnailPath | Default thumnail path of an event |
| subCategoryName | Sub Category Name of an event |
| eventUrl | Event Url of an event |
| tags | tags for search  |
| bookMarked | Bookmarked value |
| location | Location of an event |
| availableTickets | Array containing Available Tickets  |

## Response Body 
```
details
id : $id
ownerId : $ownerId
startDate : $startDate
endDate : $endDate
title : $title
description : $description
localityId : $localityId
url : $url
thumbnailfileid : $thumbnailfileid
bannerfileid : $bannerfileid
categoryId : $categoryId
subcategoryId : $subcategoryId
pincode : $pincode
registrationType : $registrationType
eventMode : $eventMode
timeZoneId : $timeZoneId
venueName : $venueName
private : $private
status : $status
acceptmeeffortcommission : $acceptmeeffortcommission
latitude :$latitude
longitude :$longitude
bannerPath : $bannerPath
thumbnailPath : $thumbnailPath
eventDetails : $eventDetails
categoryName : $categoryName
categoryThemeColor : $categoryThemeColor
defaultthumbnailPath : $defaultthumbnailPath
subCategoryName : $subCategoryName
eventUrl : $eventUrl
tags : $tags
bookMarked : $bookMarked
location : $location
availableTickets : $availableTickets
```

