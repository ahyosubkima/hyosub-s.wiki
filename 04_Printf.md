**prinf로 다양한 형태를 다양한 형태로 출력.**  

println : 출력 후  줄바꿔줌   
print : 출력   줄 안바꿔줌   
printf : 출력 형식 잡을 때 사용   

\n 엔터역할  
 \t 탭역할  
 \r: Carriage return (커서를 맨 앞으로)

System.out : 표준 출력공간   
System.in : 표준 입력공간


***
예시

```java

	int a = 1;
	double b= 1.23456;
	String c = "abc";
	
	// %d : 정수형 변수 값 들어올자리 - %03d : 3자리 수로 출력 ex)001
	// %f : 실수형 변수 값 들어올자리 - %.2f  : 소수점 2자리로 출력 ex)1.23
	// %s : String 변수 값 들어올자리


System.out.printf("%03d\n",a);
System.out.printf("%.2f\n",b);
System.out.printf("%s\n",c);

System.out.printf("a는 %02d 이고, b는 %.1f이고, c는 %s이다\n",a,b,c); //문장 사이에 삽입가능.
//문장사이에 \" 로 "(큰따옴표)의 출력이 가능하다.