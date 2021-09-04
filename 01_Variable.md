# 변수 만들기

자료형(그릇): 변수 선언시 자료의 형태.
변수명(그릇이름): 변수 선언시 설정하는 이름

***
- 변수명은 자유롭되 몇 가지 제한이 있음 - 
* JAVA문법(예약어)사용 x, 숫자로 시작할 수 없음

* 소문사로 시작 할 것.

* 띄어쓰기 대신 _ 또는 낙타체 사용

(낙타체: 띄어쓰기가 필요한 부분의 알파벳 대문자로 입력)

ex) int myAge;

* 특수 문자는 _만 ($도 가능하긴 함)

*자바 문법을 꼭 써야되는 변수명이면 앞에 _사용


***
변수만들기 예시
```java
public class Variable1 {public static void main(String[] args) {// 내 나이를 저장
	   int myAge; // myAge라는 그릇을 만든것
	   myAge = 20; // myAge에 20을 담은 것
	   System.out.println(myAge);
	   System.out.println("myAge");

}
}
```

***

변수 선언과 초기화는 한번에 입력가능

예시

```java
int phonecost; // 변수 선언
	   phonecost = 1000; // 초기화
	   
	   	   
	   int phoneCost2 = 5000; // (변수 선언, 초기화 한번에)

```

## 자료형
1. 기본형   
int, double, char, boolean...    
메모리 공간 중 stack 영역에 실제 데이터가 저장 됨.    
stack 영역의 데이터들은 프로그램 종료시 자동처리 됨.   

2. 참조형   
객체의 참조 값을 나타내는 자료형   
String   
실제 값은 heap 영역에, stack영역 에는 값이 있는 heap의 번지 수가 저장 됨.   
heap 영역은 수동으로 정리 해줘야하나 자바는 자동정리됨. =>GC(Garbage Collection)   

>기본형상세  

> >  1. 정수형(소수점 없는 숫자)   
 byte 127까지, short 32222까지, int 21억얼마~까지, 21억이상 길어지면 long   

long 사용시 값 뒤에 L붙여야인식.   
```javalong myAge = 2300000000L; // long 예시```   

> >  2. 실수형(소수점 있는 숫자)   
float, double   
double이 default. float 사용시 long과 마찬가지로F붙여야 인식.   

> > 3. 글자(한 글자)    
char

> > 4. 문자/ 문자열   
String

***
정수에 int   
실수에 double   
글자에 String이 default.


***
3. 논리형(참/ 거짓)   
boolean 2개 중 하나만 입력가능(true / false)   

4. 아무것도 없다   
void   

# 키보드 입력받기   

Scanner 사용   

예시

```java
import java.util.Scanner; // Scanner 입력시 자동완성(ctrl + space)사용후 java.utill선택시 자동입력된다.

public class Variable4 {
public static void main(String[] args) {
	
	
	// 키보드 입력받을 준비
	Scanner keyboard = new Scanner(System.in);
	
	// 이름을 입력받기
	// 뭘 입력할지 표시
	System.out.println("이름 : ");
	String name = keyboard.next();
	
			// String 은 next();
			// 다른건 그 자료형이 뒤에 ex nextXXX();
	//나이를 입력받기
	
	System.out.println("나이 : ");
	int age = keyboard.nextInt();
	
	System.out.println(name+"님 당신은 "+ age +" 살 입니다." );
	
	//결과
	// oo님 당신은 oo살 입니다. '''



