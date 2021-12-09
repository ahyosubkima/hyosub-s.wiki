영화 정보 등록, 수정 , 삭제와 중복되는 내용이 많아 다른 부분만 정리

# 게시판 날짜 내림차순 정렬(최근순 정렬)

기본 조회패턴과 동일하나 sql문에서 내림차순 설정을 해주면 된다.

select * from 테이블명 order by 컬럼명 desc ->내림차순 정렬

```java

public static void getAllReview(HttpServletRequest request) {

		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs = null;
		String sql = "select * from review_test order by r_date desc";

		try {
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			rs = pstmt.executeQuery();

			ArrayList<Review> reviews = new ArrayList<Review>();
			Review r = null;
			while (rs.next()) {
				r = new Review();
				r.setNo(rs.getInt("r_no"));
				r.setTitle(rs.getString("r_title"));
				r.setTxt(rs.getString("r_txt"));
				r.setDate(rs.getDate("r_date"));
				reviews.add(r);
			}

			request.setAttribute("reviews", reviews);

		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			DBManager.close(con, pstmt, rs);
		}

	}
```

# 검색기능 만들기

기존 view 화면 재활용 가능

- 전체리뷰를 가져오는 것과 검색된 리뷰를 가져오는 과정은 동일하기 때문에 Attribute 이름만 기존과 동일하게 설정하면 굳이 새로운 검색결과jsp페이지를 만들지 않아도 된다.

```jsp

	<table id="tbl_review">
		<tr>
			<td class="r_td_title">후기페이지 &nbsp;&nbsp;&nbsp; ${r }</td>
			<td class="r_td_title"> <a href="ReviewRegC"> 글쓰기 </a></td>
		</tr>
	</table>

	<table id="tbl_review2">

		<c:forEach var="r" items="${reviews}">
			<tr class="r_tr1">
				<td class="r_td1" onclick="location.href='ReviewDetailC?no=${r.no}'">${r.title}</td>
				<td class="r_td1"><fmt:formatDate value="${r.date}" type ="both" dateStyle="short" timeStyle="short"/> </td>
			</tr>
		</c:forEach>

	</table>
	
	<form action="ReviewSearchC">
	<table style="width:300px; height: 60px;">
	<tr>
	<td> <input style="width:200px; height:30px" id="search" name="title">  </td>
	<td> <button >검색</button>  </td>
	</tr>
	</table>
	</form>

```

ReviewSearchC

검색된 결과만 가져올 것이기 때문에 전체조회 함수실행은 불요.

```java
public class ReviewSearchC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		ReviewDAO.findReview(request);
		
		request.setAttribute("contentPage", "jsp/m4.jsp");
	request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}
```
ReviewDAO.findReview

sql문에 주의

글자 포함하여 검색하기

--'%ㅋ' : ㅋ로 끝나는거

--'ㅋ%' : ㅋ로 시작하는거

--'%ㅋ%' : ㅋ 포함하는거

// %사이에 변수가 들어가면 에러발생하므로 오라클문법 ||으로 이어준 것

```java

	public static void findReview(HttpServletRequest request) {

		Connection con = null;
		PreparedStatement pstmt = null;
		ResultSet rs =null;
		
		//날짜 date설정은
		//r_date=sysdate추가
		String sql = "select * from review_test where r_title like '%'||?||'%'";

		try {
			con = DBManager.connect();
			pstmt = con.prepareStatement(sql);
			pstmt.setString(1, request.getParameter("title"));
			rs = pstmt.executeQuery();
			Review r = null;
			
			ArrayList<Review> reviews = new ArrayList<Review>();
			
			while(rs.next()) {
				
				//빈객체
				r = new Review();
				r.setNo(rs.getInt("r_no"));
				r.setTitle(rs.getString("r_title"));
				r.setTxt(rs.getString("r_txt"));
				r.setDate(rs.getDate("r_date"));
				
				reviews.add(r);
			}
			request.setAttribute("reviews", reviews);

		} catch (Exception e) {
			e.printStackTrace();

		} finally {
			DBManager.close(con, pstmt, rs);
		}
		
	}
```


