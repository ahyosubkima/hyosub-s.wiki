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
```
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
```

# 연결예시

```java

	// 1. 드라이버를 로드
	
//	Class.forName("oracle.jdbc.driver.OracleDriver"); 일정버전이후로 sql 메이커에 맞추어 자동 로드 되므로 생략가능. 로드가 필요해질 때 있음.

	// 2. 연결 객체 얻기
	
	String url = "jdbc:oracle:thin:@localhost:1521:xe";// 데이터익스플로러에서 주소확인
	Connection con = DriverManager.getConnection(url, "C##hs", "hs");
	System.out.println("연결성공"); //
	
	//3. 실행도구 생성
	Statement st = con.createStatement();
	
	// 4. 결과를 얻기
	String sql ="select * from db_test";
	ResultSet rs =  st.executeQuery(sql);
	
	if (rs.next()) {
	String name = rs.getString("d_name");
	System.out.println(name);
	int age = rs.getInt("d_age");
	System.out.println(age);
	//rs.next()로 최상단에서 커서를 한칸내려오고 1행의 stirng과 int값을 가져온다.
	}
	
     //사용 후 반드시 역순으로 닫아주어야한다.

	rs.close();
	st.close();
	con.close();
```
조회시에는 executeQuery, 그 외에는 executeUpdate로 실행시킨다.

# preparedStatement

Statement sql문 입력시 '<-로 인하여 변수입력이 번거로움.
preparedStatement로 변수자리에 ?입력후 set으로 해당위치에 값을 주는 것으로 훨씬편하게 입력가능.

```java
// 과자 테이블에 과자 하나 넣기

		java.util.Scanner k = new java.util.Scanner(System.in);

		String url = "jdbc:oracle:thin:@localhost:1521:xe";
		Connection con = DriverManager.getConnection(url, "C##hs", "hs");
		System.out.println("연결성공");

		System.out.println("이름 : ");
		String name = k.next();
		System.out.println("메이커 : ");
		String maker = k.next();
		System.out.println("무게 : ");
		double weight = k.nextDouble();
		System.out.println("가격 : ");
		int price = k.nextInt();

		String sql = "insert into snack values (db_test_seq.nextval, ?, ?, ?, ?,sysdate)";
		PreparedStatement pstmt = con.prepareStatement(sql);

		pstmt.setString(1, name);
		pstmt.setString(2, maker);
		pstmt.setDouble(3, weight);
		pstmt.setInt(4, price);

		System.out.println(sql);
		if (pstmt.executeUpdate() == 1) {
			System.out.println("등록성공");

		} else {
			System.out.println("등록실패");
		}

		pstmt.close();
		con.close();
```


