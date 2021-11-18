## Apis
| 유저 | 호스트 | 이벤트  | 부엌 | 좋아요  | 댓글 | 팔로우 |
| :--------: | :--------: | :--------: | :--------: | :--------: | :--------: | :--------: |
| [users](#users)  | [hosts](#hosts) | [events](#events)  | [kitchens](#kitchens)  | [like](#like)  |[reviews](#reviews) | [follow](#follow) |

** 💡 query string으로 표시되지 않은 parameters는 body입니다. **

## users
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-post-usersregister) | 
| **POST** /users/login | [로그인](#로그인-post-userslogin ) | 
| **GET** /users/auth | [권한 관리](#권한-관리-get-usersauth ) | 
| **GET** /users/logout| [로그 아웃](#로그-아웃-get-userslogout) | 
| **POST** /users/add-to-cart| [장바구니 상품 추가](#장바구니-상품-추가-post-usersadd-to-cart ) | 
| **POST** /users/remove-cart-item| [장바구니 상품 삭제](#장바구니-상품-삭제-post-usersremove-cart-item ) | 
| **POST** /users/payment-success| [결제 성공](#결제-성공-post-userspayment-success ) | 


## hosts
| Members | Descriptions |
|--|--|
| **POST** /hosts/become-a-host| [호스트 등록하기](#호스트-등록하기-post-hostsbecome-a-host) | 
| **GET** /hosts/showHosts| [전체 호스트 목록 조회](#전체-호스트-목록-조회-get-hostsshowHosts) | 
| **GET** /hosts/hosts_by_id/{hostId}&type=single | [호스트 상세 정보 조회](#호스트-상세-정보-조회-get-hostshosts_by_idhostidtypesingle) | 


## events
| Members | Descriptions |
|--|--|
| **POST** /events/upload-event | [이벤트 등록](#이벤트-등록-post-eventsupload-event) |
| **POST** /events/show-events | [전체 이벤트 목록 조회](#전체-이벤트-목록-조회-post-eventsshow-events) | 
| **GET** /events/events_by_id/{eventId}&type=single | [이벤트 상세 정보 조회](#이벤트-상세-정보-조회-get-eventsevents_by_id{eventId}&type=single) | 
| **POST** /events/show-host-events | [특정 호스트의 이벤트 조회](#특정-호스트의-이벤트-조회-post-eventsshow-host-events) | 

## kitchens
| Members | Descriptions |
|--|--|
| **POST** /kitchens/upload-kitchen | [부엌 등록](#부엌-등록-post-kitchensupload-kitchen) |
| **GET** /kitchens/show-kitchens | [전체 부엌 목록 조회](#전체-부엌-목록-조회-get-kitchensshow-kitchens) |
| **GET** /kitchens/kitchens_by_id/{kitchenId}&type=single | [부엌 상세 정보 조회](#부엌-상세-정보-조회-get-kitchenskitchens_by_idkitchenidtypesingle) | 

## like
| Members | Descriptions |
|--|--|
| **POST** /like/number-of-likes| [특정 호스트 또는 댓글의 좋아요 개수 조회](#특정-호스트-또는-댓글의-좋아요-개수-조회-post-likenumber-of-likes) | 
| **POST** /like/liked| [특정 호스트 또는 댓글의 좋아요 여부 확인](#특정-호스트-또는-댓글의-좋아요-여부-확인-post-likeliked) | 
| **POST** /like/number-of-dislikes| [특정 호스트 또는 댓글의 싫어요 개수 조회](#특정-호스트-또는-댓글의-싫어요-개수-조회-post-likenumber-of-dislikes) | 
| **POST** /like/disliked| [특정 호스트 또는 댓글의 싫어요 여부 확인](#특정-호스트-또는-댓글의-싫어요-여부-확인-post-likedisliked) | 
| **POST** /like/up-like| [특정 호스트 또는 댓글에 좋아요 추가](#특정-호스트-또는-댓글에-좋아요-추가-post-likeup-like) | 
| **POST** /like/up-dislike| [특정 호스트 또는 댓글에 싫어요 추가](#특정-호스트-또는-댓글에-싫어요-추가-post-likeup-dislike) | 
| **POST** /like/un-like| [특정 호스트 또는 댓글의 좋아요 삭제](#특정-호스트-또는-댓글에-좋아요-삭제-post-likeun-like) | 
| **POST** /like/un-dislike| [특정 호스트 또는 댓글에 싫어요 삭제](#특정-호스트-또는-댓글에-싫어요-삭제-post-likeun-dislike) | 


## reviews
| Members | Descriptions |
|--|--|
| **POST** /reviews/save-review | [댓글 등록](#댓글-등록-post-reviewssave-review) | 
| **POST** /reviews/show-review | [특정 호스트에 대한 댓글 목록 조회](#특정-호스트에-대한-댓글-목록-조회-post-reviewsshow-reviews) |
| **POST** /reviews/correct-review | [댓글 수정](#댓글-수정-post-reviewscorrect-review) |  
| **POST** /reviews/delete-review | [댓글 삭제](#댓글-삭제-post-reviewsdelete-review) |  

## follow
| Members | Descriptions |
|--|--|
| **POST** /follow/follow-number| [특정 호스트에 대한 팔로우 개수 조회](#특정-호스트에-대한-팔로우-개수-조회-post-followfollow-number) | 
| **POST** /follow/followed| [특정 호스트에 대한 팔로우 여부 확인](#특정-호스트에-대한-팔로우-여부-확인-post-followfollowed) | 
| **POST** /follow/show-host-followers| [특정 호스트에 대한 팔로워 목록 조회](#특정-호스트에-대한-팔로워-목록-조회-post-followshow-host-followers) | 
| **POST** /follow/removeFollow| [특정 호스트에 대해 팔로우 취소](#특정-호스트에-대해-팔로우-취소-post-followremoveFollow) | 
| **POST** /follow/addFollow| [특정 호스트에 대해 팔로우 추가](#특정-호스트에-대해-팔로우-추가-post-followaddFollow) | 

---


### 회원가입 POST /users/register
- 프론트에서 이메일, 비밀번호, 유저 성, 유저 이름, 유저 이미지를 보내줍니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| email | string | 유저가 사용할 이메일입니다.
| password | string | 유저가 사용할 비밀번호입니다.
| name | string | 유저의 성입니다.
| lastname | string | 유저의 이름입니다.
| image | string | 유저의 이미지입니다.


**Response**
```json
{
  "success" : true
}
```

### 로그인 POST /users/login
- 프론트에서 아이디, 비밀번호를 이용해 로그인합니다. 백엔드에서는 토큰을 클라이언트로 넘겨줍니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| email | string | 유저의 이메일입니다.
| password | string | 유저의 비밀번호입니다.

**Response**
```json
{
  "loginSuccess" : true,
  "userId" : "60d580b4555b9d62107bce50",
}
```
**[⬆ 맨 위로 가기](#)**

### 권한 관리 GET /users/auth
- 관리자인지 아닌지 판별하는 api입니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| _id | string | 유저의 고유 id입니다.
| isAdmin | boolean | 유저가 관리자인지 일반 유저인지를 판단합니다.
| email | string | 유저의 이메일입니다.
| name | string | 유저의 성입니다.
| lastname | string | 유저의 이름입니다.
| role | number | 유저의 역할입니다.
| image | string | 유저의 이미지입니다.
| isHost | number | 유저가 호스트인지 일반 유저인지를 판단합니다.
| cart | Array | 유저의 장바구니입니다.
| history | Array | 유저의 결제 내역입니다.



**Response**
```json
{
  "_id" : "60d580b4555b9d62107bce50",
  "role" : 1,
  "host" : 1,
  "cart" : [
    {
      "id" : "60d5ace44d36a66490a49a3a",
      "quantity": 3,
      "date": "1637112455241",
    },
  ],
  "history" : [
    {
      "id" : "60d5a8d06ddc9c5e54149b2c",
      "dateOfBuy": "1624616243153",
      "name": "Sushi+Japanese Cuisine with Tanabe",
      "price": 15000,
      "quantity": 1,
    },
  ],
  "email" : "ken1204@naver.com",
  "password" : "$2a$10$R3M7jUi5FIOv4chewB2l3OgMExEJ1vxJNW9dG1EuzP1Mnhfy3qp8C",
  "name" : "Ju Young",
  "image" : "http://gravatar.com/avatar/1624604852?d=identicon",
  "token" : "eyJhbGciOiJIUzI1NiJ9.NjBkNTgwYjQ1NTViOWQ2MjEwN2JjZTUw.Ks8ZJhw4SZ_td7Rj_rMoOjivPl6WgBHqUAGJvkaITj",
  "tokenExp" : "1637115983322",
}
```
**[⬆ 맨 위로 가기](#)**

### 로그 아웃 GET /users/logout

**Response**
```json
{
  "success" : true,
}
```
**[⬆ 맨 위로 가기](#)**

### 장바구니 상품 추가 POST /users/add-to-cart
- 카트에 상품을 추가합니다. 만약 이미 카트 안에 있는 상품이라면 상품의 수량을 업데이트 합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| eventId | string | 추가한 상품(=이벤트) id입니다.
| quantity | number | 추가한 상품의 개수입니다.


**Response**
```json
{
  "success" : true,
  "cart" : [
    {
      "id" : "60d5ace44d36a66490a49a3a",
      "quantity": 3,
      "date": "1637112455241",
    },
  ],
}
```
**[⬆ 맨 위로 가기](#)**

### 장바구니 상품 삭제 POST /users/remove-cart-item
- 상품을 결제합니다. 결제된 상품은 카트에서 삭제되고, 업데이트된 카트 정보를 반환합니다. 결제 내역을 유저 정보에 저장합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| eventId | string | 삭제한 상품(=이벤트) id입니다.


**Response**
```json
{
  "success" : true,
  "eventInfo" : {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_24778.LINE.jpg",
        1 : "uploads/1624616158669_banh_mi.jpg",
        2 : "uploads/1624616161035_vietnamese_coffee.jpg",
      ],
      "sold" : 1,
      "writer" :  "60d580b4555b9d62107bce50",
      "host" : "60d59adb07ce0211e0f49c31",
      "name" : "Ramen with Vietnamese dishes",
      "time" : "17:30",
      "location" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "price" : 12000,
      "description" : "** Please arrive at your designated times. All purchases are non-refundable. **",
      "state": "valid",
      "date": "2021-11-18",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
  },
  "cart" : [
    {
      "id" : "60d5ace44d36a66490a49a3a",
      "quantity": 3,
      "date": "1637112455241",
    },
  ],
}
```
**[⬆ 맨 위로 가기](#)**

### 결제 성공 POST /users/payment-success
- 결제가 성공하면 결제 정보를 history 필드에 저장합니다. 결제 후 카트는 비워집니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| eventId | string | 결제한 상품(=이벤트) id입니다.
| name | string | 결제한 상품(=이벤트)의 이름입니다.
| price | number | 결제한 상품(=이벤트)의 가격입니다.
| quantity | number | 결제한 상품의 개수입니다.

**Response**
```json
{
  "success" : true,
  "cart" : [],
}
```
**[⬆ 맨 위로 가기](#)**

### 호스트 등록하기 POST /hosts/become-a-host
- 호스트가 되기를 원하는 유저를 호스트로 등록합니다. 호스트 정보를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| writer | string | 호스트로 등록한 사람의 고유 id입니다.
| name | string | 호스트로 등록한 사람의 이름입니다.
| email | string | 호스트의 이메일입니다.
| deposit | deposit | 호스트의 계좌 번호입니다.
| food_nation | string | 호스트의 음식 스타일(한식, 중식, 일식, 양식)입니다.
| description | string | 호스트에 대한 설명입니다.
| image | Array | 호스트의 이미지입니다.


**Response**
```json
{
  "success" : true,
  "_id" : "60d58464c760016778daa8cf",
  "writer" :  "60d580b4555b9d62107bce50",
  "name" : "Ju Young",
  "email" : "ken1204@naver.com",
  "kitchen_experience" : "More than a year",
  "deposit" : "000-0000-0000",
  "food_nation" : "Western",
  "description" : "One of the best chef in the world.",
  "createdAt": "2021-06-25T10:16:04.554+00:00",
  "updatedAt": "2021-06-25T10:16:04.554+00:00",  
}
```
**[⬆ 맨 위로 가기](#)**

### 전체 호스트 목록 조회 GET /hosts/showHosts
- 전체 호스트 목록을 반환합니다.

**Response**
```json
{
  "success" : true,
  "hosts" : [
    0: 
     {
       "_id" : "60d58464c760016778daa8cf",
       "writer" :  "60d580b4555b9d62107bce50",
       "name" : "Ju Young",
       "email" : "ken1204@naver.com",
       "kitchen_experience" : "More than a year",
       "deposit" : "000-0000-0000",
       "food_nation" : "Western",
       "description" : "One of the best chef in the world.",
       "createdAt": "2021-06-25T10:16:04.554+00:00",
       "updatedAt": "2021-06-25T10:16:04.554+00:00",  
     },
  ]
```
**[⬆ 맨 위로 가기](#)**

### 호스트 상세 정보 조회 GET /hosts/hosts_by_id/{hostId}&type=single
- 특정 호스트의 상세 정보를 반환합니다.

| Parameter | Type | Description
|--|--|--
| hostId (query string) | string | 호스트의 고유 id입니다.



**Response**
```json
{
  "success" : true,
  "host" : 
     {
       "_id" : "60d58464c760016778daa8cf",
       "writer" :  "60d580b4555b9d62107bce50",
       "name" : "Ju Young",
       "email" : "ken1204@naver.com",
       "kitchen_experience" : "More than a year",
       "deposit" : "000-0000-0000",
       "food_nation" : "Western",
       "description" : "One of the best chef in the world.",
       "createdAt": "2021-06-25T10:16:04.554+00:00",
       "updatedAt": "2021-06-25T10:16:04.554+00:00",  
     },
```
**[⬆ 맨 위로 가기](#)**

### 이벤트 등록 POST /events/upload-event
- 이벤트를 등록합니다.


**Request parameters**
| Parameter | Type | Description
|--|--|--
| writer | string | 이벤트를 등록한 사람의 고유 id입니다.
| host | string | 이벤트를 주최한 호스트의 고유 id입니다.
| name | string | 이벤트 이름입니다.
| time | string | 이벤트 시작 시간입니다.
| location | string | 이벤트 장소 정보입니다.
| price | number | 이벤트 가격입니다.
| description | string | 이벤트에 대한 설명입니다.
| state | string | 현재 이벤트가 유효한 상태인지 판단합니다.
| date | string | 이벤트의 날짜입니다.
| images | string | 이벤트의 이미지들입니다.


**Response**
```json
{
  "success" : true,
  "doc" : {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_24778.LINE.jpg",
        1 : "uploads/1624616158669_banh_mi.jpg",
        2 : "uploads/1624616161035_vietnamese_coffee.jpg",
      ],
      "sold" : 1,
      "writer" :  "60d580b4555b9d62107bce50",
      "host" : "60d59adb07ce0211e0f49c31",
      "name" : "Ramen with Vietnamese dishes",
      "time" : "17:30",
      "location" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "price" : 12000,
      "description" : "** Please arrive at your designated times. All purchases are non-refundable. **",
      "state": "valid",
      "date": "2021-11-18",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
  },
```

### 전체 이벤트 목록 조회 POST /events/show-events
- 전체 이벤트 목록을 조회합니다. request parameters로 키워드 또는 날짜가 있다면 이들에 따라 필터링된 값을 반환합니다.


**Request parameters**
| Parameter | Type | Description
|--|--|--
| term | string | 사용자가 검색한 키워드입니다.
| search_date | string | 사용자가 검색한 날짜입니다.

**Response**
```json
{
  "success" : true,
  "events" : [
    0 : {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_24778.LINE.jpg",
        1 : "uploads/1624616158669_banh_mi.jpg",
        2 : "uploads/1624616161035_vietnamese_coffee.jpg",
      ],
      "sold" : 1,
      "writer" :  "60d580b4555b9d62107bce50",
      "host" : "60d59adb07ce0211e0f49c31",
      "name" : "Ramen with Vietnamese dishes",
      "time" : "17:30",
      "location" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "price" : 12000,
      "description" : "** Please arrive at your designated times. All purchases are non-refundable. **",
      "state": "valid",
      "date": "2021-11-18",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    },
  ],
}
```
**[⬆ 맨 위로 가기](#)**

### 이벤트 상세 정보 조회 GET /events/events_by_id/{eventId}&type=single
- 특정 이벤트에 대한 상제 정보를 조회합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| eventId (query string)| string | 특정 이벤트의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "doc" : {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_24778.LINE.jpg",
        1 : "uploads/1624616158669_banh_mi.jpg",
        2 : "uploads/1624616161035_vietnamese_coffee.jpg",
      ],
      "sold" : 1,
      "writer" :  "60d580b4555b9d62107bce50",
      "host" : "60d59adb07ce0211e0f49c31",
      "name" : "Ramen with Vietnamese dishes",
      "time" : "17:30",
      "location" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "price" : 12000,
      "description" : "** Please arrive at your designated times. All purchases are non-refundable. **",
      "state": "valid",
      "date": "2021-11-18",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
  },
}
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트의 이벤트 조회 POST /events/show-host-events
- 이벤트를 주최한 호스트에 대한 이벤트 정보만을 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 특정 호스트의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "events" : [
    0 : {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_24778.LINE.jpg",
        1 : "uploads/1624616158669_banh_mi.jpg",
        2 : "uploads/1624616161035_vietnamese_coffee.jpg",
      ],
      "sold" : 1,
      "writer" :  "60d580b4555b9d62107bce50",
      "host" : "60d59adb07ce0211e0f49c31",
      "name" : "Ramen with Vietnamese dishes",
      "time" : "17:30",
      "location" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "price" : 12000,
      "description" : "** Please arrive at your designated times. All purchases are non-refundable. **",
      "state": "valid",
      "date": "2021-11-18",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    },
  ],
  1: ["..."],
}
```
**[⬆ 맨 위로 가기](#)**

### 부엌 등록 POST /kitchens/upload-kitchen
- 이벤트를 진행할 부엌 또는 대여해줄 부엌을 등록합니다. 해당 부엌을 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| writer | string | 부엌을 등록한 사람의 고유 id입니다.
| name | string | 부엌 이름입니다.
| email | string | 부엌을 등록한 사람의 이메일입니다.
| address | string | 부엌의 주소 정보입니다.
| capacity | number | 부엌의 최대 이용 인원입니다.
| rent_price | number | 부엌의 대여 가격입니다.
| description | string | 부엌에 대한 설명입니다.

**Response**
```json
{
  "success" : true,
  "kitchen" : 
    {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_MAIN_kitchen.jpg",
        1 : "uploads/1624616158669_Detail_kitchen.jpg",
        2 : "uploads/1624616158669_Detail_kitchen2.jpg",
        3 : "uploads/1624616158669_Detail_kitchen3.jpg",
      ],
      "name" : "ChoCho's",
      "email" :  "ken1204@naver.com",
      "address" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "capacity" : 5,
      "rent_price" : 20000,
      "description" : "In Seoul with good accessibility.",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    },
 }
```
**[⬆ 맨 위로 가기](#)**

### 전체 부엌 목록 조회 GET /kitchens/show-kitchens
- 전체 부엌 목록을 반환합니다.

**Response**
```json
{
  "success" : true,
  "kitchen" : 
    0 : [
     {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_MAIN_kitchen.jpg",
        1 : "uploads/1624616158669_Detail_kitchen.jpg",
        2 : "uploads/1624616158669_Detail_kitchen2.jpg",
        3 : "uploads/1624616158669_Detail_kitchen3.jpg",
      ],
      "name" : "ChoCho's",
      "email" :  "ken1204@naver.com",
      "address" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "capacity" : 5,
      "rent_price" : 20000,
      "description" : "In Seoul with good accessibility.",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    },
   ],
 }
```
**[⬆ 맨 위로 가기](#)**

### 부엌 상세 정보 조회 GET /kitchens/kitchens_by_id/{kitchenId}&type=single
- 부엌의 상세 정보를 조회합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| kitchenId (query string) | string | 부엌의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "kitchen" : 
     {
      "_id" : "60d5ace44d36a66490a49a3a",
      "images" : [
        0 : "uploads/1624616152354_MAIN_kitchen.jpg",
        1 : "uploads/1624616158669_Detail_kitchen.jpg",
        2 : "uploads/1624616158669_Detail_kitchen2.jpg",
        3 : "uploads/1624616158669_Detail_kitchen3.jpg",
      ],
      "name" : "ChoCho's",
      "email" :  "ken1204@naver.com",
      "address" : "314, Hangang-daero, Yongsan-gu, Seoul",
      "capacity" : 5,
      "rent_price" : 20000,
      "description" : "In Seoul with good accessibility.",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    }
 }
```

### 특정 호스트 또는 댓글의 좋아요 개수 조회 POST /like/number-of-likes
- 특정 호스트 또는 댓글의 좋아요 개수를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 좋아요가 표시된 호스트의 고유 id입니다.
| reviewId | string | 좋아요가 표시된 댓글의 고유 id입니다.
| userId | string | 좋아요를 누른 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "likes.length" : 3,
 }
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트 또는 댓글의 싫어요 개수 조회 POST /like/number-of-dislikes
- 특정 호스트 또는 댓글의 싫어요 개수를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 싫어요가 표시된 호스트의 고유 id입니다.
| reviewId | string | 싫어요가 표시된 댓글의 고유 id입니다.
| userId | string | 싫어요를 누른 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "dislikes.length" : 5,
}
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트 또는 댓글의 좋아요 여부 확인 POST /like/liked
- 특정 호스트 또는 댓글에 이미 좋아요가 있는지를 확인합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 좋아요가 표시된 호스트의 고유 id입니다.
| reviewId | string | 좋이요가 표시된 댓글의 고유 id입니다.
| userId | string | 좋아요를 누른 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "liked" : false,
}
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트 또는 댓글의 싫어요 여부 확인 POST /like/disliked
- 특정 호스트 또는 댓글에 이미 싫어요가 있는지를 확인합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 싫어요가 표시된 호스트의 고유 id입니다.
| reviewId | string | 싫어요가 표시된 댓글의 고유 id입니다.
| userId | string | 싫어요를 누른 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "disliked" : true,
}
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트 또는 댓글에 좋아요 추가 POST /like/up-like
- 특정 호스트 또는 댓글에 좋아요를 추가합니다. 싫어요가 눌려 있는 호스트 또는 댓글이라면, 싫어요를 DB에서 삭제하고 삭제된 싫어요를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 좋아요를 누른 호스트의 고유 id입니다.
| reviewId | string | 좋아요를 누른 댓글의 고유 id입니다.
| userId | string | 좋아요를 추가한 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "dislikeResult" :
    {
      "_id" : "60d5ace44d36a66490a49a3a",
      "hostId" : "60d5889010eedb34205360c8",
      "userId" :  "60f6fe55e15b0a001550cf69",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    }
 }
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트 또는 댓글에 싫어요 추가 POST /like/up-dislike
- 특정 호스트 또는 댓글에 싫어요를 추가합니다. 좋아요가 눌려 있는 호스트 또는 댓글이라면, 좋아요를 DB에서 삭제하고 삭제된 좋아요를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 싫어요가 표시된 호스트의 고유 id입니다.
| reviewId | string | 싫어요가 표시된 댓글의 고유 id입니다.
| userId | string | 싫어요를 추가한 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "likeResult" : 
    {
      "_id" : "60d5ace44d36a66490a49a3a",
      "hostId" : "60d5889010eedb34205360c8",
      "userId" :  "60f6fe55e15b0a001550cf69",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    }
 }
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트 또는 댓글에 좋아요 삭제 POST /like/un-like
- 특정 호스트 또는 댓글에서 좋아요를 삭제합니다. 삭제된 좋아요를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 좋아요가 표시된 호스트의 고유 id입니다.
| reviewId | string | 좋아요가 표시된 댓글의 고유 id입니다.
| userId | string | 좋아요를 삭제한 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "result" : 
    {
      "_id" : "60d5ace44d36a66490a49a3a",
      "hostId" : "60d5889010eedb34205360c8",
      "userId" :  "60f6fe55e15b0a001550cf69",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    }
 }
```
**[⬆ 맨 위로 가기](#)**

### 특정 호스트 또는 댓글에 싫어요 삭제 POST /like/un-dislike
- 특정 호스트 또는 댓글에서 싫어요를 삭제합니다. 삭제된 싫어요를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 싫어요가 표시된 호스트의 고유 id입니다.
| reviewId | string | 싫어요가 표시된 댓글의 고유 id입니다.
| userId | string | 싫어요를 삭제한 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "result" : 
    {
      "_id" : "60d5ace44d36a66490a49a3a",
      "hostId" : "60d5889010eedb34205360c8",
      "userId" :  "60f6fe55e15b0a001550cf69",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    }
 }
```

**[⬆ 맨 위로 가기](#)**

### 댓글 등록 POST /reviews/save-review
- 특정 호스트에게 댓글을 추가합니다. 추가한 댓글을 반환합니다. 

**Request parameters**
| Parameter | Type | Description
|--|--|--
| writer | string | 댓글을 작성한 사용자의 고유 id입니다.
| hostId | string | 댓글이 추가된 호스트의 고유 id입니다.
| content | string | 댓글의 내용입니다.
| responseTo | string | 답글이 된다면, 그 부모가 되는 댓글의 고유 id입니다.


**Response**
```json
{
  "success" : true,
  "review" : 
    {
      "_id" : "60d5ace44d36a66490a49a3a",
      "writer" :  "60f6fe55e15b0a001550cf69",
      "hostId" : "60d5889010eedb34205360c8",
      "content" : "이거 정말 맛있네요!",
      "responseTo" : "60f6fe55e15b0a001550cf69",
      "createdAt": "2021-06-25T10:16:04.554+00:00",
      "updatedAt": "2021-06-25T10:16:04.554+00:00",
    }
 }
```

**[⬆ 맨 위로 가기](#)**

### 특정 호스트에 대한 댓글 목록 조회 POST /reviews/show-reviews
- 특정 호스트에 대한 댓글 목록을 조회합니다. 댓글 목록이 담긴 배열을 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 댓글 목록을 조회할 호스트의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "reviews" : [
    0 : {
         "_id" : "60d5ace44d36a66490a49a3a",
         "writer" :  "60f6fe55e15b0a001550cf69",
         "hostId" : "60d5889010eedb34205360c8",
         "content" : "이거 정말 맛있네요!",
         "responseTo" : "60f6fe55e15b0a001550cf69",
         "createdAt": "2021-06-25T10:16:04.554+00:00",
         "updatedAt": "2021-06-25T10:16:04.554+00:00",
        },
   ]
 }
```

**[⬆ 맨 위로 가기](#)**

### 댓글 수정 POST /reviews/correct-review
- 댓글을 수정합니다. 수정된 댓글을 포함한 전체 댓글 배열을 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| reviewId | string | 수정할 댓글의 고유 id입니다.
| content | string | 수정된 댓글 내용입니다.
| hostId | string | 수정된 댓글이 적힌 host의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "reviews" : [
    0 : {
         "_id" : "60d5ace44d36a66490a49a3a",
         "writer" :  "60f6fe55e15b0a001550cf69",
         "hostId" : "60d5889010eedb34205360c8",
         "content" : "이거 정말 맛있네요!",
         "responseTo" : "60f6fe55e15b0a001550cf69",
         "createdAt": "2021-06-25T10:16:04.554+00:00",
         "updatedAt": "2021-06-25T10:16:04.554+00:00",
        },
   ]
 }
```

**[⬆ 맨 위로 가기](#)**

### 댓글 삭제 POST /reviews/delete-review
- 댓글을 삭제합니다. 삭제된 댓글의 고유 id를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| reviewId | string | 삭제할 댓글의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "deletedId" : "60f6fe55e15b0a001550cf69",
 }
```

**[⬆ 맨 위로 가기](#)**

### 특정 호스트에 대한 팔로우 개수 조회 POST /follow/follow-number
- 특정 호스트에 대한 팔로우 개수를 조회합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 팔로우 개수를 조회할 호스트의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "followNumber" : 6,
 }
```

**[⬆ 맨 위로 가기](#)**

### 특정 호스트에 대한 팔로우 여부 확인 POST /follow/followed
- 특정 호스트에 대한 팔로우 여부를 확인합니다. 반환 값 타입은 boolean입니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 팔로우 여부를 확인할 호스트의 고유 id입니다.
| userFrom | string | 팔로우를 한 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "followed" : true,
 }
```

**[⬆ 맨 위로 가기](#)**

### 특정 호스트에 대한 팔로워 목록 조회 POST /follow/show-host-followers
- 특정 호스트에 대한 팔로워 목록을 조회합니다. 팔로워 목록이 담긴 배열을 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 팔로워 목록을 확인할 호스트의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "followers" : [
    0 : {
         "_id" : "60d5ace44d36a66490a49a3a",
         "userFrom" :  "60f6fe55e15b0a001550cf69",
         "hostId" : "60d5889010eedb34205360c8",
         "hostName" : "Jong-Hun",
         "createdAt": "2021-06-25T10:16:04.554+00:00",
         "updatedAt": "2021-06-25T10:16:04.554+00:00",
        },
   ]
 }
```

**[⬆ 맨 위로 가기](#)**

### 특정 호스트에 대해 팔로우 취소 POST /follow/removeFollow
- 특정 호스트에 대해 팔로우를 취소합니다. 취소된 팔로우 객체를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 취소된 팔로우에 대한 호스트의 고유 id입니다.
| userFrom | string | 팔로우를 취소한 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "doc" : {
         "_id" : "60d5ace44d36a66490a49a3a",
         "userFrom" :  "60f6fe55e15b0a001550cf69",
         "hostId" : "60d5889010eedb34205360c8",
         "hostName" : "Jong-Hun",
         "createdAt": "2021-06-25T10:16:04.554+00:00",
         "updatedAt": "2021-06-25T10:16:04.554+00:00",
        },
 }
```

**[⬆ 맨 위로 가기](#)**

### 특정 호스트에 대해 팔로우 추가 POST /follow/addFollow
- 특정 호스트에 대해 팔로우를 추가합니다. 추가된 팔로우 객체를 반환합니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| hostId | string | 추가된 팔로우에 대한 호스트의 고유 id입니다.
| userFrom | string | 팔로우를 추가한 사용자의 고유 id입니다.

**Response**
```json
{
  "success" : true,
  "doc" : {
         "_id" : "60d5ace44d36a66490a49a3a",
         "userFrom" :  "60f6fe55e15b0a001550cf69",
         "hostId" : "60d5889010eedb34205360c8",
         "hostName" : "Jong-Hun",
         "createdAt": "2021-06-25T10:16:04.554+00:00",
         "updatedAt": "2021-06-25T10:16:04.554+00:00",
        },
 }
```

**[⬆ 맨 위로 가기](#)**