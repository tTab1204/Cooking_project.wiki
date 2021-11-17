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

# 미팅 캘린더
## 개인 캘린더 일정 불러오기 GET /캘린더 일정?minDate=20210701&maxDate=20210731
- 프론트에서 캘린더 보기(일, 주, 월)에 상관없이 min, max 날짜를 보내줍니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| Apim-key (header) | string | [미사용] Azure API Management 구독 키입니다. 이 필드는 Dev 및 QA API를 실행할 때만 필요합니다.
| authorization (header) | string | 사용자 로그인 jwt 입니다. Bearer 형식으로 첨부해주시면 됩니다.
| minDate (query string) | string | 캘린더 일정 데이터를 얻을 시작 날짜입니다.
| maxDate (query string) | string | 캘린더 일정 데이터를 얻을 종료 날짜입니다.

**Response**
```json
{
  "meetings": [
    {
      "id": 1,
      "project": {
        "id": 1,
        "name": "BlayBus",
      },
      "title": "[BlayBus] 레비친구-설비 미팅",
      "startDate": "2021-08-01T15:38:00.000Z",
      "endDate": "2021-08-02T15:38:00.000Z"
    },
    {
      "id": 2,
      "project": {
        "id": 1,
        "name": "BlayBus",
      },
      "title": "[BlayBus] 블루밍 미팅",
      "startDate": "2021-08-03T15:38:00.000Z",
      "endDate": "2021-08-04T15:38:00.000Z"
    }
  ],
  "total": 2
}
```