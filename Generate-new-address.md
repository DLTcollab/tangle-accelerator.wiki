**Generate new address**
----
  Returns json data about unused address.

* **URL**

  /address

* **Method:**

  `GET`
  
* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 OK <br />
    **Content:** 
    ```
    {
      address : ["TGYNOYSQBEXICMVAMLJSBBKUCWNMVLRLLBGYLAAIJSFIMEGAOGRXTMILPOXNYMWAL9XTONTO9BOOA9999"] 
    }
    ```
 
* **Error Response:**

  * **Code:** 400 Bad Request <br />
    **Content:** 
    ```
    {
      message : message : "Invalid request header" 
    }
    ```

  OR

  * **Code:** 501 Internal Server Error <br />
    **Content:** 
    ```
    {
      message : "Internal service error" 
    }
    ```

* **Sample Call:**

  ```
  GET /address
  ```