**Get Events**
----
  Returns a list of events in json format.

* **URL**

  /spring-jdbc/getEvents

* **Method:**

  `GET`
  
*  **URL Params**

   **Optional:**
 
   `type=[String]`

   `location=[String]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    `[{"id":10,"type":"zoom","name":"spring info session",

      "startDateTime":"2020-08-18T18:30:00","endDateTime":"2020-08-18T21:30:00",

      "location":"virtual","organizerUserId":123,"ticketAmount":50.00,"serviceFee" :0.50},

    {"id":12,"type":"party","name":"End of Summer Party","startDateTime":"2020-08-18T18:30:00",

      "endDateTime":"2020-08-18T23:30:00","location":"Civic Center","organizerUserId":123,

      "ticketAmount":25.00,"serviceFee":1.25}]`
 
* **Error Response:**

* **Sample Call:**

  ```curl "http://ec2-34-211-148-82.us-west-2.compute.amazonaws.com:8080/spring-jdbc/getEvents?type=zoom&location=virtual"```

**Add User**
----
  Creates a new user.

* **URL**

  /spring-jdbc/addUser

* **Method:**

  `POST`
  
*  **URL Params**

   None
   
* **Data Params**

  "{"email": "\<EMAIL\>", "firstName": "\<FIRSTNAME\>", "lastName": "\<LASTNAME\>", "cityOfResidence": "\<CITYOFRESIDENCE\>", "stateOfResidence": "\<STATEOFRESIDENCE\>", "address": "\<ADDRESS\>", "zipcode": "\<ZIPCODE\>"}


* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    `1 user added.`
 
* **Error Response:**

* **Sample Call:**

   ```curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"email\": \"ususpect@gmail.com\", \"firstName\": \"Usual\", \"lastName\": \"Suspect\", \"cityOfResidence\": \"Berkeley\", \"stateOfResidence\": \"CA\", \"address\": \"675 Main St.\", \"zipcode\": \"94705\"}" "http://ec2-34-211-148-82.us-west-2.compute.amazonaws.com:8080/spring-jdbc/addUser"```

**Add Organizer**
----
  Creates a new organizer user.

* **URL**

  /spring-jdbc/addOrganizer

* **Method:**

  `POST`
  
*  **URL Params**

   None
   
* **Data Params**

  "{"userId": \<USERID\>, "driverLicenseNumber": "\<DRIVERLICENSENUMBER\>", "driverLicenseState": "\<DRIVERLICENSESTATE\>"}"

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    `1 organizer added.`
 
* **Error Response:**

* **Sample Call:**

   ```curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"userId\": 123, \"driverLicenseNumber\": \"G12345897\", \"driverLicenseState\": \"CA\"}" "http://ec2-34-211-148-82.us-west-2.compute.amazonaws.com:8080/spring-jdbc/addOrganizer"```

**Add Event**
----
  Creates a new event.

* **URL**

  /spring-jdbc/addEvent

* **Method:**

  `POST`
  
*  **URL Params**

   None
   
* **Data Params**

   "{"type": "\<EVENTTYPE\>", "name": "\<EVENTNAME\>", "startDateTime": "\<STARTDATETIME\>", "endDateTime": "\<ENDDATETIME\>", 
   "location": "\<LOCATION\>", "organizerUserId": \<ORGANIZERID\>, "ticketAmount": \<TICKETAMOUNT\>, "serviceFee": \<SERVICEFEE\>}"

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    `1 event added.`
 
* **Error Response:**

* **Sample Call:**

   ```curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"type\": \"party\", \"name\": \"Dance Party\", "startDateTime\": \"2020-08-22T18:30:00\", \"endDateTime\": \"2020-08-22T23:30:00\", \"location\": \"SF Temple\", \"organizerUserId\": 123, "ticketAmount\": 25.00, \"serviceFee\": 1.25}" "http://ec2-34-211-148-82.us-west-2.compute.amazonaws.com:8080/spring-jdbc/addEvent"```

**Register Event**
----
  Registers a user to an event.

* **URL**

  /spring-jdbc/registerEvent

* **Method:**

  `POST`
  
*  **URL Params**

   None
   
* **Data Params**

   "{"eventId": \<EVENTID\>, "userId": \<USERID\>,  "paymentMethod": "\<PAYMENTMETHOD\>"}"

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    `1 registration added.`
 
* **Error Response:**

* **Sample Call:**

   ```curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"eventId\": 125, \"userId\": 225,  \"paymentMethod\": \"PayPal\"}" "http://ec2-34-211-148-82.us-west-2.compute.amazonaws.com:8080/spring-jdbc/registerEvent"```

**Delete Registration**
----
  Deletes user's registration to an event.

* **URL**

  /spring-jdbc/deleteRegistration

* **Method:**

  `POST`
  
*  **URL Params**

   None
   
* **Data Params**

   "id=\<REGISTRATIONID\>" 

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 

    `1 registration deleted.`
 
* **Error Response:**

* **Sample Call:**

   ```curl -i -H "Accept: application/json" -H "Content-Type:application/x-www-form-urlencoded" -X POST -d "id=3" "http://ec2-34-211-148-82.us-west-2.compute.amazonaws.com:8080/spring-jdbc/deleteRegistration"```