# 예외처리(try catch)

예외발생시 예외처리를 위해 사용한다.

추후 추가 기재 필요.    

          에러(Error) : 자바 문법 안맞는거
	 				컴파일(번역) 못함
	 				프로그램 완성 안됨
					개발자 잘못
					
	 
	 
	 경고(Warning) : 뒷정리 덜 했거나, 사용하지 않는 자원 등...
	 				프로그램은 정상 작동.
	 				개발자 잘못
	 
	 
	 예외처리
	 예외(Exception) : 프로그램은 정상작동
	 			실행할 때 발생하는 예외상황 때문에 정상적인 실행이 안되는거
	 			개발자 잘못은 아니나 대비책 필요.


**try- catch 사용예시**

```java
System.out.println("x: ");
	int x = k.nextInt();
	System.out.println("y: ");
	int y = k.nextInt();
	
// 일단 try 구문실행, 문제가 발생하면 catch로 이동	
	try {
		System.out.println(x/y); //x:1 y:0입력시 예외발생
		
	} catch (Exception e) {
		// TODO: handle exception
		System.out.println("0으로 나눌 수 없어요");
		e.printStackTrace(); // 개발자 확인용
	}

// catch 종류

//catch (ArithmeticException e) /0으로 나눌수 없다
//catch (ArrayIndexOutOfBoundsException e) / 배열길이를 벗어난 값을 입력했을때
```

***
## try catch 와 throw(던지기 차이)

try 캐치는 발생한 메소드에서 문제해결.
throw는 말 그대로 에러 발생확인을 메소드를 불러온 상위 메소드에서 해결하도록 하는 것.!