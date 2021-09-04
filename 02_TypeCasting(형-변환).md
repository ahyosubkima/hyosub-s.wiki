Type Casting(형변환)   

자료형(그릇 종류)를 바꾸는 것.   

int와 int 연산 : 결과는 int   

```java
double a = 10 / 4; // 결과 값: 2.0 --> 10/4 가 기본형인int로 계산되어 소수점아래 값이 버려진다.   

double a = 10 / (double)4; // 2.5 -> double로 계산되어 2.5로 원하는 값을 출력.
	System.out.println(a);
```   
```java
// 각 자료형이 허용하는 용량내에서 형 변환이 가능

int aa= 10;
	long bb = aa; // int -> long
	int cc = (int) bb; //long -> int
	double dd = cc; //int -> double
	int ee = (int) dd; //double -> int
//String + ? = String 
	
	String ff = ee +""; // int -> String
	System.out.println(ff); // 문자 10

