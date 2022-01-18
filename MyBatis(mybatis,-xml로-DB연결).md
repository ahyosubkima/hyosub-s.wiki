# 스프링,MyBatis 를 쓰는이유 = 유지보수를 편하게 하기 위해서

기본개념 : 수정이 일어날만한 부분을 외부파일에 작성하여 쓴다.

기본예제 1

```java

public class EMain {
public static void main(String[] args) {
	
	System.out.println(12);
	
	// 물건을 샀는데 포인트 적립
	// 구매가격: 1000
	// 적립포인트 :100
	// 10%
	
	Scanner k = new Scanner(System.in);
	
	System.out.println("구매가격:");
	int price = k.nextInt();
	
	try {
		
	
	FileReader fr = new FileReader("C:\\Users\\user\\Desktop\\qqq/pointRate.txt");
	// 역슬러시 두개 혹은 슬러시가 폴더찾기
	BufferedReader br = new BufferedReader(fr); //버퍼리더로 파일가져옴
	String pr = br.readLine(); //버퍼리더로 라인을 읽어 String으로 저장
	
	
	double pointRate = Double.parseDouble(pr)// 스트링을 더블로 캐스팅 
	double point = price * pointRate;
	
	
	System.out.printf("적립포인트: %.1f점", point);
	} catch (Exception e) {
		e.printStackTrace();
		// TODO: handle exception
	}
}
	
}

```

# Mybatis

- 유지보수를 편하게 하기 위해서 외부파일을 어떤형식을 쓸 지 약속 되어있다.

XML : 각종 설정파일에서 사용
JSON : 네트워크 상에서 데이터를 주고 받을 때 사용.

- JDBC로 자바와 오라클DB를 연결할 때 작성한 내용들 (uri,아이디,비밀번호) + SQL문 내용 (CRUD)

- 바뀔수 있는 내용들을 xml로 빼서 사용.

## Mybatis 설정하기

**1. mybatis.jar파일이 필요하다**


- jar파일을 maven으로 관리하기위해서 프로젝트를 메이븐 프로젝트로 변경한다.


- pom.xml 파일이 생기면  </build> 아래 <dependency> 를 만들고 그 사이에 mybatis를 추가한다.

(mvnrepository에서 다운로드)

- maven으로 관리하면 한 폴더에 알아서 모아주고 관리가 쉬워진다.


**2.Connection.java 에서 세팅**

- 필요내용 import , config.xml 경로 확인할 것.

```java
public class Connection {

	public static void main(String[] args) {
		
		try {
		String resource = "config.xml";  // 서버정보 담긴파일(DBManager.java)
		
		// config.xml에서 데이터를 읽어낼 수 있는 빨대 is
		InputStream is = Resources.getResourceAsStream(resource);
			
			SqlSessionFactoryBuilder ssfb = new SqlSessionFactoryBuilder(); // 공장빌더
			SqlSessionFactory ssf = ssfb.build(is); // 공장( 빌더가 설계도를 가지고 만드는거)
			SqlSession ss = ssf.openSession(); // 공장 문연거
			
			System.out.println("성공");
			
		
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
	}
	
	
}

```


**3. config.xml 에서 세팅**

- 파일내용은 mybatis- 시작하기에서 확인 가능.

- property 부분을 기본값에서 변경해준다.

- mapper 부분 주소도 확인필요.

```xml

<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
  PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
  "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
  <environments default="development">
    <environment id="development">
      <transactionManager type="JDBC"/>
      <dataSource type="POOLED">
        <property name="driver" value="oracle.jdbc.driver.OracleDriver"/>
        <property name="url" value="jdbc:oracle:thin:@localhost:1521:xe"/>
        <property name="username" value="c##hs"/>
        <property name="password" value="hs"/>
      </dataSource>
    </environment>
  </environments>
  <mappers>
    <mapper resource="Mapper.xml"/> <!-- package 안에 안넣어놔서 그냥 파일명 패키지안에있으면 com/hs/mb/ -->
  </mappers>
</configuration>

```

**4. Mapper.xml 에서 세팅**

- 파일내용은 mybatis- 시작하기 - 매핑된 sql구문살펴보기에서 확인가능

- 전자정부 프레임워크에서는 mybatis.xml 만드는 것이 가능하나 그렇지 않은경우 홈페이지에서 직접내용문을 복사해와야한다.

```xml

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="Mapper"></mapper>

```

연결이 잘 이루어지면 성공




