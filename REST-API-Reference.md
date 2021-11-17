### Apis
| [users](#users)  | [hosts](#hosts) | [events](#events)  | [kitchens](#kitchens)  | [like](#like)  |[reviews](#reviews) | [follow](#follows) |
| :--------: | :--------: | :--------: | :--------: | :--------: |:--------: | :--------: |


### users
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-POST-/users/register) | 
| **POST** /users/login | [로그인](#로그인-POST-/users/login ) | 
| **POST** /users/auth | [권한 관리](#권한-관리-POST-/users/auth ) | 


### hosts
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-POST-/users/register) | 

### events
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-POST-/users/register) | 

### kitchens
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-POST-/users/register) | 

### like
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-POST-/users/register) | 

### reviews
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-POST-/users/register) | 

### follow
| Members | Descriptions |
|--|--|
| **POST** /users/register | [회원가입](#회원가입-POST-/users/register) |

#### 회원가입 POST /users/register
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

**[⬆ 맨 위로 가기](#)**