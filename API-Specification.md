# General Information
This API relies on authentication using the Oauth2 library for Django.
All of the responses are returned in JSON format by default.
Fields marked with (Optional) can but don't have to be included

## Show Profile (using id)
Get the profile information of the requested id. 

* **Requires Authentication**

* **URL**
/profile/id/:id

* **Method**
  * GET

* **URL Params**

  * id: integer

* **Data Params**
  * None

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
Get the profile information that matches the requested username. 

* **Requires Authentication**

* **URL**
/profile/:username

* **Method**
  * GET

* **URL Params**

  * username: string

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:** `{ id : 1, username : "Good User", 'email': 'nicemail@domain.com', 'first_name': John, 'last_name': Doe  }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND 
  *  **Content:** `{ detail : "Not Found" }`

  OR

  * **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`

## Edit Profile
Edit the requested profile in the `username` parameter.
You may edit any profile if you're an admin user. You may also assign staff and superuser roles, while authenticated as a superuser, by appending either:


`'is_staff': True`

 `is_superuser: True`

to the request.

* **Requires authentication**

* **URL**
/profile/:username

* **Method**
  * PUT

* **URL Params**

  * username: string

* **Data Params**
  * ```
    {'username': <str: new_username>
     'password': <str: password>
     'email': <str: email>
     'first_name': <str: firstname>(Optional)
     'last_name': <str: lastname>(Optional)
     }

    ```

* **Success Response:**

  * **Code:** 202 ACCEPTED

  * **Content:** 
       *            {  'id' : 1, 
                     'username' : "Newname", 
                     'email': 'newemail@domain.com', 
                     'first_name': Another, 
                     'last_name': Name  
                     }
                  
                   
* **Error Response:**

  * **Code:** 404 NOT FOUND 
  *  **Content:** `{ detail : "Not Found" }`

  OR

  * **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`
  
  OR
  * **Code:** 403 FORBIDDEN
  *  **Content:** `{"detail": "You do not have permission to perform this action."}`


## Delete Profile
Delete the selected profile. Requires authentication and ownership of the profile, unless you are authenticated as an admin user.

* **Requires authentication**


* **URL**
/profile/:username

* **Method**
  * DELETE

* **URL Params**

  * username: string

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 204 NO CONTENT

  * **Content:** `{[]}`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND 
  *  **Content:** `{ detail : "Not Found" }`

  OR

  * **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`

  OR

    * **Code:** 403 FORBIDDEN
    *  **Content:** `{"detail": "You do not have permission to perform this action."}`


## Show Comments
Get all the available comments


* **URL**
/comments/

* **Method**
  * GET

* **URL Params**

  * None

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:**  
                 
  ```json
     [
      {
       "posted": "2019-02-20T21:49:23.276736Z",
       "title": "TestComment",
       "content": "This is my first comment",
       "author_id": 6,
       "author_name": "TestUser6",
       "comment_id": 1
       }
       {
        "posted": "2019-02-20T21:59:26.487198Z",
        "title": "",
        "content": "Great comment",
        "author_id": 2,
        "author_name": "JohnUser",
        "comment_id": 2
       }  
      ]
   ```
 
* **Error Response:**

  * None: It should not fail under normal conditions

## Show Comments
Get all the available comments


* **URL**
/comments/

* **Method**
  * GET

* **URL Params**

  * None

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:**  
                 
  ```json
     [
      {
       "posted": "2019-02-20T21:49:23.276736Z",
       "title": "TestComment",
       "content": "This is my first comment",
       "author_id": 6,
       "author_name": "TestUser6",
       "comment_id": 1
       }
       {
        "posted": "2019-02-20T21:59:26.487198Z",
        "title": "",
        "content": "Great comment",
        "author_id": 2,
        "author_name": "JohnUser",
        "comment_id": 2
       }  
      ]
   ```
 
* **Error Response:**

  * None: It should not fail under normal conditions


## Show Comments
Post a new comment.

* **Requires Authentication**

* **URL**
/comments/

* **Method**
  * POST

* **URL Params**

  * None

* **Data Params**
  * 
```json
      {
       "title": <str:title>(Optional),
       "content": <str:content>,
       "author_id": <int:user_id>,
       }
   ```

* **Success Response:**

  * **Code:** 201 CREATED

  * **Content:**  
                 
  ```json
      {
       "posted": "2019-02-20T21:49:23.276736Z",
       "title": "NewlyPostedComment",
       "content": "I just posted this!",
       "author_id": 6,
       "author_name": "TestUser6",
       "comment_id": 1
       }
   ```
 
* **Error Response:**

  *  **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`

  OR

    * **Code:** 403 FORBIDDEN
    *  **Content:** `{"detail": "You do not have permission to perform this action."}`








  





