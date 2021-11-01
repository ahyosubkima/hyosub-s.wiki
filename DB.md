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


# Oracle SQL 명령어

```
create table 테이블명(); // 테이블생성
   
insert into PRODUCT values ('볼펜',1000); // 데이터 삽입
   
select*from PRODUCT // 조회   

drop table person cascade constraint purge; // 테이블 삭제   

// oracle은 대/소문자 구분없이 다 대문자.   

//열 =field, 속성, column   

//행 = row 1행이 데이터 1개, record라고 함.   

```
```


//테이블 생성시 옵션 설정

자료형 

글자 (String)
	글자수 자리에
	- 3 => 3bytes 크기로저장
	한글: 1글자 3byte
	영어: 1글자 1byte
	- 3 char => 3글자


	char(글자수) - 불변
	char(3 char) => 무조건 3글자



	varchar2(글자수) - 가변
	varchar2(10 char) => 실제 글자수만큼만
	3글자만 저장하면 남는 공간은 반환

-----------------------------------------------

숫자

	number(자리수)
	number(3) :최대3자리 정수

	number(자리수, 자리수)
	number(5,2) : 전체가 5자리 소수점 이하 2자리
		123.12

-----------------------------------------------
날짜
	date
	sysdate 
```

# 생성예시

```
1)테이블 생성

	product - 이름, 가격
create table product(
	p_name varchar2(30 char),
	p_price number(7)
);

2) 값 넣기 C rud
insert into product values('pen',1000);

3)조회 c R ud

select * from product;
```







