# UsefulClass

유용하게 사용할 수 있는 클래스들에 대해 기술.

.charAt() : 해당위치의 한글자 출력   

.length() : 해당문 전체 글자 수 출력

```java

	String ss= new String("와우 곧 점심");   //new 쓰면 메모리에 실제로 뭐가 만들어졌다라고 이해
			
	//ss 의 두번째글자 출력
	
		System.out.println(ss.charAt(1));
		
		//ss의 세번째 글자출력
		System.out.println(ss.charAt(2)); // 2글자라서 에러
		
		//ss의 전체 글자 수 출력
		System.out.println(ss.length());

```

***

.startWith() 시작하는 문자 비교후 boolean값 출력

.endwith() 끝 문자 비교후 boolean값 출력


```java

//ss가 '와' 로 시작하는가? =>t
System.out.println(ss.startsWith("와"));
	
//ss가 '음' 로 끝나는가? =>f
System.out.println(ss.endsWith("음"));
	
//ss가 '심' 로 끝나는가? =>t
System.out.println(ss.endsWith("심"));

```


***

.replace(a,b)  a를 b로 대체(replace)


.substring(a,b) a부터 b-1번째까지 출력


```java
//ss 에 '곧' 을 '이제'로 바꾸기
System.out.println(ss.replace("곧", "이제"));
ss = ss.replace("곧", "이제");

//ss에 2~4번째 글자까지 출력 =>(우 이)
System.out.println(ss.substring(1, 4));

```

***

## 문자열 분리

.split(",") : 콤마를 기준으로 '배열(array)에 담아준다.

```java


String sss = "사과,딸기,바나나";

// 문자열 분리

String[] sss2 = sss.split(",");// 콤마를 기준으로 배열에담음


/// foreach sss3에 sss2배열을 순차적으로 출력(0,1,2)
for (String sss3 : sss2) {
	System.out.println(sss3);
	
}
```
StringTokenizer : String을 Token화한다. 쪼갠다.

```java

StringTokenizer st = new StringTokenizer(sss,","); //문자를 잘라주는 칼(문자열,나누는기준)
System.out.println(st.nextToken()); //사과 //.nextToken()으로 잘려진 문장조각 확인
System.out.println(st.nextToken()); //딸기
System.out.println(st.nextToken()); //바나나

```

while문에 .hasMoreTokens로 token이 몇개인지 확인할 수 있다.


```java
StringTokenizer st2 = new StringTokenizer(sss, ",");
while (st2.hasMoreTokens()) { //토큰이끝날때까지 반복
	System.out.println(st2.nextToken());
}

```
### 문자열 붙이기

StringBuffer로 heap 영역에 큰 Buffer(박스) 를 만든뒤

.append로 글자를 그 박스에 계속 담을 수 있다.

string에 바로 +로 붙이는 것은 heap영역에 계속 지웠다 썼다를 반복하기 때문에 좋지 않음.

```java
//문자열 붙이기

String s1 = "곧";

//안 좋은 방법 계속해서 heap영역에 새로운 string값 생성(heap 영역에 지웠다 썼다 반복)
s1 += "끝";
s1 += "나";
s1 += "네";
s1 += "요";

System.out.println(s1);

StringBuffer sb = new StringBuffer();


// 좋은 방법. 수정가능한 문자열 객체(heap영역에 만들어진 buffer에 추가하는 형식.)
String s2 = "곧";
sb.append(s2);
sb.append("끝");
sb.append("나");
sb.append("네");
sb.append("요");

String s3 = sb.toString(); // string string buffer는 다르기떄문에 string에 string buffer 넣을 때는 변경필요.

System.out.println(sb);
System.out.println(s3);

```

***

## Java.util 날짜 입 출력.


```java

Date d= new Date();
	System.out.println(d); // 현재 정보 출력
	
	//Date -> String
	// y M d a h m s (연 월 일 am,pm 시간 분 초)
	
	SimpleDateFormat sdf = new SimpleDateFormat("MM월 / dd일 hh : mm"); //SDF로 형식지정
	System.out.println(sdf.format(d)); //오늘 정보를 상기형식으로 출력
	
	String s = sdf.format(d); // String 형식이므로 string에 담아진다.
	System.out.println(s);
	
	System.out.println("------------------------------");
	
	// Test
	
	// sdf2 ->  시 : 분 : 초 
	// 콘솔에     20:10:15
	
	SimpleDateFormat sdf2 = new SimpleDateFormat("hh : mm : ss ");
	System.out.println(sdf2.format(d));
	
	// String -> Date
	
	String s2 = "01/11-21";
	
	SimpleDateFormat sdf3 = new SimpleDateFormat("dd/MM-yy"); //s2가 어떤형식으로 되어있는 것인지를 설정
	
	try {
		
		Date d2 = sdf3.parse(s2); //반드시 예외처리 해줘야함 안그러면 에러.
		System.out.println(d2);
	} catch (ParseException e) {
		// TODO Auto-generated catch block
		e.printStackTrace();
	}

```