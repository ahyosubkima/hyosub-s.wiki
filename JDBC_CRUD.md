JDBC 연습

# 삭제할 pk 입력하면 그 사람 삭제하기

```java
// 삭제할 넘버  입력하면그 한사람만 삭제
		
String url ="jdbc:oracle:thin:@localhost:1521:xe";
String sql = "select * from db_test";
String sql2 ="delete db_test where d_no =?";
		
		
		// 연결
		Connection con = DriverManager.getConnection(url, "C##hs", "hs");
		System.out.println("연결성공");
		
		
		PreparedStatement pstmt = con.prepareStatement(sql);
		
		
ResultSet rs =  pstmt.executeQuery();
		
		
		//rs.next(): 다음 레코드로 가는 기능(커서 아래로 내려감)
		//			다음데이터가 있으면 true, 없으면 false
		while (rs.next()) {
			//rs.getXXX("컬럼") : 현재 커서위치의 컬럼값 가져오기
			System.out.println(rs.getInt("d_no")+"/"+rs.getString("d_name")+"/"+rs.getInt("d_age"));
			System.out.println("---------------");
		}
		
		//while문 실행으로 먼저 전체 조회
		
		pstmt = con.prepareStatement(sql2); // pstmt에 새 변수 입력
		Scanner k = new Scanner(System.in);
		System.out.println("삭제할 사람 번호를 입력하세요");
		int num = k.nextInt();
		pstmt.setInt(1, num);
		
		int row =pstmt.executeUpdate();
		if(row == 1) {
			System.out.println(num+"삭제성공");
		}
		
		
		pstmt.close();
		rs.close();
		con.close();
```

# 해당 문자가 포함된 자료의 수정

```java
//건우 2 이름이 '건' 이 포함된 사람의 나이를 30으로 수정
		
		Scanner k = new Scanner(System.in);

		
		String url ="jdbc:oracle:thin:@localhost:1521:xe";
		String sql = "update db_test set d_age=? where d_name like '%'||?||'%'";
		// %사이에 변수가 들어가면 에러발생하므로 오라클문법 ||으로 이어준 것
		
		Connection con = DriverManager.getConnection(url, "C##hs", "hs");
		System.out.println("연결성공");
		
		PreparedStatement pstmt = con.prepareStatement(sql);

		// 나이를 수정하고싶은 사람 이름
		
		System.out.println("나이 수정하고싶은 사람이름 입력");
		String name = k.next();
		
		// 몇살로 수정할까요?
		System.out.println("몇 살로 수정할까요?");
		int age = k.nextInt();
		
		pstmt.setString(2, name);
		pstmt.setInt(1, age);
		
		int row =  pstmt.executeUpdate();
		
		if(row >=1) {
			System.out.println("수정성공");
		} // row>=1 이므로 여러명 수정된 경우에도 수정성공이 콘솔에 출력된다.
		
		pstmt.close();
		con.close();
```

# Bmi측정 값 DB에 저장하기

```java
	Scanner k = new Scanner(System.in);
		
		
	
	
	// 연결부 
	String url ="jdbc:oracle:thin:@localhost:1521:xe";
	String sql = "insert into bmi_test values(bmi_test_seq.nextval, ?,?,?,?,?)";
	
	Connection con = DriverManager.getConnection(url, "C##hs", "hs");
	System.out.println("연결성공");
	
	PreparedStatement pstmt = con.prepareStatement(sql);
	// 1.1 필요한게 뭐
	// 이름, 키, 체중
	System.out.println("이름 :");
	String name = k.next();
	System.out.println("키 : ");
	double tall = k.nextDouble();
	System.out.println("키 단위 1.cm 2.m");
	int unit= k.nextInt();
	System.out.println("체중(kg) : ");
	int weight = k.nextInt();
	double bmi = 0;
	
	//2. 계산식
	if (unit==1) {
		bmi = weight/((tall/100)*(tall/100));
	}else if (unit==2) {
		bmi = weight/(tall*tall);
	} 
	String grade = "저체중";
	//System.out.println(bmi);
	//3. 판정
	
	System.out.print("계산중.");
	Thread.sleep(300);
	System.out.print(".");
	Thread.sleep(300);
	System.out.print(".");
	Thread.sleep(300);
	System.out.print(".");
	Thread.sleep(300);
	System.out.print(".\n");
	
	if (bmi>=30) {
		grade = "비만";
	}
	else if (bmi>=25) {
		grade = "과체중";
	}
	else if (bmi>=20) {
		grade = "정상";
	}
	else {
		grade = "저체중";
	}	
	
	System.out.printf("BMI : %.2f\n",bmi);
	
	// bmi 소수점 두자리로 끊어서 넣기 위한 작업
	String bmi2 = String.format("%.2f", bmi);
	double bmi3 = Double.parseDouble(bmi2);
	
	System.out.println(name+"님 "+"당신은,"+grade+"입니다");
	
	pstmt.setString(1, name);
	pstmt.setInt(2, weight);
	pstmt.setDouble(3, tall);
	pstmt.setDouble(4, bmi3);
	pstmt.setString(5, grade);
	
	int row = pstmt.executeUpdate();
	
	if (row ==1) {
		System.out.println("등록성공");
	}
	
	
	pstmt.close();
	con.close();

```		
