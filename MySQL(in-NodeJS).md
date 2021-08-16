### Error 발생 시

* Case 1. (MySql DB 연결 시 발생하는 Error)\
_Err Msg : Could not acquire management access for admionistration._\
DB Version의 문제로, 8.0.20 이전의 Version으로 설치하여 사용할 경우 Error가 발생하지 않음.

* Case 2. (Node JS 연동 시 발생하는 Error)\
_Err Msg : ER_NOT_SUPPORTED_AUTH_MODE: Client does not support authentication protocol requested by server; consider upgrading MySQL client_\
아래의 Query를 사용할 경우 Error가 발생하지 않음을 확인함.\
ALTER USER '[Account]'@'localhost' IDENTIFIED WITH mysql_native_password BY '[PWD]'

> Case 2 출처 : https://stackoverflow.com/questions/50093144/mysql-8-0-client-does-not-support-authentication-protocol-requested-by-server