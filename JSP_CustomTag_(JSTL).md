# JSTL이란

JSP Standard Tag Library. 

표준액션태그에 포함되지않은 것들 중 자주 사용될 수 있는 커스텀 태그들을 모아서 라이브러리로 만든 것.

<% %>(자바코드)를 사용하지 않고 if, for문을 사용가능하게 되므로써 가독성이 좋아진다.

## JSTL종류


|라이브러리명|접두어|주요 기능|URI|
|:---:|:----:|:----|:----|
|코어|c|변수 지원, 제어문, 페이지 관련 처리|http://java.sun.com/jsp/jstl/core|
|함수|fn|collection 처리, String 처리|http://java.sun.com/jsp/jstl/fuctions|
|포매팅|fmt|포맷 처리, 국제화 지원|http://java.sun.com/jsp/jstl/fmt|
|데이터베이스|sql|DB관련 CRUD 처리|http://java.sun.com/jsp/jstl/sql|
|XML|x|XML관련 처리|http://java.sun.com/jsp/jstl/xml|

출처: https://sjh836.tistory.com/136 [빨간색코딩]

## 사용법

1.jstl의 .jar을 다운받은 후 WEB-INF/lib폴더에 넣어준다.

2.JSP 상단에 ```<%@ taglib prefix="접두어" uri="URI 경로" %>```를 적어준다.

## 활용

### JSTL컨트롤러


페이지 요청 시 패러미터 값이 없으면 input.jsp, 있으면 output.jsp로 유도
```java

@WebServlet("/JSTLC")
public class JSTLC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		// request.getParameterNames().hasMoreElements() 파라미터가 있다
		// !request.getParameterNames().hasMoreElements() 파라미터가 없다
		if (!request.getParameterNames().hasMoreElements()) {
			// 값을 입력받기 위한 폼 출력( 파라미터없음, 인풋페이지)
			request.setAttribute("contentPage", "jstl/input.jsp");
		}else {
			//결과
			M.calc(request);
			request.setAttribute("contentPage", "jstl/output.jsp");
		}
		request.getRequestDispatcher("index.jsp").forward(request, response);

	}

```

### output.jsp 에서 EL 및 JSTL Core활용

**if문**

 <c:if test"조건식"> </c:if> 로 작성.

```jsp
<!-- 19살 넘으면 '안녕하세요' -->

	<c:if test="${age > 19 }">
		<h1>안녕하세요</h1>
	</c:if>
```
**if, else if, else 문**

<c:choose> 안에서 <c:when test="조건문"> 으로 설정 else는 <c:otherwise>

```jsp
<c:choose>
		<c:when test="${age > 19 }">
			<h1>어서오세요</h1>
		</c:when>
		<c:when test="${age > 9 }">
			<h1>안녕</h1>
		</c:when>
		<c:otherwise>
			<h1>안녕 아가야</h1>
		</c:otherwise>
	</c:choose>
```

**반복(for)**

<c:forEach var="사용할 변수명" begin="시작index번호(default=0)" end="종료index번호(defalut= items크기 -1" step="증감수">

```jsp
<!-- 단점 : 역순이 안됨(stpe에 음수x) -->
	<c:forEach var="a" begin="1" end="${age }" step="3">
	${a} 
	
	</c:forEach>

age= 22일 때, 1 4 7 10 13 16 19 22 가 출력된다.
```

**배열[]**

```
<c:forEach var="c" items="${ar }">
${c }
	</c:forEach>

ar[] = {1,3,5,7,9} 일때 1,3,5,7,9 출력
default index 0~4까지 반복.
```

**가변배열 ArrayList**

```jsp
<c:forEach var="m" items="${menus }">
${m.name}
${m.price}
</c:forEach>

${m}만 입력할 경우, 객체참조주소가 나온다. .객체속성값으로 값을 가져온다.

```

## JSTL_포매팅

숫자를 특정양식에 맞추어 출력하기

<fmt:formatNumber value="값(변수)" type="currnecy ,percent..." </fmt:formatNumber>


예시
```jsp
${a}= 123456789
${b}=0.4566
${c}= 123123.456456

<fmt:formatNumber value="${a }" type="currency"></fmt:formatNumber>
<hr>
<fmt:formatNumber value="${a }" type="currency" currencySymbol="$"></fmt:formatNumber>
<hr>
<fmt:formatNumber value="${b }" type="percent"></fmt:formatNumber>
<hr>
<fmt:formatNumber value="${b }" type="percent" pattern="0.000"></fmt:formatNumber>
<hr>
<fmt:formatNumber value="${c }" type="percent" pattern="#,###.00"></fmt:formatNumber>
<hr>

```
출력화면


