# 쿠키와 세션

파라미터, 어트리뷰트는 한번 이동한 jsp에서 또다른 jsp로 요청이 있을경우 어트리뷰트로 재포장하지 않으면 값이 다음 jsp로 전달되지 않는다. 

이 정보들을 계속해서 유지해서 다음 jsp로 전달하기 위한 방법이 쿠키, 세션.


- 요약하면, 사용자의 정보를 지속적으로 유지하기 위한 방법으로 사용



# 세션


세션은 JSP(서버)에서만 접근 가능하므로 보안 유지에 좋고, 저장 할 수 있는 데이터가 한계가 없다.

세션은 서버 상에 존재하는 객체로써 브라우저 단위 당 한 개씩 존재하고, 웹 브라우저를 닫기 전까지 페이지를 이동하더라도 사용자의 정보를 잃지 않고 서버에 보관할 수 있다.(대표적 예 : 로그인)

출처: https://clairdelunes.tistory.com/28 [거꾸로 바라본 세상]

1. 서버와 클라이언트 연결만 살아 있으면, 사이트 어디에서든 사용가능

2. 연결이 끊어지면 못씀(접속종료/ 브라우저 전부 다 닫음)

3. 세션유지시간 내에 '요청' 이 일어나지 않으면 죽음/ '요청' 등 작업일어나면 갱신( 유지시간 초기화)

## 세션 사용하기

java 모델 메소드에서

```java

public static void make1(HttpServletRequest request, HttpServletResponse response) {
	
String ccc ="세션!!";
		HttpSession hs = request.getSession(); // 세션 객체 hs에 담기
		hs.setMaxInactiveInterval(5); // 세션 유지시간 10초 
		hs.setAttribute("c", ccc); // 어트리뷰트에 담기

```

### JSP에서 사용

```jsp

${sessionScope.c} 서버와 클라이언트사이접속의 어딘가에 있기떄문에 SCOPE로 봐야한다~

```

### JAVA에서 session값 읽기

```java

public static void print2(HttpServletRequest req) {

String ccc= (String)req.getSession().getAttribute("c");

//req객체에서 세션얻기, 세션에서 인스턴스얻기, 얻은 object를 String으로 변환
```

# 쿠키


- 쿠키는 서버가 아닌 클라이언트 컴퓨터 하드디스크에 사용자 정보를 저장.

- 서버가 쿠키를 클라이언트에 저장해 두면 쿠키에 대한 정보를 필요로 하는 웹 페이지가 웹 서버에 요청될 때 

저장해 놓은 쿠키에 대한 정보를 웹 서버에 다시 건내준다. 쿠키는 사용자 측에 대한 정보를 보관해두었다가 웹 

서버의 요청에 의해 정보를 원하는 순간 사용할 수 있도록 하는 것.


출처: https://clairdelunes.tistory.com/28 [거꾸로 바라본 세상]

1. 클라이언트 컴픁에 파일로 저장

2. 접속을 끊어도, 재부팅을 해도 살아있음.

## 쿠키 사용하기

java 메소드에서

```java
public static void make1(HttpServletRequest request, HttpServletResponse response) {

String ddd = "쿠키!!!";
		Cookie coo = new Cookie("d", ddd); //javax.servlet 쿠키 import필요
		coo.setMaxAge(5*60); // 5분
		response.addCookie(coo); //쿠키는 response 객체를 사용한다.

```
	
### JSP에서 사용

```jsp

쿠키 : ${cookie.d.value}  cookie.쿠키명.value

```
	
### java에서 쿠키값 읽기

```java

public static void print2(HttpServletRequest req) {
	
Cookie[] cookies = req.getCookies(); //쿠키는 배열로 되어있음
		
		for (Cookie c : cookies) {
			System.out.println(c); // cookies 개수만큼 반복
			if (c.getName().equals("d")) { // 이름이 d인 쿠키
				System.out.println(c.getValue()); // //값읽기

```
		


		


