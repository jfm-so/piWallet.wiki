**Account**
----
  Returns json data for user's account.

* **URL**

  /api/account/account.php?key=

* **Method:**

  `GET`
  
*  **URL Params**

   **Required:**
 
   `apikey=[integer]`

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
`
{
  "id": "12",
  "username": "admin",
  "balance": "1.72",
  "address": "1EpoYVs32ojtgENUsDr3fwGm8QLch8ux1b",
  "supportpin": "16672"
  "twofactor_enabled": "1"
  "admin": "1"
}
`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "API Key invalid" }`