# 영화 등록하기 (insert)

사진(파일) 업로드가 필요하므로, cos.jar가 라이브러리에 있어야하고 form의 enctype을 체크해야한다.

```jsp
<form action="Menu3" method="post" enctype="multipart/form-data">
		<table id="mTbl">
			<tr>
				<td>영화제목</td>
				<td><input name="mTitle"></td>
			</tr>
			<tr>
				<td>영화배우</td>
				<td><input name="mActor"></td>
			</tr>
			<tr>
				<td>영화사진</td>
				<td><input type="file" name="mPic"></td>
			</tr>
			<tr>
				<td>영화줄거리</td>
				<td><textarea name="mStory"></textarea></td>
			</tr>
			<tr>
				<td colspan="2">
					<button>등록</button>
				</td>
			</tr>
		</table>
	</form>
```

/Menu3.java로 제출.

등록함수 실행 후 , 조회 함수 실행으로 조회화면까지 확인할 수 있다.

```java
protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		//등록 insert
		
		MoiveDAO.regMoive(request);
		MoiveDAO.getAllmovie(request);
		
		request.setAttribute("contentPage", "jsp/m3.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

```

MoiveDAO.java

등록함수

클래스.함수로 호출가능하도록 static, request내용을 사용할 수 있도록 패러미터자리에 request

db연결 및 닫기작업은 이전에 만들어 두었던 DBManager를 이용한다.

```java

	public static void regMoive(HttpServletRequest request) {

		Connection con = null;
		PreparedStatement pstmt = null;

		String sql = "insert into movie_test values(movie_test_seq.nextval, ?,?,?,?)";
                 //m3.jsp에서 넘어온 파라미터들을 넣어 등록

		try {
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);

			String saveDirectory = request.getServletContext().getRealPath("img");
			System.out.println(saveDirectory);
                       //절대경로 설정 및 확인.

			MultipartRequest mr = new MultipartRequest(request, saveDirectory, 30 * 1024 * 1024, "utf-8",
					new DefaultFileRenamePolicy()); // a.jpg, a1.jpg, a2.jpg....

			System.out.println(mr.getParameter("mTitle"));
			System.out.println(mr.getParameter("mActor"));
			System.out.println(mr.getFilesystemName("mPic"));
			System.out.println(mr.getParameter("mStory"));
                    //패러미터값이 제대로 들어왔는지 syso로 먼저 확인 후 set한다.

			pstmt.setString(1, mr.getParameter("mTitle"));
			pstmt.setString(2, mr.getParameter("mActor"));
			pstmt.setString(3, mr.getFilesystemName("mPic"));
			pstmt.setString(4, mr.getParameter("mStory"));

			if (pstmt.executeUpdate() == 1) {
				System.out.println("등록성공");

			} else {
				System.out.println("등록실패");
			}

		} catch (Exception e) {
			e.printStackTrace();
			System.out.println("DB서버문제");
		} finally {
			DBManager.close(con, pstmt, null);
		}

	}

```

getAllmovie 조회함수

resultset인 rs를 풀어서 자바빈 객체 생성. ArrayList에 담는다. 그리고 attribute를 set.

```java

	public static void getAllmovie(HttpServletRequest request) {

		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;

		String sql = "select *from movie_test";

		try {
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			rs = pstmt.executeQuery();

			ArrayList<Movie> movies = new ArrayList<Movie>();

			Movie m = null;

			while (rs.next()) {
				// bean
				m = new Movie();
				m.setNo(rs.getInt("m_no"));
				m.setTitle(rs.getString("m_title"));
				m.setActor(rs.getString("m_actor"));
				m.setImg(rs.getString("m_img"));
				m.setStory(rs.getString("m_story"));
				movies.add(m);

			}

			request.setAttribute("movies", movies);

		} catch (Exception e) {
			e.printStackTrace();

		} finally {
			DBManager.close(con, pstmt, rs);
		}

	}

```

Movie.java (자바빈)

```java

public class Movie {

	private int no;
	private String title;
	private String actor;
	private String img;
	private String story;
	
	public Movie() {
		// TODO Auto-generated constructor stub
	}

	public Movie(int no, String title, String actor, String img, String story) {
		super();
		this.no = no;
		this.title = title;
		this.actor = actor;
		this.img = img;
		this.story = story;
	}

	public int getNo() {
		return no;
	}

	public void setNo(int no) {
		this.no = no;
	}

	public String getTitle() {
		return title;
	}

	public void setTitle(String title) {
		this.title = title;
	}

	public String getActor() {
		return actor;
	}

	public void setActor(String actor) {
		this.actor = actor;
	}

	public String getImg() {
		return img;
	}

	public void setImg(String img) {
		this.img = img;
	}

	public String getStory() {
		return story;
	}

	public void setStory(String story) {
		this.story = story;
	}
	
	
	
}
```

m3 view

ArrayList를 받아야하므로 foreach의 사용필요. jstl.jar파일이 필요하다

```jsp

<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
// jstl core활용을 위해 taglib작성할 것.

	<c:forEach var="m" items="${movies }">
		<table id="mTbl2">
			<tr>
				<td id="m_td2" rowspan="4"><img src="img/${m.img}" id="movieImg"></td>
			</tr>
			<tr>
				<td>제목</td>
				<td class="m_td1">${m.title}</td>
			</tr>
			<tr>
				<td>배우</td>
				<td class="m_td1">${m.actor}</td>
			</tr>
			<tr>
				<td>줄거리</td>
				<td class="m_td1">${m.story}</td>
			</tr>
			<tr>
			<td>
			<button onclick="location.href='MovieUpdateC?num=${m.no}'">수정</button>
			<button onclick="updateMovie('${m.title}', '${m.actor}', '${m.story}', '${m.no}')">JS로수정</button>
			<button onclick="deleteMovie(${m.no})">삭제</button>
			
			</td>
			</tr>
		</table>
	</c:forEach>
```

# 영화삭제하기 (delete)

JS함수를 이용해서 삭제하기

m3.jsp의 삭제버튼에 onclick으로 JS함수연결. 패러미터 값으로 DB PK값을 적용.

```jsp
<button onclick="deleteMovie(${m.no})">삭제</button>
```

movie.js

confirm("표시할내용") => 반환타입boolean 으로 yes면 true, no면 false를 반환한다.

```javascript

function deleteMovie(n){
	let ok = confirm('정말삭제합니까?');
	//alert(ok);
	
	if(ok){ 
		location.href='MovieDelController?no=' +n
	}  // 패러미터no에 n변수를 가지고 간다.
}

```

MovieDelController.java

삭제함수 실행 후, 전체조회

```java
public class MovieDelController extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		//일 - delete 삭제
		MoiveDAO.deleteMovie(request);
		
		// 전체조회 일
		MoiveDAO.getAllmovie(request);
		
		request.setAttribute("contentPage", "jsp/m3.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);

	}
```

MoiveDAO deleteMovie 함수

가져온 패러미터의 PK키를 기반으로 DB에서 찾아 삭제.

```java

	public static void deleteMovie(HttpServletRequest request) {

		Connection con = null;
		PreparedStatement pstmt = null;

		try {
			con = DBManager.connect();
			String sql = "delete movie_test where m_no = ?";
			pstmt = con.prepareStatement(sql);

			int no = Integer.parseInt(request.getParameter("no"));

			pstmt.setInt(1, no);

			if (pstmt.executeUpdate() == 1) {
				request.setAttribute("r", "삭제성공");

			} else {
				request.setAttribute("r", "삭제실패");
			}

		} catch (Exception e) {
			e.printStackTrace();
			request.setAttribute("r", "서버문제");
		} finally {
			DBManager.close(con, pstmt, null);
		}

	}

```

# 영화등록내용 수정하기 (upadate)

## JS함수 안거치고 수정

onclick으로 바로 MovieUpdateC로 이동 (num패러미터 가지고)
```jsp
<button onclick="location.href='MovieUpdateC?num=${m.no}'">수정</button>
```
MovieUpdateC로 이동

num 패러미터를 가지고 있으므로 if문 내용 실행

```java

public class MovieUpdateC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		if (request.getParameter("num") !=null) {
			//선택한 그 영화 정보 얻어오는 일
			// 디테일에서 그 값을 보여줘야 하니까
			
			MoiveDAO.getMovie(request);
			
			request.setAttribute("contentPage", "jsp/m3detail.jsp");
		}else {
			MoiveDAO.upadateMovie(request);
			MoiveDAO.getAllmovie(request);
			request.setAttribute("contentPage", "jsp/m3.jsp");
		}
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}
```

MoiveDAO getMoive함수

가져온 pk값을 기반으로 해당 영화 내용을 가져온다.

pk값을 갖는 오직 한개의 객체만 가져올 것이기 때문에 ArrayList 및 while문 불요.

```java

public static void getMovie(HttpServletRequest request) {

		// crud - r select
		
		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;

		String sql = "select *from movie_test where m_no=?";

		try {
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			pstmt.setInt(1, Integer.parseInt(request.getParameter("num")));
			rs = pstmt.executeQuery();

			Movie m = null;
			
			if (rs.next()) {
				// bean
				m = new Movie();
				m.setNo(rs.getInt("m_no"));
				m.setTitle(rs.getString("m_title"));
				m.setActor(rs.getString("m_actor"));
				m.setImg(rs.getString("m_img"));
				m.setStory(rs.getString("m_story"));
				request.setAttribute("movie", m);
			}


		} catch (Exception e) {
			e.printStackTrace();

		} finally {
			DBManager.close(con, pstmt, rs);
		}

	}

```

movie 어트리뷰트를 가지고 m3detail.jsp로 이동

m3.jsp

선택한 영화의 내용이 표시된다. 수정하고자 하는 내용을 작성하여 버튼을 누르면 MovieUpdateC으로 제출.

```jsp
	<form action="MovieUpdateC">
		<table id="mTbl2">
			<tr>
				<td id="m_td2" rowspan="4">
				<img src="img/${movie.img}"	id="movieImg"></td>
			</tr>
			<tr>
				<td>제목</td>
				<td class="m_td1"> <input name=title placeholder="${movie.title}"> </td>
			</tr>
			<tr>
				<td>배우</td>
				<td class="m_td1"><input name=actor value="${movie.actor}"></td>
			</tr>
			<tr>
				<td>줄거리</td>
				<td class="m_td1"><input name=story placeholder="${movie.story}"></td>
			</tr>
			<tr>
				<td colspan="2">
					<button name="no" value="${movie.no} ">수정</button>

				</td>
			</tr>
		</table>

	</form>
```

MovieUpdateC.java

num이란 패러미터가 더이상 없으므로 컨트롤러의 else문이 실행.

```java

public class MovieUpdateC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		if (request.getParameter("num") !=null) {
			//선택한 그 영화 정보 얻어오는 일
			// 디테일에서 그 값을 보여줘야 하니까
			
			MoiveDAO.getMovie(request);
			
			request.setAttribute("contentPage", "jsp/m3detail.jsp");
		}else {
			
			MoiveDAO.upadateMovie(request);
			MoiveDAO.getAllmovie(request);
			
			request.setAttribute("contentPage", "jsp/m3.jsp");
		}
		
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

```

MoiveDAO.java updateMovie 함수

update이므로 rs는 불요.
```java

public static void upadateMovie(HttpServletRequest request) {
		Connection con = null;
		PreparedStatement pstmt = null;
		String sql = "update movie_test set m_title=?, m_actor=?, m_story=? where m_no=?";

		try {
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			pstmt.setString(1, request.getParameter("title"));
			pstmt.setString(2, request.getParameter("actor"));
			pstmt.setString(3, request.getParameter("story"));
			pstmt.setString(4, request.getParameter("no"));

			if (pstmt.executeUpdate() == 1) {
				request.setAttribute("r", "수정성공");

			} else {
				request.setAttribute("r", "수정실패");
			}
		} catch (Exception e) {
			e.printStackTrace();
			request.setAttribute("r", "db서버문제");

		} finally {
			DBManager.close(con, pstmt, null);
		}

	}
```

## JS거쳐서 수정하기

m3.jsp

onclick버튼으로 updateMovie() 함수를 부른다.

패러미터에 EL값이 제대로 안넘어갈 경우 (',작은 따옴표)를 넣어볼 것.

```jsp

<button onclick="updateMovie('${m.title}', '${m.actor}', '${m.story}', '${m.no}')">JS로수정</button>
```

movie.js

prompt함수는 대화상자를 띄워준다

prompt("프롬포트 내용설명", 입력란에 표시할 내용) 으로 작성.

if 문을 통해서 제목값이 존재하면 변경하겠다고 간주, 그 뒤에 내용도 띄워주게끔 설정.

```javascript
function updateMovie(t, a, s, n){
	let t1 = prompt("수정 할 제목", t);
	
	if(t1 !=null && t1 !=''){
	let a1 = prompt("수정 할 배우", a);
	let s1 = prompt("수정 할 줄거리", s);
	//주소를 잘 만들어서 가자
	
	location.href='MovieUpdateC?title='+t1+'&actor='+a1+'&story='+s1+'&no='+n;
	}
}
```

MovieUpdateC로 이동. 

마찬가지로  num패러미터는 존재하지 않으므로 else문이 실행

```java

		if (request.getParameter("num") !=null) {
			//선택한 그 영화 정보 얻어오는 일
			// 디테일에서 그 값을 보여줘야 하니까
			
			MoiveDAO.getMovie(request);
			
			request.setAttribute("contentPage", "jsp/m3detail.jsp");
		}else {
			
			MoiveDAO.upadateMovie(request);
			MoiveDAO.getAllmovie(request);
			
			request.setAttribute("contentPage", "jsp/m3.jsp");
		}
		
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}
```

마찬가지로 update함수 실행.

JS를 거치지 않는 것과 전달되는 패러미터 명을 동일하게 하였으므로 같은 함수로 문제없이 실행된다.

```java
public static void upadateMovie(HttpServletRequest request) {
		Connection con = null;
		PreparedStatement pstmt = null;
		String sql = "update movie_test set m_title=?, m_actor=?, m_story=? where m_no=?";

		try {
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			pstmt.setString(1, request.getParameter("title"));
			pstmt.setString(2, request.getParameter("actor"));
			pstmt.setString(3, request.getParameter("story"));
			pstmt.setString(4, request.getParameter("no"));

			if (pstmt.executeUpdate() == 1) {
				request.setAttribute("r", "수정성공");

			} else {
				request.setAttribute("r", "수정실패");
			}
		} catch (Exception e) {
			e.printStackTrace();
			request.setAttribute("r", "db서버문제");

		} finally {
			DBManager.close(con, pstmt, null);
		}

	}
```














