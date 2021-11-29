# JSP DB 연동하기


### 사전준비

1.Dynamic Web Project 생성시 톰캣 연결해주기

2.Database 연결하기 (oracle service, listener 실행여부확인)

3.톰캣 설치폴더 lib 폴더에 ojdbc.jar 파일 넣기 (ojdbc파일 없을시 껍데기들이 동작할 수가 없다.)



***

# JSP로 insert 하기



연동할 DB파일 생성

```sql
create table nameage(

n_name varchar2(20 char) not null,
n_age number(2) not null

);
```

html-> 컨트롤러로 

컨트롤러

```java
public class C extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	if (!request.getParameterNames().hasMoreElements()) {
		
		request.getRequestDispatcher("NewFile.html").forward(request, response);
// 패러미터 없을 시 html페이지
	}	
		M.call(request);
		M.reg(request);
		request.getRequestDispatcher("NewFile.jsp").forward(request, response);

// 패러미터 있을 시 함수실행 후, jsp로 이동
	}
```

모델 클래스

```java

public static void reg(HttpServletRequest request) {
		
		Connection con = null;
		PreparedStatement pstmt = null;
		
//닫기 위해서 try-catch밖에 미리 선언.

		
		try {
			
			String name = 	request.getParameter("n");
			String age = 	request.getParameter("a"); 
// 패러미터 가져오기

		String url ="jdbc:oracle:thin:@localhost:1521:xe";
		String sql = "insert into nameage values( ?, ?)";	// insert into 테이블명	
		Scanner k = new Scanner(System.in);
				// 연결
				con = DriverManager.getConnection(url, "C##hs", "hs");
				System.out.println("연결성공");
				
			
				pstmt = con.prepareStatement(sql);

				pstmt.setString(1, name);
				pstmt.setString(2, age);
				
				if(pstmt.executeUpdate()== 1) {
					request.setAttribute("r", "success!"); //1이면 입력성공
				}else {
					request.setAttribute("r", "error.."); //아니면 입력실패
					
				}
		} catch (Exception e) {
			request.setAttribute("r", "DB server Error..."); //그 외 다른사항 Db에러
			e.printStackTrace();
		}finally {
			try {
				 pstmt.close(); // 예외발생과 상관없이 닫아주기
					con.close();
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}
	}
```


