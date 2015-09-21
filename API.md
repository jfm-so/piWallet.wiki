**Account**
----
  Returns json data for user's account.

* **URL**

  /api/account/:apikey/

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
      url: "/users/account/123456",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```

**Send**
----
  Send coins to another address.

* **URL**

  /api/send/:apikey/:recipient/:amount/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   `apikey=[integer]`
   `recipient=[alphanumeric]`
   `amount=[integer]`

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
`
{
  "txid": "60a00a781821ce4bb86b7a95f668a7025bb8bf8fb661a64916f98e6cdae25518"
}
`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "API Key invalid" }`

 * **Code:** 001 Balance <br />
    **Content:** `{ error : "There is not enough confirmed funds to process this transaction" }`

 * **Code:** 002 Format <br />
    **Content:** `{ error : "Recipient address is invalid" }`
