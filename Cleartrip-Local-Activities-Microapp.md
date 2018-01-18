## What is Cleartrip Activities?

Cleartrip Activities is a microapp where you can view activities available in a particular selected city.
You can also view all the details regarding the activity, and also book the selected activity.

## What does each intent does? What data did it require?
   1. fetch_cities: This intent launches the city listing page.
      * Parameters Required: contactDetails which is JSON Object as follows,
        
```
  contactDetails :
                 {
                        title : "Mr",
                        name: "John",
                        email: "Alice",
                        phone: "9999999999",
                    } ;

```

 2. fetch_activities_collections: This intent takes the city from the parent application and launches the collection listing screen

      * Parameters Required : city_name , 
     contactDetails which is JSON Object as follows,
        
```
  city_name = "Banglore"
  contactDetails :
                 {
                        title : "Mr",
                        name: "John",
                        email: "Alice",
                        phone: "9999999999",
                    } ;

```
 3. fetch_activities: This intent takes the City and Collection Id from the parent application and launches the Activity listing screen
      * Parameters Required : city_name , collection_id
     contactDetails which is JSON Object as follows,
        
```
  city_name = "Banglore";
  collection_id = "12345";
  contactDetails :
                 {
                        title : "Mr",
                        name: "John",
                        email: "Alice",
                        phone: "9999999999",
                    } ;

```

 4. fetch_activity_details: This intent takes the City and Activity Id from the parent application and gives the Activity Details.
      * Parameters Required : city_id , collection_id
     contactDetails which is JSON Object as follows,
        
```
  city_id = "12345";
  selected_activity(activity_id) = "12345";
  contactDetails :
                 {
                        title : "Mr",
                        name: "John",
                        email: "Alice",
                        phone: "9999999999",
                    } ;

```

## What if payments are not bundled with Microapp?
   In case payments are not handled through microapp which will be taken care as follows. Send a JSON object as follows while leaving the microapp i.e while creating an itinerary.

```
  offlinePayment :
                  {
                        “payload”: {

                         },
                       “amount”:"9999" ,
                       “activityName”: “abcd”,
                       “rateName”: “xyz"
                    } ;

```
This set of data microapp will send before it leaves the parent app. Payment will be processed having this and which inturn hit the booking API.

## How to handle Booking if not bundled in microapp?
   In case Booking is not handled through microapp which will be taken care as follows. Send a JSON object as follows while leaving the microapp i.e while creating an itinerary.

```
  bookingInfo :
  {
       “payload”: {

                   },
       “itinerary_id”: Itinerary Id which we get from the previous API 
                       i.e Create Itinerary API,
        “user_details”: {
                           “title”: “Mr”,
                           “firstName”: “ABCDEF”,
                           “lastName”: “XYZ”,
                           “userName”: “test@gmail.com”,
                           “mobileNumber”: “9999999999",
                           "bookingRef": Uniq id from the transaction
                        }
        } ;
              
```

Which will get the response from Booking API which has trip id and other info. 
