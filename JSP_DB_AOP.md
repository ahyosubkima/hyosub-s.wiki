# AOP(Aspect Oriented Programming) 관점지향 프로그래밍

객체지향 프로그래밍을 보완하는 내용

간단히 중복되는 기능들을 따로 클래스로만들어 사용 하는것

ex> 사람이 학원,학교.. 에 간다

잠에서 깨고, 세수, 머리, 옷, 신발신기 등 공통적으로 실행하는 중복부분을 따로 떼어내서 만드는 개념.

결국 유지보수의 편의성을 위하여.

**예시**

goAcademy함수와 goSchool함수에서 반복적으로 시행되는 부분을 ready함수로 따로빼서 사용.

```java


public class Human {

	public void ready() {
		System.out.println("잠깨기");
		System.out.println("씻기");
		System.out.println("옷입기");
		System.out.println("신발신기");

	}

	public void goAcademy() {

//		System.out.println("잠깨기");
//		System.out.println("씻기");
//		System.out.println("옷입기");
//		System.out.println("신발신기");
		
		ready();
		System.out.println("버스");
		System.out.println("학원도착");

	}

	public void goSchool() {

//		System.out.println("잠깨기");
//		System.out.println("씻기");
//		System.out.println("옷입기");
//		System.out.println("신발신기");
		
		ready();
		System.out.println("걸어서");
		System.out.println("학교도착");

	}
}

```


## AOP DB응용연습

JSP에서 DB작업시 연결과 닫아주는 작업을 써줘야하기 때문에 중복되는 부분을 정리

DBManager.connect(), DBManager.close() 로 사용가능

```java

//DB관련 작업을 할 때 매번 연결코드를 썼음

// 그걸 AOP 하는 작업


public class DBManager {

	
	// db작업시엔 어쩃든 연결해야됨
	public static Connection connect() throws SQLException {
		
			String url = "jdbc:oracle:thin:@localhost:1521:xe";
			return DriverManager.getConnection(url, "C##hs", "hs");

                   //return 값이 Connection클래스 함수호출이므로 public static Connection
		
	}
	
	//닫을게 많은데 한번에 닫기
	public static void close(Connection con, PreparedStatement pstmt, ResultSet rs) {
		
		try {
			
			if (rs !=null) {
				
				rs.close();
			}
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		try {
			pstmt.close();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		try {
			con.close();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		
	}
	
}

```

홈컨트롤러

value값받기를 클래스로 그 값을 regMember의 파라미터값으로 하여 return String으로 출력해서 "r"어트리뷰트에 넣는다.

```java
public class HC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	
		if (!request.getParameterNames().hasMoreElements()) {
			
			request.getRequestDispatcher("index.html").forward(request, response);
		}else {
		
		
		request.setAttribute("r",DAO_Member.regMember(M.getVal(request)));
			
			request.getRequestDispatcher("index.jsp").forward(request, response);
		}
	
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

```

M클래스

서블릿 req를 파라미터로 하여 넘어온 파라미터값 받기, 멤버 m 으로 새객체 만들고 m 객체를 return.

return이 m 객체 이므로 public static Member 가 된다.

```java

public class M {

	public static Member getVal(HttpServletRequest req) {
		
		String name = req.getParameter("n");
		int age = Integer.parseInt(req.getParameter("a"));
		
		
		//bean
		Member m = new Member(0, name, age);
		
		return m;
		
	}

```

DAO_Member 클래스

return값이 String 이므로 public static String

```java
public static String regMember(Member m) {

		Connection con = null;
		PreparedStatement pstmt = null;

		try {
			String sql ="insert into member values(member_seq.nextval, ?, ?)";

			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			pstmt.setString(1, m.getName());
			pstmt.setInt(2, m.getAge());
			
			if (pstmt.executeUpdate()==1) {
				System.out.println("등록성공");
				return "등록성공";
				
			} 
			return "등록실패";
			
			
		} catch (Exception e) {
			e.printStackTrace();
			return "DB 서버문제";
		}finally {
			DBManager.close(con, pstmt, null);
		}

	}

}
```

