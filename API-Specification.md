# General Information
This API relies on authentication using the Oauth2 library for Django.
All of the responses are returned in JSON format by default.
Fields marked with (Optional) can but don't have to be included

## Show Profiles
Get a list of all the existing profiles

* **Requires Authentication**

* **URL**
/profiles/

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
     [{ 
     "id": 1, 
     "username": "Good User",
     "email": "nicemail@domain.com", 
     "first_name": "John", 
     "last_name": "Doe"  
      },
      { 
     "id": 2, 
     "username": "Another User",
     "email": "anothermail@domain.com", 
     "first_name": "Another", 
     "last_name": "Doe"  
      }]
   ```
 
* **Error Response:**

  * **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`



## Show Profile
Get the profile information of the requested id. 

* **Requires Authentication**

* **URL**
/profile/:id

* **Method**
  * GET

* **URL Params**

  * id: integer

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:**
   
  ```json
     { 
     "id": 1, 
     "username": "Good User",
     "email": "nicemail@domain.com", 
     "first_name": "John", 
     "last_name": "Doe"  
      }
   ```
 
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
  ```json
          {
          "username": "<str: new_username>",
          "email": "<str: email>",
          "first_name": "<str: firstname>(Optional)",
          "last_name": "<str: lastname>(Optional)"
          }

    ```

* **Success Response:**

  * **Code:** 202 ACCEPTED

  * **Content:** 
                    
  ```json
          {
          "id":1,
          "username": "Changed",
          "email": "changed@test.com",
          "first_name": "New Name",
          "last_name": "New Last Name"
          }
   ```
                   
* **Error Response:**

  * **Code:** 404 NOT FOUND 
  *  **Content:** `{ detail : "Not Found" }`

  OR

  * **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`
  
  OR
  * **Code:** 403 FORBIDDEN
  *  **Content:** `{"detail": "You do not have permission to perform this action."}`


  OR
  * **Code:** 406 NOT ACCEPTABLE
  * **Content:** JSON detailing missing/wrong fields.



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
    * **Content:** `{"detail": "You do not have permission to perform this action."}`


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

## Show Comment Detail
Get a single comment

* **Requires Authentication**


* **URL**
/comment/:comment_id

* **Method**
  * GET

* **URL Params**

  * comment_id: integer

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:**  
                 
  ```json
      {
       "posted": "2019-02-20T21:49:23.276736Z",
       "title": "TestComment",
       "content": "This is my first comment",
       "author_id": 6,
       "author_name": "TestUser6",
       "comment_id": 1
       }
   ```
 
* **Error Response:**

  *  **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`

   OR

  *  **Code:** 404 NOT FOUND
  *  **Content:** `{ "detail": "Not found." }`


## Post Comment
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
       "title":"<str:title>(Optional)",
       "content":"<str:content>",
       "author_id":"<int:user_id>",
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


## Delete Comment
Delete a comment.

* **Requires Authentication**

* **URL**
/comments/

* **Method**
  * DELETE

* **URL Params**

  * None

* **Data Params**
  * 
```json
      {
       "comment_id":"<int:comment_id>"
       }
   ```

* **Success Response:**

  * **Code:** 204 NO CONTENT

  * **Content:**  
                 
    * None
 
* **Error Response:**

  *  **Code:** 401 UNAUTHORIZED
  *  **Content:** `{ "detail": "Authentication credentials were not provided." }`
  OR
  * **Code:** 403 FORBIDDEN
  *  **Content:** `{"detail": "You do not have permission to perform this action."}`



## Register User
Register a new user.


* **URL**
/register/

* **Method**
  * POST

* **URL Params**

  * None

* **Data Params**
  
```json
      {
       "username":"<str:user_name>(min length: 8, unique)",
       "password":"<str:password>(min length: 8)",
       "email":"<str:email>(unique, email format)",
       "first_name":"<str:first_name>(optional)",
       "last_name":"<str:last_name>(optional)"
       }
   ```

* **Success Response:**

  * **Code:** 201 CREATED

  * **Content:**  
                 
  ```json
      {
       "id": 123,
       "username":"New User",
       "email":"newemail@test.com",
       "first_name":"Registered",
       "last_name":"JustNow"
       }
   ```
 
* **Error Response:**

    * **Code:** 403 FORBIDDEN
    *  **Content:** `{"detail": "You do not have permission to perform this action."}`

OR
    * **Code:** 406 NOT ACCEPTABLE
    * **Content:** JSON detailing missing/wrong fields.


## Authenticate User
Get authentication token for a user. It can also refresh a token.


* **URL**
/login/

* **Method**
  * POST

* **URL Params**

  * None

* **Data Params**
  * **Grant Type: Password**
      ```json
      {
       "username":"<str:user_name>",
       "password":"<str:password>",
       "grant_type":"password",
       }
      ```
   * **Grant Type: Refresh Token**
     ```json
      {
       "grant_type":"password",
       "refresh_token":"<refresh_token>",
       }
      ```

  

* **Success Response:**

  * **Code:** 200 CREATED

  * **Content:** 

    * **Grant Type: Password** 
      
       ```json
       {
       "access_token":"ThisIsATokenString",
       "expires_in":10000,
       "token_type":"Bearer",
       "scope":"read write groups",
       "refresh_token":"ThisIsArefreshToken",
       "user_data": "{ object containing user data}",
       }
       ```
    * **Grant Type: Refresh Token**
     ```json
      {
       "access_token":"ThisIsATokenString",
       "expires_in":10000,
       "token_type":"Bearer",
       "scope":"read write groups",
       "refresh_token":"ThisIsArefreshToken"
       }
      ```
                 
  
 
* **Error Response:**

    * **Code:** 400 NOT ACCEPTABLE
    * **Content:** `{
    "detail": "Badly built request. Required fields: username, grant_type, password"
}`


## Username uniqueness validation
Check if submitted username is unique and not in use 


* **URL**
/username/check?username=

* **Method**
  * GET

* **URL Params**

  * username: string

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:**
   
  None
 
* **Error Response:**

  * **Code:** 406 NOT ACCEPTABLE 
  *  **Content:** `{ detail : "Username already exists }`

## Email uniqueness validation
Check if submitted email is unique and not in use 


* **URL**
/email/check?email=

* **Method**
  * GET

* **URL Params**

  * username: string

* **Data Params**
  * None

* **Success Response:**

  * **Code:** 200 SUCCESS

  * **Content:**
   
  None
 
* **Error Response:**

  * **Code:** 406 NOT ACCEPTABLE 
  *  **Content:** `{ detail : "Email is already in use }`










  





