# bye bye company Database Structure

## tables
name | description
--- | ---
[sessions](#sessions) | 세션정보
[users](#users) | 유저의 로그인 정보
[users_info](#users_info) | 유저정보
[resignations](#resignations) | 사직서정보

### sessions
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
session_id|VARCHAR(255)|세션 id|ㅇ|ㅇ|
expires|INT(11)|세션 만료 시간| |ㅇ|
data|TEXT|세션 데이터| |ㅇ|


### users
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
id|VARCHAR(255)|유저 로그인 id|ㅇ|ㅇ|
name|VARCHAR(255)|유저명| |ㅇ|
provider|VARCHAR(255)|로그인 수단(kakao/facebook/...)| |ㅇ|

### users_info
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
user_id|VARCHAR(255)|유저 로그인 id|ㅇ|ㅇ|
join_year|VARCHAR(255)|입사연도| |ㅇ|
join_month|VARCHAR(255)|입사월| |ㅇ|
join_day|VARCHAR(255)|입사일| |ㅇ|
company_name|VARCHAR(255)|회사명| |ㅇ|
department|VARCHAR(255)|소속| |ㅇ|
position|VARCHAR(255)|직위| |ㅇ|
resignation_num|INT(11)|작성한 사직서 개수| |ㅇ|

### resignations
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
user_id|VARCHAR(255)|유저 로그인 id|ㅇ|ㅇ|
resignation_id|VARCHAR(255)|사직서 id (PK)|ㅇ|ㅇ|ㅇ
before_first_reason|VARCHAR(255)|변경 전 첫번째 사유| | |
before_second_reason|VARCHAR(255)|변경 전 두번째 사유| | |
before_third_reason|VARCHAR(255)|변경 전 세번째 사유| | |
after_first_reason|VARCHAR(255)|변경 후 첫번째 사유| | |
after_second_reason|VARCHAR(255)|변경 후 두번째 사유| | |
after_third_reason|VARCHAR(255)|변경 후 세번째 사유| | |
reason_num|INT(11)|사유 개수| |ㅇ|
date|VARCHAR(255)|사직서 작성일자| | |