# DB(데이터 저장)

데이터를 영원히 보관하려면 HDD에 써야되는데..
단순한 txt 파일 같은 경우

- 다양한 기능(검색, 수정, 통계, ..) 구현 불편.
- 파일관리 허술

좀 더 안전한 파일로 : db
 아무나 못지우고, 아무나 수정 못하고
 다양한 기능( 특정한 데이터를 지운다, 특정 데이터 수정..)

이런 DB를 관리하기 위한 언어가 SQL (Structured Query Language, 구조적 질의 언어).

우리는 Oracle SQL을 사용한다.

# 설치

오라클 설치 후(18버전 사용), 

cmd

sqlplus : 오라클 db접속 프로그램명
/ : 지금 접속한 OS의 계정을 써서
as sysdba : 관리자 권한으로

sqlplus / as sysdba 

입력 후 계정 생성, 비밀번호 생성

create user 아이디 identified by 비번;
create user hs identified by hs;

이제 그 아이디에 권한을 부여
grant connect, resource, dba to c##hs;

sqlplus c##hs/hs@localhost:1521/xe // 로 접속이 되면 성공.



