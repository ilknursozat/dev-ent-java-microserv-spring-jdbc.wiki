** Get Events **
----
  Returns a list of events in json format.

* **URL**

  /getEvents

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
    **Content:** `[{"id":10,"type":"zoom","name":"spring info session","startDateTime":"2020-08-18T18:30:00","endDateTime":"2020-08-18T21:30:00","location":"virtual","organizerUserId":123,"ticketAmount"
:50.00,"serviceFee":0.50},{"id":11,"type":"party","name":"End of Summer Party","startDateTime":"2020-08-18T18:30:00","endDateTime":"2020-08-18T23:30:00","location":"Civic Center","organizerUserId":123,"ticketAmount":25.00,"serviceFee":1.25},
{"id":12,"type":"party","name":"End of Summer Party","startDateTime":"2020-08-18T18:30:00","endDateTime":"2020-08-18T23:30:00","location":"Civic Center","organizerUserId":123,"ticketAmount":25.00,"serviceFee":1.25}]`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "User doesn't exist" }`

  OR

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "You are unauthorized to make this request." }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/1",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```