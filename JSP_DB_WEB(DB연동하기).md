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

# JSP로 Select 하기

form,a태그,onclick으로 컨트롤러로 이동

```html
<button onclick="location.href='C2'" >전체조회</button>
```

컨트롤러 창

함수사용, 값 출력할 View페이지 지정

```java
protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	
		M.select(request);
		request.getRequestDispatcher("NewFile.jsp").forward(request, response);
	}
```

모델 창

ResultSet으로 select한 내용담기 -> while문으로 꺼내서 ArraySet에 다시 담아 어트리뷰트로 포장.

```java

public static void select(HttpServletRequest request) {

		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;

//finally에서 닫기 위해 미리 null로 변수 선언.
		try {

			String url = "jdbc:oracle:thin:@localhost:1521:xe";
			String sql = "select * from nameage"; //조회이므로 select문을 넣는다.

			// 연결
			con = DriverManager.getConnection(url, "C##hs", "hs");
			System.out.println("연결성공");

			pstmt = con.prepareStatement(sql);

			// Select때 필요
			rs = pstmt.executeQuery();

			ArrayList<St> al = new ArrayList<St>(); //St 자바빈-> nameage 컬럼으로 이루어진 속성을 갖는다.

			// rs.next(): 다음 레코드로 가는 기능(커서 아래로 내려감)
			// 다음데이터가 있으면 true, 없으면 false
			while (rs.next()) {
				// rs.getXXX("컬럼") : 현재 커서위치의 컬럼값 가져오기
				System.out.println(rs.getString("n_name"));
				System.out.println(rs.getInt("n_age"));
				System.out.println("---------------");
				al.add(new St(rs.getString("n_name"), rs.getInt("n_age")));
                               // St클래스의 객체 생성 후 al Arraylist에 넣는것을 반복
			}

			request.setAttribute("rs", al); // ArrayList를 rs에 담는다

			
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			try {
				rs.close();
				pstmt.close();
				con.close(); // finally에서 close. try이든 catch에서끝나든 무조건 실행
			} catch (SQLException e) {
				e.printStackTrace();
			}
		}

	}

}


```

St 자바빈

select하고자 하는 테이블의 column을 속성으로 가진다.


View 화면

JSTL <c:foreach> 를 사용하여 ArrayList 값 출력.

```jsp

<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>

<table border="1">
			<tr>
				<td>이름</td>
				<td>나이</td>
			</tr>
		<c:forEach var="r" items="${rs}">
			<tr>
				<td>${r.name }</td>
				<td>${r.age }</td>
			</tr>
		</c:forEach>
	</table>

```

