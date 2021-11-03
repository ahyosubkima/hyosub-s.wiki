# Web Server(웹서버) 란?


Web Server(웹서버)를 알기전, 정적 페이지(Static Pages), 동적 페이지(Dynamic Pages)에대 해서 이해해야 한다.

**정적 페이지(Static Pages)**
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FAdf0w%2FbtqESWqTiIK%2FqoNYdKcBZzBS6Aou8k3Jr1%2Fimg.png)

-web server는 파일 경로 이름을 받아 일치하는 contents를 반환. 

ex> image, html, css, js 등 저장된 파일

**동적 페이지(Dynamic Pages)**

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FpogAw%2FbtqEQYw9sW5%2FvnCUeFDOjnxgsty6ktKCt0%2Fimg.png)

즉, web server는 jsp php 같은 프로그래밍언어를 해석할 수 없다.

이러한 단점을 극복하기 위해 java기반 서버 사이드 언어를 처리할 수 있는 엔진을 개발 ->WAS 탄생

# WAS(Web Application Server)

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fcf33Ka%2FbtqESqTwWs0%2F3DI7zbb1ZYgTgTergMsoK0%2Fimg.png)

-DB 조회 등 로직처리를 요구하는 동적컨텐츠를 제공하기 위한 application server.

- 웹 컨테이너 혹은 서블릿 컨테이너라고도 불린다

# Web server 가 필요한 이유

web server를 통해 정적 파일들을 서버까지 가지 않고 앞단에서 빠르게 보내주기 위하여

즉,  web server에서 정적컨텐츠만 처리하도록 하여 서버 부담을 줄이기 위해

# WAS(Web Application Server) 가 필요한 이유

web server 만을 이용한다면 사용자가 원하는 요청에 대한 결과 값을 모두 미리 만들어두어야 한다.

불가하므로 WAS를 통해 요청에 맞는 DB를 가져와 로직에 맞게 그때 결과를 만들어 제공하기 위해 필요.

# WAS 가 Web Server 의 기능까지 모두 수행하지 않는 이유

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbsZNw5%2FbtqETBgqtbs%2FobkIckkoZykraa75uktKkk%2Fimg.jpg)

위의 그림처럼 WAS앞에 웹 서버를 둠으로써 서버의 부담을 줄일 수 있음

웹 서버에서는 플러그인 형태로 WAS를 연결하면 일 처리를 나눌 수 있음

WAS의 환경설정 파일을 외부에 노출시키지 않도록 하기 위해서.


출처: https://mi-nya.tistory.com/239?category=823761


***


# java servlet

웹 기반 요청에 대한 동적 처리가 가능한 java 프로그램

java 코드안에 html 코드

# Servlet과 JSP의 차이

Servlet

Java 코드 안에 HTML 코드 (하나의 클래스)


JSP

HTML 코드 안에 Java 코드

# Servelet 사용하기

-톰캣 설치

포트번호 :80

IT바닥의 약속으로 웹서비스는 포트번호 80을 사용

-이클립스에서 파일 생성 시 servlet으로 만들어야 기본적인 내용이 작성 되어있음.
```java
@WebServlet("/BB")

// @xxx : anotation - 자동으로 뭔가 해주는 애

// servlet 2.x 는 등록 3.0 이후부턴 @Webservlet 사용 가능
// Tomcat 5.0 이전 : 톰캣 설정파일에 따로 등록 해야됨

 // 어노테이션 주의사항
	// 1. 복붙해도 저거 안바꿔줌. 수동처리 해야함
	// 2. 리펙터로 바꿔도 안바꿔줌. 수동처리 해야함
public class BB extends HttpServlet {
   
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {

		response.setCharacterEncoding("euc-kr");
		PrintWriter out = response.getWriter();
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"euc-kr\">");
		out.print("</head>");
		out.print("<body>");

		out.print("<h1>안녕</h1>");
				
		out.print("</body>");
		out.print("</html>");
		
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
	}

}
```

# 톰캣 버그 있을 때 해결방법

```
톰캣이 버그가 있을때(안될 때)
	1. 실행 다시
	2. 브라우저 캐시 비우고 새로고침 => ctrl + shift + r
	3. 서버 우클릭 Clean 한 다음 실행 다시
	4. Tomcat에 실려있는 프로젝트 지우고 실행 다시
	5. 톰캣 다시 잡기
	6. 재부팅
	--------------------------
	7. 파일명 바꿔보기
	8. 프로젝트 설정 확인
	9. 프로젝트 새로 생성
	10. 워크 스페이스 바꾸기
	---------------------------
	already using port
	
	1.
	cmd
	netstat -o -a -n -p tcp
	taskkill -f /pid 그pid
	
	2. 재부팅

```

##  servlet예시(url로 값 get하여 화면에 출력)

java문법으로 표현.

out.print로 웹화면에 출력가능

실행하면 url 구조 => localhost/프로젝트명/Test

아래 코드문의 경우 실행시 localhost/프로젝트명/Calc 로 실행되어 오류화면이 나옴

?를 이용하여 url란에 xx, yy에 대한 값을 넣어줘야 java문이 가동.

http://localhost/01_Servlet-reg/Calc?xx=10&yy=2 으로 계산 된 table 화면이 출력.

```java

@WebServlet("/Calc") 
public class Calc extends HttpServlet {

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		int x = Integer.parseInt(request.getParameter("xx"));
		int y = Integer.parseInt(request.getParameter("yy"));
		
		response.setCharacterEncoding("euc-kr");
		PrintWriter out = response.getWriter();
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"euc-kr\">");
		out.print("</head>");
		out.print("<body>");
		out.print("<h1>Calc 파일</h1>");
		
		out.print("<table border=\"3\" style=\"width:400px; height:300px\">");
		out.printf("<tr><td>%d + %d = %d</td></tr>", x,y, x+y);
		out.printf("<tr><td>%d - %d = %d</td></tr>", x,y, x-y);
		out.printf("<tr><td>%d * %d = %d</td></tr>", x,y, x*y);
		out.printf("<tr><td>%d / %d = %d</td></tr>", x,y, x/y);
		
		
		out.print("</table>");

		
		out.print("</body>");
		out.print("</html>");
	}
	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}







