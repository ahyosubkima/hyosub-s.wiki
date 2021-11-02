# RDBMS

- 관계형 모델을 기반으로 하는 DBMS 유형

- 테이블이 서로 연관 되어 있어 일반 DBMS 보다 효율적으로 데이터를 저장, 구성, 관리할 수 있다.

- 데이터의 중복 최소화

등등 의 장점이 있다.

# 관계형 데이터베이스 예제

데이터를 연관 시켜 중복을 줄인다.

```oracle
create table menu(
	m_no number(3) primary key,
	m_name varchar2(20 char) not null,
	m_price number(5) not null,
	m_place number(3) not null  // m_place = r_no
);

create table restaurant(
	r_no number(3) primary key,
	r_name varchar2(30 char)not null,
	r_place varchar2(20 char) not null
);

create table human(
	h_no number(3) primary key, // h_no = o_ceo
	h_name varchar2(30 char)not null,
	h_birth date not null
);

create table owner(
	o_no number(3) primary key,
	o_ceo number(3) not null,
	o_restaurant number(3) not null // o_restaurant = r_no
);

create sequence menu_seq;
create sequence restaurant_seq;
create sequence human_seq;
create sequence owner_seq;

insert into menu values (menu_seq.nextval, '돼지곱창', 10000, 1);
insert into menu values (menu_seq.nextval, '소곱창', 15000, 1);
insert into menu values (menu_seq.nextval, '야채곱창', 9000, 2);
insert into menu values (menu_seq.nextval, '카페라떼', 6000, 3);
insert into menu values (menu_seq.nextval, '아메리카노', 4000, 3);
insert into menu values (menu_seq.nextval, '돌체라떼', 7000, 4);



insert into restaurant values(restaurant_seq.nextval, '황소곱창', '종로');
insert into restaurant values(restaurant_seq.nextval, '동대문곱창', '동대문');
insert into restaurant values(restaurant_seq.nextval, '황소곱창', '동대문');
insert into restaurant values(restaurant_seq.nextval, '스타벅스', '종로');
insert into restaurant values(restaurant_seq.nextval, '스타벅스', '강님');
insert into restaurant values(500, '스타벅스', '광화문');


insert into human values(human_seq.nextval,'김', to_date('1980-05-05','YYYY-MM-DD'));
insert into human values(human_seq.nextval,'나', to_date('1985-06-05','YYYY-MM-DD'));
insert into human values(human_seq.nextval,'박', to_date('1980-07-05','YYYY-MM-DD'));
insert into human values(human_seq.nextval,'이', to_date('1985-08-05','YYYY-MM-DD'));

insert into owner values(owner_seq.nextval, 1,1);
insert into owner values(owner_seq.nextval, 2,2);
insert into owner values(owner_seq.nextval, 3,3);
insert into owner values(owner_seq.nextval, 4,4);


// 서로 연관을 가지게 설정
```

## select 응용
```
-- 제일 싼 메뉴를 파는 식당의 이름과 위치

-- 알고 싶은 것은 식당 이름과 위치
select r_name, r_place from restaurant where r_no = (
select m_place from menu where m_price =(select min(m_price)from menu)
)
```
--subQuery를 이용하여 menu table에서  가장싼 메뉴를 찾아 해당 메뉴의 m_place값과 같은 r_no를 가진 1행을 호출

```
-- 곱창 시리즈는 어느 지역에 가면 먹을 수 있나? (어느가게? 가게이름,장소)

select r_name, r_place from restaurant where r_no in (
select m_place from menu where m_name like '%곱창%');
```
--비슷한 패턴이지만 subQuery에 리턴된 행이 2행 이상으로 in을 사용해야한다.

-- r_no =(select m_place... 사용시 ORA-01427 에러발생.



# Join
서로 다른 테이블을 연결하여 select 가능. where에 관계를 명시해 주어야한다. 

명시하지 않을 시 데이터로 만들 수 있는 모든 경우의 수 조회.

-- 스타벅스 종로 지점의 메뉴 이름과 가격( 레스토랑 정보도)

```
select m_name,m_price,r_name,r_place from menu, RESTAURANT where r_name ='스타벅스'and r_place='종로' and r_no=m_place;
```
-- r_no=m_place로 관계명시를 해줘야 제대로 이어진다


***

-- 최연장자 아저씨네 메뉴명, 메뉴가격

```
-- 제대로된내용
select m_name, m_price from menu,restaurant,human,owner
where r_no = m_place and h_no = o_ceo and o_restaurant = r_no
and h_birth =(select min(h_birth) from human);

--subQuery로 
select m_name, m_price from menu
where m_place in (
	select r_no
	from RESTAURANT
	where r_no = (
		select o_ceo
		from owner
		where o_ceo = (
			select h_no
			from HUMAN
				where h_birth =(
				select min(h_birth)
				from human
				)
		)
	)
);
```

# Update 

update에서는 where로 join이 안되므로 select로 우회해서 join 하는 방법 혹은 subQuery를 이용해야한다.

```

--- 돼지 곱창 가격 인상( 13000)
update menu set m_price = 13000 where m_name ='돼지곱창';

-- 제일 싼 메뉴 무료 이벤트
update menu set m_price = 0 where m_price = (select min(m_price)from menu);

-- 메뉴 전체의 평균 보다 비싼 메뉴를 10%할인
update menu set m_price= m_price*0.9 where m_price >= (select avg(m_price)from menu);

-- 동대문 지역 메뉴들 1000원 인상

update menu set m_price = m_price+1000
where m_place in(select r_no from restaurant where r_place ='동대문');


--업데이트 관계형성 찾아보기!!!!!!!!!!!!!!!!!!!!!
update (select m_price from menu, RESTAURANT where m_place = r_no and r_place = '동대문') set m_price = m_price +1000; 
------
-- 커피 중 '라떼' 종류의 가격을 500원인상
update menu set m_price = m_price +500 where m_name like '%라떼%';

```

# Delete 연습
```
---'라떼' 라는 글자가 들어간 메뉴 다 삭제
delete menu where m_name like '%라떼%';

-- 강남 스벅(메뉴 삭제)
delete menu where m_place =(select r_no from RESTAURANT where r_name ='스타벅스' and r_place ='강님');


-- 강남 스벅 (폐점)
delete RESTAURANT where r_name ='스타벅스'and r_place ='강님';

-- '곱창' 들어간 이름을 가진 매장의 메뉴를 다 삭제
delete menu where m_place in (select r_no from RESTAURANT where r_name like '%곱창%');
```





