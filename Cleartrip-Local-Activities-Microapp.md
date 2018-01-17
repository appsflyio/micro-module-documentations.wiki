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

