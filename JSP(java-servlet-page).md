# JSP(java servlet page)

html베이스에 자바코드를 넣는 형태로 작업 -> 서블릿 노가다보다 작업이 편해짐.

html 베이스에 java로 작성을하면 톰캣이 servlet으로 바꿔서 실행을 해준다.

-다이내믹 프로젝트- web app - jsp 파일생성 후 사용

<% %> 안에 메소드, 속성등 java문 작성 <%= %>로 변수사용 가능.

# 스파게티 코드
html문 사이사이에 java코드를 넣고 다시 html문을 작성하는 형태로 당연히 사용가능하지만,

그렇게 작성하게 되면 가독성이 현저하게 떨어지기 때문에 가능하면 java가 필요한 부분을 몰아서 작성하고

html에 적용 되는 변수만 넣어 가독성을 높일 수 있도록 해야한다.

## JSP사용 연습 (단위 변경해보기)

내가 짠 코드body만

1. <% %> 한줄 씩 쓸 필요없음. 

2. html사이에 java 조건문 등이 들어가 있어 어지러움

3. java 변수때문에 link 태그위치이상 에러.(실행에는 문제없음)

4. checkbox이외에는 중복선택이 기본적으로는 불가하기 때문에 배열로 굳이 받을 필요가 없다.

```jsp
<body>
<% double inputValue = Double.parseDouble(request.getParameter("inputvalue")); %>>
<% String [] change = request.getParameterValues("change"); %>
<% double result =0; %>
<% String unitCount =null; %>
<% DecimalFormat df =new DecimalFormat("0.0"); %>
<table border="1">
<tr>
<td colspan="2"  id="title" >단위변환</td>
</tr>
<% for(String s: change){
	if (s.equals("1")) {
		result = inputValue/2.54;
		unitCount = s;
	} else if (s.equals("2")) {
		result = inputValue*0.3306;
		unitCount = s;
	}else if (s.equals("3")) {
		result = (inputValue * 9/5) + 32;
		unitCount = s;
	} else {
		result = inputValue/1.609;
		unitCount = s;
	}
	System.out.println(unitCount);
}%>
<% if(unitCount.equals("1")){%>
	<link rel="stylesheet" href="Calc2.css">	
	<% }%>
<% if(unitCount.equals("2")){%>
	<link rel="stylesheet" href="Calc3.css">	
	<% }%>
<% if(unitCount.equals("3")){%>
	<link rel="stylesheet" href="Calc4.css">	
	<% }%>
<% if(unitCount.equals("4")){%>
	<link rel="stylesheet" href="Calc5.css">	
	<% }%>
<tr><td>변환할값 <%=inputValue %> 
<% if(unitCount.equals("1")){
	unitCount = "cm";
	}else if(unitCount.equals("2")){ unitCount = "㎡";} 
	else if(unitCount.equals("3")){ unitCount = "℃";}
	else{unitCount = "km/h";}%> <%= unitCount %></td></tr>
<tr><td>단위변환
<%= df.format(result) %> <% if(unitCount.equals("cm")){
	unitCount = "inch";
	}else if(unitCount.equals("㎡")){ unitCount = "평";} 
	else if(unitCount.equals("℃")){ unitCount = "℉";}
	else{unitCount = "mi/h";}%> <%= unitCount %>
</td>
</tr>
<tr><td colspan="2" > 변환완료 </td> </tr>

</table>



</body>

```

강사님 수정버전 body만

기존 html틀에서 변수가 되는 부분을 파악하여 해당 위치에만 변수가 적용 되도록 하고,

조건을 위한 java문을 위쪽에 몰아배치하므로서 가독성이 올라갔다.

style, class 에도 변수가 사용가능.



```jsp
<body>
	<%
	int num = Integer.parseInt(request.getParameter("num"));
	String unit = request.getParameter("unit");
	String danwi2 = "mi/h";
	String cn = "d";
	double result = num /1.6;
	if(unit.equals("cm")){
		result = num / 2.54;
		 danwi2 = "inch";
		 cn = "a";
	} else if(unit.equals("㎡")){
		danwi2 = "평";
		 cn = "b";
	}else if(unit.equals("℃")){
		danwi2 = "℉";
		 cn = "c";
	}
	
	String result2 = String.format("%.1f", result);
	%>
	
	<form action="NewFile.html">
	<table id="<%=cn %>">
		<tr>
			<td id="td1">변환결과</td>
		</tr>
		<tr>
			<td><%=num%> <span class="<%=cn %>2"><%=unit %></span></td>
		</tr>
		<tr>
			<td>↓</td>
		</tr>
		<tr>
			<td><%=result2%> <span class="<%=cn %>2"><%=danwi2 %></span></td>
		</tr>
		<tr>
		<td><button>돌아가기</button></td>
		</tr>
	</table>
	</form>

</body>
```


