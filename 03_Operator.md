**대입 연산자**: = ---> 오른쪽 값을 왼쪽에 담는다는 뜻. 같다는 ==   

**산술 연산자**: + - * / %

```java
int x = 10;
int y = 5
int hab = x + y;
int cha = x - y;
int gob = x * y;
int mok = x / y;
int p = x % y; // 나누고 난 나머지 값
```   

**증감 연산자**: +=, -=, *=, /=, %=   

```java
int x = 10;

x+= 1; //x= x+1  //x에 1을 더함
 //x = x+1; // x에 x+1을 담음 = 11
 x -= 2; // x= x-2; // x에서 1을 뺌
 x *= 2; // x= x*2// x에 2를 곱함
 x /= 2; // x= x/ 2;// x를 2로 나눔

```   

**전위 후위 연산자**   : ++ --

```java

x++; // 1증가 ++x; 
 x--; // 1감소 --x;

```
**논리(비교)연산자**: 결과로 boolean값(true/false)이 나오는 것.    
//// >(초과), <(미만) >=(이상) <=(이하), ==(같다), !=(같지않다)

** 결합 연산자**: 논리 연산자 여러개를 묶는 것.   

&&(and) : A && B : A와 B를 모두 만족하면 true   
||(OR) : A || B : A나 B를 하나를 만족하면 true   
^(XOR) : A ^ B : A나 B 둘 중 하나만 만족해야 Ture   

**단항 연산자** : ! (not) : !A : A의 결과를 반대로.
	
예시
```java
// 놀이기구를 타도 되는 지 안되는 지 체크하는 프로그램
		// 키, 나이
	int height = 180;
	int age = 30;
// 키가 200넘고, 나이가 10살이상이면 타도 됨
boolean ok = height > 200 && age >= 10;
	// 확률이 낮은 것을 앞으로 배치하면 연산 횟수를 줄일 수 있다.(and조건)
// 나이가 10살이상이거나, 키가 200 넘으면 타도 됨
boolean ok2 = height > 200 || age>=10;
	// 확률이 높은 것을 앞으로 배치하면 연산 횟수를 줄일 수 있다.(or조건)
// 키가 200이 넘으면 타면 안 됨
	boolean impossible = !(height > 200);
        // false값을 ture로 반전하여 출력. 

```


**삼항 연산자**: 그거 아님 이거   
조건식 ? 조건 만족시 값(true) : 조건 불만족시 값(false)   

예시

```java
          // 나이가 8살이 넘으면 welcome, 안넘으면 go home.
	   String msg =  age  > 8 ? "Welcome" : "Go home";
	   System.out.println(msg);
	   
	  // 입장료
	   // 키가 200넘거나 나이가 20 이상이면 10000원, 아니면 5000원
	   int ticketprice = height > 200 || age >=20 ? 10000 : 5000;
	  	  
	  //할인
	  // 나이가 짝수면 1000원, 아니면 500원
	  int dc =    age % 2 == 0 ? 1000 : 500;
	    		  //2로 나누면 짝수는 나머지 0
	   // 총요금
	  //  입장료- 할인금액 = 총요금
	  
	  int total = ticketprice - dc;
	  
	  System.out.println("입장료\t:"+ticket);
	  System.out.println("할인\t:"+dc+"원");
	  System.out.println("총 요금\t:"+total+"원");


