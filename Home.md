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