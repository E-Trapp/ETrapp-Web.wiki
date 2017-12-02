**Authenticate**
----
  Returns json data containing the user that just signed in.

* **URL**

  /auth

* **Method:**

  `POST` 

* **Data Params**

  **Credentials:**
```javascript 
{ "username" : "user", "password" : "password" }
``` 

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```javascript
{
    "id": 1,
    "username": "user",
    "token": "4e52c25c-bd37-49ba-b0c1-dc40f0af6c2a",
    "firstName": "Test",
    "lastName": "User",
    "email": "test@fake.com",
    "avatarUrl": "/my_avatar.png"
}
```
 
* **Error Response:**

  * **Code:** 422 Unprocesable Entity <br />

* **Sample Call:**

  ```bash
    curl -XPOST -H "Content-type: application/json" -d '{"username": "user", "password": "password"}' 'v1/auth'
  ```