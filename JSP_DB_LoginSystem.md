# 로그인 시스템 만들기 연습

콘텐츠와 메뉴 로그인 창을 각각 분리하여 로그인상태를 유지할 수 있도록 연습한다.(세션사용)



index.jsp

jsp:include에 해당하는 변수 값들이 필요하기 때문에 홈컨트롤러에서 접근해야한다.
```jsp

<%@ page language="java" contentType="text/html; charset=UTF-8"
	pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

	<table width='1000' height='300' border="1">
		<tr>
			<td align='right'><jsp:include page="${loginPage }"></jsp:include></td>
		</tr>

		<tr>
			<td><a href='HC'> 홈</a> <a href='M1controller'> 메뉴1</a> 
			<a	href='M2controller'> 메뉴2</a></td>
		</tr>

<tr>
<td> <jsp:include page="${contentPage }"></jsp:include>  </td>
</tr>

	</table>


</body>
</html>
```

홈컨트롤러

로그인체크후 컨텐츠페이지에는 home.jsp를 띄우고
index.jsp로 간다.

```java

@WebServlet("/HC")
public class HC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		
		
		AccountDAO.loginCheck(request);
		request.setAttribute("contentPage", "home.jsp");

		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}

```

AccountDAO클래스

최초 실행시 세션에 getAttribute값 accountInfo 존재하지 않으므로 ${loginPage}는 login.jsp로 이동된다

로그인 JSP에서 로그인 요청시 post로  LoginController에 파라미터 전달

```java


public class AccountDAO {
	
	public static void loginCheck(HttpServletRequest request) {
		
		HttpSession hs = request.getSession();
		Account a= (Account) hs.getAttribute("accountInfo");
	
	if(a == null) {
		//로그인 실패
		request.setAttribute("loginPage", "login.jsp");
	}else {
		//로그인 성공
		request.setAttribute("loginPage", "loginOK.jsp");
		
	}
	
	}
	
	
	

	public static void login(HttpServletRequest request) {
		String userId = request.getParameter("id");
		String userPw = request.getParameter("pw");
		
		//2. DB랑 비교 (아직개발안됨) - 가데이터처리
		
		Connection con =null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		
		try {
			
			String sql = "select * from login_test3 where l_id = ?";
               //DB에서 미리 일치하는 ID를 찾아야 리소스 낭비를 막을 수 있다.

		con =DBManager.connect();
		pstmt = con.prepareStatement(sql);
		pstmt.setString(1, userId);
		rs = pstmt.executeQuery();
		
		
		
		
		if(rs.next()) {
			
			String dbID = rs.getString("l_id");
			String dbPW = rs.getString("l_pw");
			//아이디가 맞으면 pw검사
			if(userId.equals(dbID)) {
			
			if(userPw.equals(dbPW)) {
				
				// 값이 여러개니까 뭉쳐서
				Account a = new Account();
				a.setId(rs.getString("l_id"));
				a.setPw(rs.getString("l_pw"));
				a.setName(rs.getString("l_name"));

				HttpSession hs = request.getSession();
				hs.setAttribute("accountInfo", a);
				hs.setMaxInactiveInterval(10);
				
			//	request.setAttribute("a", a);
			
			}else {
				request.setAttribute("r", "비밀번호 오류!");
				
			}
			
		}
		}else {
			request.setAttribute("r", "존재하지 않는 회원입니다");
		}
		
		} catch (Exception e) {
			e.printStackTrace();
		}finally {
			DBManager.close(con, pstmt, rs);
		}
		
	}




	public static void logOut(HttpServletRequest request) {
		//로그아웃 하는일
		// 세션을 죽이자
		// 애초에 만들어진적이 없을때, 설정시간이 만료되었을떄
		

		HttpSession hs = request.getSession();
		hs.setAttribute("accountInfo",null);
		
		
		
		
	}

}

```
login.jsp

로그인 상태표시

```jsp

<body>

	

	<form action="LoginController" method="post">
		id<input name="id"> <p>
		pw<input name="pw"> <p>
		<button>로그인</button>
	</form>

```

로그인 컨트롤러

로그인을 해야 세션에 AccountInfo라는 어트리뷰트가 생기므로 login함수가 먼저 실행되어야 한다.

AccountDAO 확인.



```java

@WebServlet("/LoginController")
public class LoginController extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		//로그아웃하는 일
		
		AccountDAO.logOut(request);
		AccountDAO.loginCheck(request);
		
		request.setAttribute("contentPage", "home.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		//일
		AccountDAO.login(request);
		AccountDAO.loginCheck(request);
		
		request.setAttribute("contentPage", "home.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

}

```

loginOK.jsp

Accountinfo 어트리뷰트 값이 있으면 보여지게된다.

```jsp

<body>

로그인 성공시 보여줄페이지


${ sessionScope.accountInfo.name } 님 안녕하세요

<button onclick="location.href='LoginController'">로그아웃</button>

</body>

```

로그아웃요청하기
로그인ok페이지에서 로그아웃을 누르면 LoginController로 GET방식 요청.

로그인된 상태 = accountInfoAttribute에 id,pw패러미터가 들어있는상태

해당 어트리뷰트를 null로 set하는 것으로 로그아웃상태로 변경할 수 있다.

```java
public static void logOut(HttpServletRequest request) {
		//로그아웃 하는일
		// 세션을 죽이자
		// 애초에 만들어진적이 없을때, 설정시간이 만료되었을떄
		

		HttpSession hs = request.getSession();
		hs.setAttribute("accountInfo",null);
```


왔다갔다 복잡하므로 이해가 중요


