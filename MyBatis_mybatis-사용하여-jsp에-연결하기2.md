# MyBatis + JSP 방식 연습하기

파일 업로드를 위해서 maven에 cos 추가.


### View

```jsp

<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>    
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>    
    
<!DOCTYPE html>
<html>
<head>
<style>
	div {
		position: fixed;
		right: 50px;
		top: 50px;
	}
</style>
<body>
	<table border="1" style="width: 500px">
		<tr>
			<th>상품번호</th>
			<th>품명</th>
			<th>가격</th>
			<th>상품이미지</th>
			<th>기한</th>
		</tr>

		<c:forEach var="p" items="${products}">
			<tr>
				<td align="center">${p.p_no}</td>
				<td align="center">${p.p_name }</td>
				<td align="center"><fmt:formatNumber value="${p.p_price}"
						type="currency" /></td>
				<td align="center"><img src="img/${p.p_img}"
					style="max-width: 200px"></td>
				<td align="center"><fmt:formatDate value="${p.p_exp}"
						type="date" dateStyle="short" /></td>
			</tr>
		</c:forEach>
	</table>
	
	<div>
		<h3>상품 등록</h3>
		<form action="RegController" enctype="multipart/form-data" method="post">
			품명: <input name="name"> <br>
			가격: <input name="price"> <br>
			사진: <input name="img" type="file"> <br>
			기한: <input name="date" type="date"> <br>
			<button>등록</button>
		</form>
	</div>
	
	<h3>품명으로 검색</h3>
	<form action="SearchController">
		품명 : <input name="name"><button>검색</button>
	</form>
	<h3>번호로 삭제</h3>
	<form action="DeleteByNumberController">
		번호 : <input name="number"><button>삭제</button>
	</form>
	<h3>가격으로 검색</h3>
	<form action="PriceSearchController">
		 <input name="price">이하 검색 <button>검색</button>
	</form>
	<h3>가격대 설정 검색</h3>
	<form action="PriceRangeSearchController">
		<input name="price1"> ~ <input name="price2">
		<button>검색</button>
	</form>
	<h3>가격 인상</h3>
	<form action="PriceUpdateController">
		<input name="price1">이하인거 <input name="price2">으로 인상
		<button>수정</button>
	</form>
</body>
</html>

```

### DAO

등록하기

파일 업로드를 위해 post로 받은 내용을 muultipartrequest에 담는다.

Date로 입력을 하기위해 String을 SimpleDateFormat로 변경해서 date에 담기필요.

```java

public static void regProduct(HttpServletRequest request) {

		try {
			SqlSession ss = DBManager_new.connect();
			
			String saveDirectory = request.getSession().getServletContext().getRealPath("img");

		//	System.out.println(saveDirectory);
			
			MultipartRequest mr = new MultipartRequest(request, saveDirectory, 30 * 1024 * 1024, "utf-8",
					new DefaultFileRenamePolicy());
			
			String name = mr.getParameter("name");
			int price = Integer.parseInt(mr.getParameter("price"));
			String img = mr.getFilesystemName("img");
			String strDate = mr.getParameter("date");
			
			
			/*System.out.println(name);
			System.out.println(price);
			System.out.println(img);
			System.out.println(date);*/
			
                       
			
			SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
			Date date = sdf.parse(strDate); // String date 를 date로 변경.
			
			Product p = new Product();
			p.setP_name(name);
			p.setP_price(price);
			p.setP_img(img);
			p.setP_exp(date);

			if (ss.insert("hsqqq.regProduct", p) == 1) {
				System.out.println("등록성공");
				ss.commit();
			}
			else {
				System.out.println("등록실패");
			}
			
		} catch (Exception e) {
			e.printStackTrace();
			System.out.println("db문제");
		}
		
		
	}

```

등록 Mybatis CRUD 참고