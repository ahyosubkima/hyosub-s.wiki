# CustomTag란?

JSP 커스텀 태그란? 개발자가 개발한 액션 태그

JSP에서 커스텀태그란 개발자가 특정 기능을 수행하는 액션태그를 직접 만든 것.

액션태그는 JSP 안에서 자주 반복되는 Java 코드를 심플한 태그로 정의하여 둔 것.

대표적인 액션태그에는 <jsp:useBean>, <jsp:include>, <jsp:forward> 등. 

액션태그는 Java 코드를 줄여주고 마크업 형태를 띠고 있기 때문에 HTML 친화적이고 가독성을 높여줌.

출처: https://dololak.tistory.com/749 [코끼리를 냉장고에 넣는 방법]

## CustomTag종류

1.JSP 표준액션태그 - .jsp에서 기본적으로 사용 가능

2. JSTL - 별도 라이브러리추가 필요.

## 표준액션태그 <JSp:include> 사용하기

index.jsp화면 <td>에 jsp include 액션태그를 넣고 EL ${contentpage} 로 jsp위치 정보를 받아 페이지를 이동한다.

```jsp

<body>

	<table id="site">
		<tr>
			<td id="title"> <a href="HC">Hs's Website</a> </td>
		</tr>
		<tr>
			<td id="menu">
			<a href="AController">A</a>
			 <a href="BContorller">B</a>
			  <a href="UnitContorller">Unit</a>
			   <a href="BmiContorller">BMI</a>
			   </td>
		</tr>
		<tr>
			<td> <jsp:include page="${contentpage}"></jsp:include> </td>
		</tr>


	</table>


</body>

```
**홈 컨트롤러 실행시 최초실행 = url창에 주소입력 = get방식 요청이므로 doGet메소드가 실행된다.**

setAttribute를 통해서 home.jsp String이 contentpage어트리뷰트에 담기게 된다.

그리고 나서 index.jsp로 이동하면 ${contentpage}에 home.jsp가 들어가고 액션태그 기동, 페이지가 전환된다.

HC java화면

```java
@WebServlet("/HC")
public class HC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setAttribute("contentpage", "home.jsp");
		request.getRequestDispatcher("index.jsp").forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

}
```



