# UserService Server
회원을 관리하는 기능을 제공하는 서버

# REST API

### URI : `POST` /user/account
유저를 생성하는 API

#### Parameters

| name     |  type  | Description | Default |
| :------- | :----: | :---------: | :-----: |
| email    | String | 유저 이메일 |         |
| password | String |  패스워드   |         |
| nickName | String | 유저 닉네임 |         |



#### Responses
```json
{
    "status": "ok",
    "message": "유저 생성 성공"
}
```



---


### URI : `POST` /user/login
유저 로그인 하는 API

#### Parameters

| name     |  type  | Description | Default |
| :------- | :----: | :---------: | :-----: |
| email    | String | 유저 이메일 |         |
| password | String |  패스워드   |         |



#### Responses
```json
{
    "status": "ok",
    "message": "유저 로그인 성공",
    "accessToken": "",
    "refreshToken": "",
    "userInfo": {
        "id": 1,
        "email": "test1@test.com",
        "nickName": "test1",
        "imagePath": "https://..."
    }
}
```



---


### URI : `PUT` /user/account
유저 정보를 수정하는 API

#### Parameters

| name     |  type  |    Description     | Default |
| :------- | :----: | :----------------: | :-----: |
| email    | String |    유저 이메일     |         |
| password | String |      패스워드      |         |
| nickName | String |    유저 닉네임     |         |
| file     |  File  | 유저 프로필 이미지 |         |



#### Responses
```json
{
    "status": "ok",
    "message": "유저 변경 성공"
}
```



---


### URI : `POST` /user/email/{email}/authentication
가입하려는 유저의 이메일에 대한 인증 요청하는 API

 


#### Responses
```json
{
    "status": "ok",
    "message": "유저 인증 메일 발송 성공"
}
```



---

### URI : `GET` /user/email/{email}/authentication

가입하려는 유저의 이메일에 대한 인증 결과를 확인하는 API

 

#### Responses
```json
{
    "status": "ok",
    "message": "유저 생성 성공"
}
```
