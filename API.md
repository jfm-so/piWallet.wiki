**Account**
----
  Returns json data for user's account.

* **URL**

  /api/:apikey/account

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `apikey=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
`
{
  "id": "12",
  "username": "admin",
  "balance": "1.72",
  "address": "1EpoYVs32ojtgENUsDr3fwGm8QLch8ux1b,19LVjxnZTJNepgCWPTHKeCAigvgLKA7eSr, 192dCEsvSZrnamd8VDiRKT7WLVCQX8BiBn",
  "supportpin": "16672"
}
`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "API Key invalid" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/users/123456/account",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```