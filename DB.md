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

4) 데이터 수정 cr Update d

update student2 set s_en =100 where s_no=10;
       테이블명     column명         위치

5) 데이터삭제 cru Delete

delete student2 where s_no = '5';
        테이블명      위치

```

## not null , primary key 옵션

테이블 생성시 null 값을 두면 추후 계산 등 데이터 이용에 애로사항이 있으므로 기본적으로 not null을 넣는 것을 추천.

-- not null : 사실상 기본, 필수

-- primary key : not null + 중복 불허

-- 그 테이블을 대표하는 값 => 테이블 하나에는 pk 하나 있는게 좋음

예시
```
create table Student2(
	s_no number(2) primary key,
	s_name varchar2(50 char) not null,
	s_age number(3) not null,
	s_ko number(3) not null,
	s_en number(3) not null,
	s_ma number(3) not null
);
```

### 날짜데이터입력

```
--	sysdate: 현재시간날짜(java의 date)
//에시
insert into snack values(1,'양파링','농심',60,1000, sysdate);

-- 특정시간날짜 :
-- to_date('값','패턴');
--               YYYY MM DD HH : MI : SS

//예시
insert into snack values(3,'꼬칼콘','롯데', 70.5 ,1300, to_date('2021-12-01','YYYY-MM-DD') );
```

### sequence 사용
```

create sequence snack_seq;
insert into snack values(snack_seq.nextval,'양파링','농심',60,1000, sysdate);

//시퀀스명.nextval 로 숫자를 자동으로 올려서 입력가능.

```

# SELECT의 활용

원하는 colunm만 조회가능
```select s_name,s_price,s_weight from snack;```

as로 필드명 변경가능
```select s_name,s_maker as jejosa,s_price,s_exp from snack;```

round로 반올림가능
```select s_name,s_maker,s_price,round(s_price/s_weight) as s_g from snack;```

오라클 통계함수 사용 가능 ex) max, min, sum ,avg ,count...

```
-- 제일 싼과자
select min(s_price) from snack;

--유통기한이 제일 오래 남은 과자
select max(s_exp) from snack;

-- 과자가 총 몇개 ? count 레코드(행) 세는 특성상 뭘써도 같음
select count(s_num) from snack;
select count(s_name) from snack;
select count(*) from snack;

```

조건 추가하여 조회
```
select s_name,s_price,s_maker from snack where s_name = '고래밥';

--농심 과자의 이름과 가격
select s_name,s_price from snack where s_maker = '농심';

--농심 과자의 평균가격

select avg(s_price) from snack where s_maker='농심';

-- 먹으면 안되는 과자의 이름, 가격
select s_name, s_price from snack where s_exp < sysdate
```

글자 포함하여 검색하기

```
--'%ㅋ' : ㅋ로 끝나는거
--'ㅋ%' : ㅋ로 시작하는거
--'%ㅋ%' : ㅋ 포함하는거

--깡으로 끝나는 시리즈 과자의 이름, 가격

select s_name, s_price from snack where s_name like '%깡';

-- 쉐이크(딸기), 쉐이크(바닐라), 초코쉐이크, 민트쉐이크
select * from snack where s_name like '%쉐이크%'

```

## subQuery
쿼리 이중 사용


```
-- 제일 비싼과자(이름,제조사,가격)
select s_name,s_maker,s_price from snack where s_price= (select max(s_price) from snack);


-- 평균가 보다 비싼 과자 이름,가격

select s_name, s_price from snack where s_price > (select avg(s_price)from snack);

--제일 무거운 과자 이름, 가격

select s_name, s_price from snack where s_weight = (select max(s_weight)from snack);



-- 농심과자의 평균가보다 비싼 과자의 정보 전체

select * from snack where s_price > (select avg(s_price) from snack where s_maker = '농심');
```






