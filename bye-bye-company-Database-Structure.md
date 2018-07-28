# bye bye company Database Structure

## tables
name | description
--- | ---
[sessions](#sessions) | 세션정보
[users](#users) | 유저의 로그인 정보
[users_info](#users_info) | 유저정보
[resignations](#resignations) | 사직서정보

### sessions
column|datatype|description
---|---|---
session_id|VARCHAR(255)|세션 id (PK)
expires|INT(11)|세션 만료 시간
data|TEXT|세션 데이터


### users
column|datatype|description
---|---|---
id|VARCHAR(255)|유저 로그인 id (PK)
name|VARCHAR(255)|유저명
provider|VARCHAR(255)|로그인 수단(kakao/facebook/...)

### users_info
column|datatype|description
---|---|---
user_id|VARCHAR(255)|유저 로그인 id (PK)
join_year|VARCHAR(255)|입사연도
join_month|VARCHAR(255)|입사월
join_day|VARCHAR(255)|입사일
company_name|VARCHAR(255)|회사명
department|VARCHAR(255)|소속
position|VARCHAR(255)|직위
resignation_num|INT(11)|작성한 사직서 개수

### resignations
column|datatype|description
---|---|---
user_id|VARCHAR(255)|유저 로그인 id (PK)
resignation_id|VARCHAR(255)|사직서 id (PK)
before_first_reason|VARCHAR(255)|변경 전 첫번째 사유
before_second_reason|VARCHAR(255)|변경 전 두번째 사유
before_third_reason|VARCHAR(255)|변경 전 세번째 사유
after_first_reason|VARCHAR(255)|변경 후 첫번째 사유
after_second_reason|VARCHAR(255)|변경 후 두번째 사유
after_third_reason|VARCHAR(255)|변경 후 세번째 사유
reason_num|INT(11)|사유 개수
date|VARCHAR(255)|사직서 작성일자