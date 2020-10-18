## 유저 관련

### 유저 정보 로드
유저의 기본 정보를 불러옵니다.

**[Request]**
```
GET /api/users
{
    "query" : {
        "user_id" : (유저 아이디)
    }
}
```
query로 `user_id`를 보냄

**[Response]**
* 유저가 존재할 경우
```
HTTP 200
{
    success : true,
    data : result,
    message : `${user_id} 의 정보`
}
```
* 유저가 없는 경우
```
HTTP 404
{
    success : false,
    message : `${user_id}는 없는 유저입니다.`
}
```

### 회원 탈퇴
유저의 계정을 삭제합니다.

**[Request]**
```
DELETE /api/users
{
    "body" : {
        "user_id" : (유저 아이디),
        "user_pw" : (유저 비밀번호)
    }
}
```
body로 `user_id`, `user_pw`를 보냄

**[Response]**
* 아이디가 존재하며 현재 비밀번호가 일치하는 경우
```
HTTP 200
{
    success : true,
    message : `${user_id} : 회원탈퇴`
}
```

### 패스워드 변경
유저의 비밀번호를 변경합니다.

**[Request]**
```
PUT /api/users/password
{
    "body" : {
        "user_id" : (유저 아이디),
        "user_prev_pw" : (현재 비밀번호),
        "user_want_pw" : (변경할 비밀번호)
    }
}
```
body로 `user_id`, `user_prev_pw`, `user_want_pw` 를 보냄

**[Response]**
* 아이디가 존재하며 현재 비밀번호가 일치하는 경우(정상 요청)
```
HTTP 200
{
    success : true,
    message : `${user_id}의 비밀번호가 변경되었습니다.`
}
```
* 아이디가 없거나, 현재 비밀번호가 틀린 경우(비정상 요청)
```
HTTP 400
{
    success : false,
    message : `아이디 혹은 비밀번호가 틀렸습니다.`
}
```