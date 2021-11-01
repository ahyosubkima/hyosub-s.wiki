# JDBC란

 자바에서 데이터베이스에 접속할 수 있도록 하는 자바 API이다.

## 자바API란


자바 API(Java API)는 자바를 사용하여 쉽게 구현할 수 있도록 한 클래스 라이브러리의 집합이다. 즉, 자바라는 언어를 사용하여 사용자의 부담을 최소화하는 반면에 입출력, 화면 구성, 이미지, 네트워크와 같이 복잡하지만 필요한 클래스들을 미리 구현하여 사용자가 쉽게 구현하도록 하는 API이다.

# 오라클jdbc 라이브러리 프로젝트 연결하기

자바문을 활용하여 데이터베이스에 접근하기 위해서는 일련의 과정이 필요

![](https://t1.daumcdn.net/cfile/tistory/999BDF4A5C46EF2635?download)

## 두가지 라이브러리 연결법

-프로젝트 우클릭 - 빌드패스- configure 필드패스 - Add External JARs - ojdbc8 추가 - Apply and Close

-메이븐 으로 연결
프로젝트 우클릭 -configure - convert to maven project- pom.xml 중 </build> 아래에 <dependency> 추가 후 mvnrepository의 ojdbc maven 내용 카피 후 붙여넣기



## 라이브러리 연동 후 연결방법




````
`빈 껍데기`
`Connection`
`Statement`
`ResultSet`
`--------------- 실제 구동코드 드라이버가 (odbc)`

`1. Driver를 로드 (객체화)`
`Class.forName("oracle.jdbc.driver.OracleDriver");`


`2. 연결 객체 얻기`
`Connection con = DriverManager.getConnection(`
	`url = jdbc:oracle:thin:@localhost:1521:xe, id, pw);`
	

`3. 실행도구를 생성`
`Statement st = con.createStatement();`


`4. 결과를 얻기`
`ResultSet rs = st.executeQuery(sql);`
