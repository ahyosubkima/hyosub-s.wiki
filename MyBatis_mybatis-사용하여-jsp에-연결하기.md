# Mybatis로 db jsp에 연결하기

## 준비물
maven 라이브러리

mybatis, ojdbc8, jstl 가져오기

## 컨트롤러, DAO , View 생성

Controller

```java

@WebServlet("/HC")
public class HC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		DAO.getAllProduct(request);
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}

```

DAO

DAO에서 mybatis 사용으로 간단해짐.

```java
public class DAO {

	public static void getAllProduct(HttpServletRequest request) {

		
		try {
			SqlSession ss = DBManager_new.connect();
			
			
			List<Product> products = ss.selectList("hsqqq.getAllProduct");
			
			request.setAttribute("products",products);
			System.out.println("성공");
			
		} catch (Exception e) {
			e.printStackTrace();
		}

```
mapper.xml파일

```xml

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="hsqqq">


<select id="getAllProduct" resultType="com.hs.mb.Product"> <!-- 전체조회 -->
	select * from product01
</select>


<select id="searchProduct" resultType="com.hs.mb.Product"> <!-- 검색 -->
	select * from product01 where p_name like '%'||#{p_name}||'%'
</select>

</mapper>

```
view (index.jsp)

```jsp

<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>    
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>    
    
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

<h1> 연습</h1>

<table>

<c:forEach var="p" items="${products}">

<tr>
<td>${p.p_name } </td>
<td> <fmt:formatNumber value="${p.p_price }" type="Currency"/> </td>
<td> <img alt="noImg" src="img/${p.p_img }" style="max-width: 200px">  </td>
<td><fmt:formatDate value="${p.p_exp }" type="date" dateStyle="short"/> </td>

</tr>

</c:forEach>

</table>

<h3>품명으로 검색</h3>

<form action="SearchController">
품명 : <input name="name">
<button>검색</button>
</form>

</body>
</html>

```

mybatis 사용 제외하면 기존 mvc방법과 같음.

## 검색하기

검색하여 index.jsp에 재출력

검색컨트롤러

```java


@WebServlet("/SearchController")
public class SearchController extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		DAO.searchProudct(request);
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}

```

DAO

```java

public static void searchProudct(HttpServletRequest request) {

		try {
			SqlSession ss = DBManager_new.connect();
			
			String name = request.getParameter("name"); //받아온 패러미터
			Product p = new Product(); 
			p.setP_name(name); //받아온패러미터 객체에 입력
			
			List<Product> products = ss.selectList("hsqqq.searchProduct",p); // 해당객체 넘겨주기
			
			request.setAttribute("products",products);
			System.out.println("성공");
			
		} catch (Exception e) {
			e.printStackTrace();
		}
		
	}
```
mapper.xml파일



```xml

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="hsqqq">


<select id="getAllProduct" resultType="com.hs.mb.Product"> <!-- 전체조회 -->
	select * from product01
</select>


<select id="searchProduct" resultType="com.hs.mb.Product"> <!-- 검색, 패러미터타입이 result타입과 같으므로 생략가능 -->
	select * from product01 where p_name like '%'||#{p_name}||'%'
</select>

</mapper>

```

