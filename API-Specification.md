# General Information
This API relies on authentication using the Oauth2 library for Django.
All of the responses are returned in JSON format by default.


## Show Profile (using id)

* **URL**
/profile/id/:id

* **Method**
  * GET

* **URL Params**

  * id: integer

* **Data Params**
None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:** `{ id : 1, username : "Good User", 'email': 'nicemail@domain.com', 'first_name': John, 'last_name': Doe  }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND 
  *  **Content:** `{ detail : "Not Found" }`

  OR

  * **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`


## Show Profile (using username)

* **URL**
/profile/:username

* **Method**
  * GET

* **URL Params**

  * username: string

* **Data Params**
None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:** `{ id : 1, username : "Good User", 'email': 'nicemail@domain.com', 'first_name': John, 'last_name': Doe  }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND 
  *  **Content:** `{ detail : "Not Found" }`

  OR

  * **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`
