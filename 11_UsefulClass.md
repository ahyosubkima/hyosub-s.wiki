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



