# bye bye company API Document

## HOST

[http://localhost:3000/](http://localhost:3000/)

## API

name | method | uri
--- | --- | ---
[kakao 로그인](#kakao-로그인) | GET | /auth/login/kakao
[내정보 작성하기](#내정보-작성하기) | POST | /user/{userId}/info
[내정보 조회하기](#내정보-조회하기) | GET | /user/{userId}/info

### kakao 로그인

**URI**
```
GET /auth/login/kakao
```
**REQUEST**
```
body 없음
```
**RESPONSE**

로그인 성공시
```
"Successful Login !"
```

로그인 실패시
```
"Login Failed !"
```

### 내정보 작성하기

**URI**
```
POST /user/{userId}/info
```
**REQUEST**
```json
[
   {
      "join_year": "2018",
      "join_month": "07",
      "join_day": "28",
      "company_name": "오프널",
      "department": "개발팀",
      "position": "개발자",
      "max_reason": 3
   }
]
```
**RESPONSE**

200 : OK
```
[
   { "status": "200 : OK" }
]
```
404 : NOT FOUND
```
미구현
```
500 : INTERNAL SERVER ERROR
```
미구현
```
**DESCRIPTION OF THE FIELD**

key|type|description
---|---|---
join_year|string|입사연도
join_month|string|입사월
join_day|string|입사일
company_name|string|회사명
department|string|소속
position|string|직위
max_reason|int|사직사유 최대 개수

### 내정보 조회하기

**URI**
```
GET /user/{userId}/info
```
**REQUEST**
```
body 없음
```
**RESPONSE**
```json
[
   {
      "join_year": "2018",
      "join_month": "07",
      "join_day": "28",
      "company_name": "오프널",
      "department": "개발팀",
      "position": "개발자",
      "max_reason": 3
   }
]
```
**DESCRIPTION OF THE FIELD**

key|type|description
---|---|---
join_year|string|입사연도
join_month|string|입사월
join_day|string|입사일
company_name|string|회사명
department|string|소속
position|string|직위
max_reason|int|사직사유 최대 개수