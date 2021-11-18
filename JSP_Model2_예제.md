# 번돈쓴돈남은돈확인

1.첫페이지(index)만들기

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

	<form action="HC" method="post">
		<table>
			<tr>
				<td>번돈 : <input name="earn"> </td>
			</tr>
			<tr>
				<td>쓴돈 : <input name="spend"></td>
			</tr>
			<tr>
				<td> <button>남는돈?</button> </td>
			</tr>
		</table>
	</form>


</body>
</html>
```
2. 컨트롤러 만들기

3. doGet 메서드에 index로 갈수 있게 작서하기

```java
package com.hs.hc;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/HC")
public class HC extends HttpServlet {
	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		request.getRequestDispatcher("Index.html").forward(request, response);
		
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		M.calc(request);
		request.getRequestDispatcher("output.jsp").forward(request, response);
	}

}
```

4. doGet 사용중이므로 index의 form 제출을 post로 하기

5. 모델 클래스 생성 및 메소드 작성하기

6. 아웃풋 페이지로 이동하는 forward작성
 
컨트롤러부분
```java

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		
		M.calc(request);
		request.getRequestDispatcher("output.jsp").forward(request, response);
	}
```

5.모델부분

6.모델 부분에서 index의 파라미터 값을 받고 계산,

7.남은 돈을 계산하여 set attribute를 이용 객체로 output.jsp로 날려보낸다.


```java

package com.hs.hc;

import javax.servlet.http.HttpServletRequest;

public class M {

	public static void calc(HttpServletRequest request) {

		//값 받기
	int e = Integer.parseInt(request.getParameter("earn"));
	int s = Integer.parseInt(request.getParameter("spend"));
		
	
	//남은돈 계산
		int result = e-s;
		
		System.out.println(e);
		System.out.println(s);
		System.out.println(result);

		//set Attribute를 한데 뭉치자 
		//각 값들을 모아서 새 클래스 객체 만들어서 한번에 보내기
		
		//Remain r = new Remain(e,s,result); 오버로딩 생성자로 값집어넣기
		
		Remain r = new Remain(); // 기본생성자 + setter로 값설정
		r.setE(e);
		r.setS(s);
		r.setR(result);
		
		
		request.setAttribute("rr", r);
		
	}

}

```

8.값을 담을 객체를 만들기 위해 속성, 생성자 ,getter setter를 다른 클래스 파일에 만든다.

```java
package com.hs.hc;

public class Remain {
	private int e;
	private int s;
	private int r;
	
	public Remain() {
		// TODO Auto-generated constructor stub
	}

	public Remain(int e, int s, int r) {
		super();
		this.e = e;
		this.s = s;
		this.r = r;
	}

	public int getE() {
		return e;
	}

	public void setE(int e) {
		this.e = e;
	}

	public int getS() {
		return s;
	}

	public void setS(int s) {
		this.s = s;
	}

	public int getR() {
		return r;
	}

	public void setR(int r) {
		this.r = r;
	}
	
	
	
	
}
```

9.모델에서 객체를 만든 후 setAttribute로 포장.

10.만든 객체를 활용하기 위해서 output.jsp에서 받는다.
Remain 클래스의 객체를 object로 실어 보냈기때문에 다시 Remain으로 받아주면 사용할 수 있다.

11.output 페이지

```html

<%@page import="com.hs.hc.Remain"%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<%
Remain r= (Remain)request.getAttribute("rr");
%>
<body>

<table>
			<tr>
				<td>번돈 : <%= r.getE() %> </td>
			</tr>
			<tr>
				<td>쓴돈 : <%= r.getS() %></td>
			</tr>
			<tr>
				<td> 남는돈? : <%= r.getR() %> </td>
			</tr>
		</table>

</body>
</html>

```


