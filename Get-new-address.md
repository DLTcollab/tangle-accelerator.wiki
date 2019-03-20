**Get new address**
----
  Returns json data about unused address.

* **URL**

  /address

* **Method:**

  `GET`
  
* **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** `{ address : ["TGYNOYSQBEXICMVAMLJSBBKUCWNMVLRLLBGYLAAIJSFIMEGAOGRXTMILPOXNYMWAL9XTONTO9BOOA9999"] }`
 
* **Error Response:**

  * **Code:** 501 Internal Server Error <br />
    **Content:** `{ message : "Internal service error" }`

  OR

  * **Code:** 400 Bad Request <br />
    **Content:** `{ message : "Invalid request header" }`

* **Sample Call:**

  ```
  GET /address
  ```