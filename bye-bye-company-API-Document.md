# bye bye company API Document

## HOST

[http://localhost:3000/](http://localhost:3000/)

## API

name | method | uri
--- | --- | ---
[kakao 로그인](#kakao-로그인) | GET | /auth/login/kakao

### 월별 급여 정보 가져오기

**URI**
```
GET /auth/login/kakao
```
**REQUEST**
```
body 없음
```
**RESPONSE**
200 : OK
```
[
   { "status": "200 : OK" }
]
```
**DESCRIPTION OF THE FIELD**

parameter|type|description
---|---|---
status|string|http 상태코드