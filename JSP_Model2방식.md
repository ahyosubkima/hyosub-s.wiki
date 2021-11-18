# Model2방식 들어가기에 앞서

## 패러미터 값을 가지고 페이지를 이동하는 다양한 방법

**1. a태그 사용**

```html
<a href="second.jsp?a=10&b=20">10이랑 20을 더하기</a>

``` 
**2. js 함수사용 사용**

```html
<h2 onclick="go();">5+10계산하기</h2>
<script type="text/javascript">
function go(){
	location.href='second.jsp?a=5&b=10';
  }
</script>
```

**3. form태그 action 사용**

```html
<form action="second.jsp">
a <input name="a"> <p>
b <input name="b"> <p>

<button>계산</button>
</form>
```
1,2의 경우 URL에 파라미터 값이 그대로 노출된다.

## 파라미터 받기

JSP 자바태그<%%> 안에서 받는다

```
<% int a= Integer.parseInt(request.getParameter("a")); %>
//request.getParameter로 받고 해당 자료형으로 캐스팅. default는 String

## 값 종류

(1). parameter

html 에서 만든 값

그 자료형 String, String[]

그런값이 request객체에 실려서 전송

(2). attribute

java에서 만든 값

Object(객체)면 다 됨

request객체에 실려서 전송

## 자동 이동 시리즈 3개

1. redirect - 공사중 페이지 처럼 자동으로 그페이지로
```java
response.sendRedirect("thrid.jsp");

                      (redirect할 곳)
```
2. forward

```java
RequestDispatcher rd = request.getRequestDispatcher("third.jsp");
rd.forward(request, response);
```
redirect는 그냥 넘기는거, forward는 request는 값 실어서 넘기는 거

first에서 넘어온 파라미터+ second에서만든 request까지 전부 넘김

3. include(jsp속에 다른 jsp포함하여 페이지변경)


# MVC (JSP_MODEL2)

Contoroller(java_servlet)으로 Model(비즈니스로직처리) View(처리된 화면 보여줌)의 형식으로 이루어진 것으로, 기존 JSP페이지 내에서 모든 처리를 하던 것과 달리 유지,보수에서 장점이 있다.

컨트롤러

 도메인 주소를 치거나 아이피/포트번호를 치고들어가는 것도 get방식 요청임.
 첫 화면 들어가는 것 부터 컨트롤러에서 이동.
```java

public class C extends HttpServlet {
	// 주소를 쳐서 접속하거나 클릭해서 들어가는 경우,
	// 어떤 사이트에 처음 들어가는 경우 : GET방식 요청
	
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		//get방식 요청 들어오면 v.html
		
		request.getRequestDispatcher("v.html").forward(request, response);
		
		//response.sendRedirect("v.html");
		// 지금 같은경우(맨처음접속) 써도 되는데 나중엔 다 forward로 처리하니까
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		//M m = new M();
		//m.calc(request);
		
		M.calc(request);
                
                //모델 클래스에서 메소드를 static으로 만듦으로써 객체를 만들지 않고 사용가능.

		
		request.getRequestDispatcher("v2.jsp").forward(request, response);	

//추가된 ccc오브젝트를 가지고 v2jsp로 이동, v.html에서 받았던 a,b 파라미터도 그대로 가지고 있음.	
		
	}

}

```

모델

비즈니스 로직을 처리한다.

```java
public class M {

	
	public static void calc(HttpServletRequest request) {
		
		// 받아낸 request에 a,b가 담겨 있음
		int aa = Integer.parseInt(request.getParameter("a"));
		int bb = Integer.parseInt(request.getParameter("b"));
		System.out.println(aa);
		System.out.println(bb);
		int cc = aa+bb;
		
		// 여기서 나온 cc를 v2로 보낼 수 있게
		
		request.setAttribute("ccc", cc);
		
	}
	
	
}
```





