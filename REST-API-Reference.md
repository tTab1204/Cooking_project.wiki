**회원 가입**
----
* **URL**

  /users/register

* **Method:**

  `POST`
  
*  **Request Parameters**

   `id=[integer]`

* **성공 시**

  * **Code:** 200 <br />
    **Content:** `{ success: true }`

* **Sample Call**

  ```javascript
     const request = axios
    .post(`${USER_SERVER}/register`, dataToSubmit)
    .then(response => response.data);
  ```