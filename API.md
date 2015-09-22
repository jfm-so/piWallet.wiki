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

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
`
{
  "id": "12",
  "username": "admin",
  "balance": "1.72",
  "addresses": "1EpoYVs32ojtgENUsDr3fwGm8QLch8ux1b,19LVjxnZTJNepgCWPTHKeCAigvgLKA7eSr, 192dCEsvSZrnamd8VDiRKT7WLVCQX8BiBn",
  "supportpin": "16672"
  "twofactor_enabled": "1"
  "admin": "1"
}
`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "API Key invalid" }`
  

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

**New**
----
  Generate a new address

* **URL**

  /api/new/:apikey/

* **Method:**

  `POST`
  
*  **URL Params**

   **Required:**
 
   `apikey=[integer]`
   

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
`
{
  "address": "1EpoYVs32ojtgENUsDr3fwGm8QLch8ux1b"
}
`
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED <br />
    **Content:** `{ error : "API Key invalid" }`

`Your API key should be treated like your username & password. Anyone with your API key has full access to your account`