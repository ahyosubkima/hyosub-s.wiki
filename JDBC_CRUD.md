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
