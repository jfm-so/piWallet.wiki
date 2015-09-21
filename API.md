**Balance**
----
  Returns json data for user's account balance.

* **URL**

  /api/:apikey/balance

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `apikey=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** `{ id : 12, balance : "1.97" }`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "API Key invalid" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/123456/balance",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```