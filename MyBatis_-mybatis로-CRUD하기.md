# mybatis로 CRUD하기

maven으로 라이브러리 관리. 기본적으로 mybatis, ojbc8 필요


## 1. MyBatis C (insert)

만들어진 sql 세션 (ss) 에서 insert 선택, 파라미터의 statement부분은 namespace.mapper의 insert문 id, 

object parameter 부분에는 db입력을 위한 object 파라미터를 입력한다.

*mybatis는 자동 commit이 해제되기 떄문에 commit함수를 실행해야 적용이된다.

```java

public class InsertMain {
public static void main(String[] args) {
	
	try {
		String resource = "config.xml";  // 서버정보 담긴파일(DBManager.java)
		
		// config.xml에서 데이터를 읽어낼 수 있는 빨대 is
		InputStream is = Resources.getResourceAsStream(resource);
			
			SqlSessionFactoryBuilder ssfb = new SqlSessionFactoryBuilder(); // 공장빌더
			SqlSessionFactory ssf = ssfb.build(is); // 공장( 빌더가 설계도를 가지고 만드는거)
			SqlSession ss = ssf.openSession(); // 공장 문연거
			
			System.out.println("성공");
			
		//등록
			
			Scanner k = new Scanner(System.in);
			System.out.println("==커피등록==");
			System.out.println("커피명: ");
			String name = k.next();
			
			System.out.println("가격: ");
			int price = k.nextInt();
			
			Coffee c = new Coffee(name, price);
			
			if(ss.insert("hsqqq.regCoffee", c) == 1) {
				System.out.println("커피등록성공!");
				//여기까지하면 되는게아니고 실제서버에 반영하려면 커밋
				//mybatis가 auto commit을 해제하기때문에
				
				
				ss.commit();
				
			}
		
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

```


xml 파일

parmeterType => db입력시 가져가는 패러미터의 타입확인.

변수는 #{} 을 사용하여 입력한다. 

parmeterType 에 String 도 사용가능.


```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="hsqqq">

<insert id="regCoffee" parameterType="com.hs.mb.Coffee">
	insert into coffee2 values (#{c_name},#{c_price})
</insert>

```

## 2. Mybatis R (select)

 mybatis로 셀렉트하면

 jsp에서 했던 execute 실행해서 rs에 담아서 빈 -> 객체 -> arraylist에 추가...

 그걸 자동으로 다 해줌(mybatis가)
			
 사용하기 위해서 규칙을 따라아함
			
 자바빈 멤버변수명 = db필드명으로 사용해야한다.


### 2-1. 일반 select

```java
public class SelectMain {
public static void main(String[] args) {
	try {
		String resource = "config.xml";  // 서버정보 담긴파일(DBManager.java)
		
		// config.xml에서 데이터를 읽어낼 수 있는 빨대 is
		InputStream is = Resources.getResourceAsStream(resource);
			
			SqlSessionFactoryBuilder ssfb = new SqlSessionFactoryBuilder(); // 공장빌더
			SqlSessionFactory ssf = ssfb.build(is); // 공장( 빌더가 설계도를 가지고 만드는거)
			SqlSession ss = ssf.openSession(); // 공장 문연거
			
			System.out.println("성공");
			

			List<Coffee> coffees = ss.selectList("hsqqq.getAllCoffee");
			
			
			for (Coffee c : coffees) {
				System.out.println(c.getC_name());
				System.out.println(c.getC_price());
				System.out.println("-----------");
			}
		
		} catch (Exception e) {
			e.printStackTrace();
		}

```


### 2-2 포함하는 단어 검색


```java
Scanner k = new Scanner(System.in);
			System.out.println("이름입력");
			String name = k.next();
			
			Coffee cc = new Coffee(name,0); // price 사용안하니 아무거나입력
			
			List<Coffee> coffees = ss.selectList("hsqqq.searchCoffee",cc); // 검색을위한 parameter객체 넘겨주기

			
			for (Coffee c : coffees) {
				System.out.println(c.getC_name());
				System.out.println(c.getC_price());
				System.out.println("-----------");

```

### 2-3 얼마이상~ 검색

```java
//입력한 가격이하의 커피검색
			
			Scanner k = new Scanner(System.in);
			System.out.println("얼마이하검색? : ");
			int price = k.nextInt();
			
			Coffee cc = new Coffee("a",price); //name값안쓰니까 아무거나입력
			
			List<Coffee> coffees = ss.selectList("hsqqq.searchCoffee2",cc);
			
			for (Coffee c : coffees) {
				System.out.println(c.getC_name());
				System.out.println(c.getC_price());
				System.out.println("-----------");
```

### 2-4 얼마이상 얼마이하 검색 (map 사용)


```java
Scanner k = new Scanner(System.in);
			System.out.println("얼마이상검색? : ");
			int priceFrom = k.nextInt();
			
			System.out.println("얼마이하검색? : ");
			int priceTo = k.nextInt();
			
			Map<String, Integer> price = new HashMap<String, Integer>();
			
			price.put("priceFrom", priceFrom);
			price.put("priceTo", priceTo);
			
			List<Coffee> coffees = ss.selectList("hsqqq.searchCoffee3",price);
			
			for (Coffee c : coffees) {
				System.out.println(c.getC_name());
				System.out.println(c.getC_price());
				System.out.println("-----------");
			}
		
		} catch (Exception e) {
			e.printStackTrace();
		}
```



xml파일

resultType = select 실행내용을 돌려받을 양식. db필드명 = java빈 객체명 이어야함!

select에 parameterType이 필요한 경우 resultType == parameterType이면 parameterType 생략가능.

where ~like 입력 필요시 기존 jdbc oracle문에 입력하는 것처럼 '%'||변수 ||'%' 로 입력.

꺽쇠의 경우 입력이 안되기 태그로 인식이 되기때문에 <![CDATA[ < ]]> 혹은 &gt 로입력해야한다.



```xml

<select id="getAllCoffee" resultType="com.hs.mb.Coffee">
	select * from coffee2 
</select>

<select id="searchCoffee" resultType="com.hs.mb.Coffee" parameterType="com.hs.mb.Coffee">
	select * from coffee2 where c_name like '%'||#{c_name}||'%'
</select>

<select id="searchCoffee2" resultType="com.hs.mb.Coffee">
	select * from coffee2 where c_price <![CDATA[ < ]]>= #{c_price}
</select>

<select id="searchCoffee3" resultType="com.hs.mb.Coffee" parameterType="map">
	select * from coffee2 where c_price <![CDATA[ < ]]>= #{priceTo} and c_price >= #{priceFrom}
</select>

```


## 3. Mybatis U (update)

000원 이상~ 인 커피를 000원으로 수정

새 객체로 숫자를 2개가져가서 변경하기

```java
Scanner k = new Scanner(System.in);

			System.out.println("얼마이상? : ");
			int oldPrice = k.nextInt();
			
			System.out.println("얼마로 수정? : ");
			int newPrice = k.nextInt();
			
			CoffeePirce cp = new CoffeePirce(oldPrice, newPrice);
                       // 새 객체로 숫자 2개 가져가기

			
			if(ss.update("hsqqq.updatePrice2", cp) >= 1){ // 적용되는 행수가 1행이상이므로 >= 사용
				System.out.println("수정성공");
				ss.commit();
			}
			
		
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}


```

xml파일

```xml
<update id="updatePrice2" parameterType="map">
	update coffee2 set c_price = #{newPrice} where c_price >= #{oldPrice}
</update>

```

## 4. Mybatis D (delete)

```java

//커피명으로 삭제
			
			Scanner k = new Scanner(System.in);
			
			System.out.println("삭제할커피명: ");
			String name = k.next();
			
			Coffee c = new Coffee(name, 0);
			
			if(ss.delete("hsqqq.deleteCoffee", c) == 1){
				System.out.println("삭제성공");
				
				ss.commit();
			}
			
		
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
```

xml파일

```xml
<delete id="deleteCoffee" parameterType="com.hs.mb.Coffee">
	delete coffee2 where c_name = #{c_name}
</delete>
```


