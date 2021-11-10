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
```

***

# servlet 파일 업로드

form 태그를 통해 입력한 데이터를 실어 보내야한다.

글자의 경우 톰캣이 알아서 인코딩 디코딩을 하기 때문에 디폴트 설정으로도 문제는 없으나,

파일 업로드는 기존 톰캣방식으로는 파일 처리가 안되기 때문에 다른방식이 필요.

(비닐봉지포장 -> 박스포장으로 변경한다고 생각하면 됨)

http://www.servlets.com 에서  jar 파일을 받아 webapp-web-inf-lib폴더에 넣어서 사용.

해당jar파일을 라이브러리에 추가하므로써 파일전송이 가능해진다.

파일을 업로드 하는 경우 html에서 신경 쓸 것은 단 2개.

1. post (파일은 get 방식으로 보낼 수 없다. 주소(url)에 실어 보낼수 없으므로)

2. enctype을 multipart/form-data 로 지정

html 예시

```html
<form action="FileUpload" enctype="multipart/form-data" method="post">

	이름<input name="n"> <p>
	사진<input name="f" type="file"> <p>
	기타<input name="e" type="file"> <p>
	<button>확인</button>

</form>
```

servelet(java) 예시

당연히 포스트 메소드에 작성.

1.제출된 파일을 저장할 폴더경로를 작성해줘야한다.(서버경로)

2. 멀티파트 리퀘스트 객체 생성과 파라미터 작성을 해준다.

3. img src , a태그 작성시 주소에 신경쓸 것

```java

public class FileUpload extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
	
	//1. 사용자가 보내준 파일을 저장할 폴더경로(절대경로 써야함)
									//개발자 컴퓨터 말고 서버상의 경로
		
		String path = request.getSession().getServletContext().getRealPath("img");
		System.out.println(path);
		
		// 파일업로드->cos.jar
		MultipartRequest mr = new MultipartRequest(request, path,
				30 * 1024 * 1024, //30mb //파일최대허용용량지정(넘으면 예외) 단위는 바이트
				"utf-8", //request.charcter enconding 대체
				new DefaultFileRenamePolicy()); // 서버 나만 쓰는게 아닌데, 파일명 중복되면 어쩔껀지
												// a.jpg, a1.jpg, a2.jpg....
		
		String name = mr.getParameter("n");
		System.out.println(name);
							
		
		//파일 읽을때
		// 중복 안되게 처리한 것 떄문에 올릴때의 파일 이름이 중요한게 아님
		// 서버상에 실제로 올라간 파일명이 중요
		String file =  mr.getFilesystemName("f");
		System.out.println(file);
		String etc = mr.getFilesystemName("e");
		System.out.println(etc);
	
		

		response.setCharacterEncoding("utf-8");
		PrintWriter out = response.getWriter();
		
		out.print("<html>");
		out.print("<head>");
		out.print("<meta charset=\"utf-8\">");
		out.print("</head>");
		out.print("<body>");
		
		out.print("<h1>"+name+"</h1>");
		out.printf("<img src='img/%s' width=200px>",file);
		out.printf("<a href='img/%s'>사진보기</a>",file);
		out.printf("<a href='img/%s'>다운로드</a>",etc);
		
		
		
		out.print("</body>");
		out.print("</html>");
	
	
	
	}

}


```








