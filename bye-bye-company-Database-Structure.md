# bye bye company Database Structure

## tables
name | description
--- | ---
[sessions](#sessions) | 세션 정보
[users](#users) | 유저의 로그인 정보
[users_info](#users_info) | 유저정보
[resignations](#resignations) | 사직서정보
[resignation_reasons](#resignation_reasons) | 보통의 사직사유
[keyword_dictionary](#keyword_dictionary) | 사유별 키워드 사전

### sessions
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
session_id|VARCHAR(128)|세션 id|ㅇ|ㅇ|
expires|INT(11)|세션 만료시간| |ㅇ|
data|TEXT|세션 데이터| | |

### users
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
id|VARCHAR(255)|유저 로그인 id|ㅇ|ㅇ|
name|VARCHAR(255)|유저명| |ㅇ|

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
resignation_id|INT(11)|사직서 id|ㅇ|ㅇ|
before_first_reason|VARCHAR(255)|변경 전 첫번째 사유| | |
before_second_reason|VARCHAR(255)|변경 전 두번째 사유| | |
before_third_reason|VARCHAR(255)|변경 전 세번째 사유| | |
after_first_reason|VARCHAR(255)|변경 후 첫번째 사유| | |
after_second_reason|VARCHAR(255)|변경 후 두번째 사유| | |
after_third_reason|VARCHAR(255)|변경 후 세번째 사유| | |
reason_num|INT(11)|사유 개수| |ㅇ|
date|VARCHAR(255)|사직서 작성일자| | |

### resignation_reasons
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
id|INT(11)|보통의 사직사유 id|ㅇ|ㅇ|ㅇ
reason|VARCHAR(255)|보통의 사직사유| |ㅇ|

### keyword_dictionary
column|datatype|description|PK|NN|AI
---|---|---|---|---|---
reason_id|INT(11)|보통의 사직사유 id|ㅇ|ㅇ|
num|INT(11)|키워드 번호|ㅇ|ㅇ|
keyword|VARCHAR(255)|키워드 내용| | |