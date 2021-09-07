# 조건문(if)

**if(조건식){조건이 참일때 실행 될 문장}

예시

```java

	int age = 35;
	
	// 나이가 70이상이면 "안녕하십니까" 출력, 아니면 "어리시네요" 출력
	
	if (age>= 70) {System.out.println("안녕하십니까");}
	else {	System.out.println("어리시네요");	}
		
	//String msg = age >= 70 ? "안녕하십니까" : "어리시네요";
	//System.out.println(msg); //if,else문과 같은 값이 출력되게된다.
	
	// 나이가 홀수이고, 10살 미만이면"ㅋㅋㅋ" 아니면 "ㅎㅎㅎ" 출력
	int age2 = 3;
	if (age2 %2 == 1 && age2 <10) {System.out.println("ㅋㅋㅋ");		
	}else {		System.out.println("ㅎㅎㅎ");	}
	
	
	// 나이가 1살초과, 5살미만이면 "ㅎㅅㅎ" 출력 (age2활용)
	if (age2>1 && age2<5) {System.out.println("ㅎㅅㅎ"); 

        // 부등호 2개활용 불가. &&(결합연산자) 활용할 것.


```
		

***

**if, else if, else (여러조건에 대해 사용)**

```java
//test
	// 키카 150 이상이면 welcome
	// 130<= 키 < 150 이상이면 welcome Friend
	// 100<= 키 < 130 이상이면 welcome Boy
	// 나머지는 Get out
	int height = 120;
	
	if (height >= 150) {
		System.out.println("Welcome");
			}else if (height >= 130) { 
				System.out.println("Welcome Friend");
				
			}else if (height >= 100) {
				System.out.println("Welcome Boy");
				
			}else {
				System.out.println("Get out");
				
			}
```



위쪽부터 순서대로 대입해나간다.   
조건이 중복될 경우 전부 해당되도 최상위만 출력하게 되므로 그럴 때에는 다중if문으로 설계가 필요하다.

***


**중첩if문, 다중 if문**     

중첩 if문 : if속의 if, 첫번째 조건 성립해야 두 번째 조건문 돌입.

다중 if문 : if 여러개 사용. 각 조건에 맞으면 실행.

중첩if 예시 1

```java

// 12의 경우 3의배수이면서 4의배수이기 때문에 두 문장 다 출력.
// 4를 넣으면 4의 배수이지만 3의배수가 아니기때문에 else의 문장이 출력된다.

int c = 12;

if (c%3==0) {
	System.out.println(c+"는 3배수");
	
	if (c%4==0) {
		System.out.println(c+"는 4배수");
	}else {
		System.out.println("3배수라 첫문장은 실행됐지만 4배수는 아님");
	}
}else {
	System.out.println(c+"에 4가 있지만 중첩이라 안에꺼 실행 안됨");
}

```
중첩if 예시 2

```java

Scanner k = new Scanner(System.in);
	
	System.out.println("ID 입력 : ");
	String id = k.next();
	
	
	System.out.println("PW 입력 : ");
	String pw = k.next();
	
	// 실제 존재하는 id, pw 임의 생성 -가 데이터
	// id- mz
	// pw- 1004
	
	// 로그인 시스템
	
	// id가 틀리면 "id 에러" 출력
	// pw가 틀리면 "pw 에러" 출력
	// 둘 다맞으면 "로그인 성공" 출력
	
	if (id.equals("mz")) {
		if(pw.equals("1004")) {
		System.out.println("로그인 성공");}
		else {			
			System.out.println("pw 에러");
		}
	}
	else {
		System.out.println("id 에러");
	}
```

ID가 틀리면 pw는 확인할 필요도 없기때문에 &&를 사용하는 것이아닌 id먼저 체크함으로서 효율적으로 쓸 수 있다.   

다중 if 예시

```java

int num = 9;

	if (num %2 == 0) {
		System.out.println(num+"는 2의 배수입니다.");// 9는 2의배수가 아니므로 출력되지않는다.
	}

	if (num %3 == 0) {
		System.out.println(num+"는 3의 배수입니다.");
	}
```


***

**if else <=> 삼항연산자 (조건문) ? 참 : 거짓**    

**switch case <=> if문**

상기와 같이 바꿔 사용할 수 있다.

***
# switch case   

```java

// 이병(1), 일병(2), 상병(3),병장(4)
	String grade = "일병";
	
	
	switch (grade) {
	case "이병":
		System.out.println("눈치");
	case "일병":
		System.out.println("관등성명");
	case "상병":
		System.out.println("훈련");
	case "병장":
		System.out.println("잠");

	default:
		break;
	} //해당되는 case 부터 break를 만날때까지 출력한다.

```

** 범위로 설정할 수 없는 비연속적인 수에 대해 설계할 때 좋다.**   

예시

```java
// Test
	
	// 각 월이 며칠까지 있는지 알려주는 프로그램
	// ex> 1입력하면 -> "31일 까지" 출력
	
	// 1,3,5,7,8,10,12 31일까지
	// 4,6,9,11 30일까지
	// 2 28일까지
	
	Scanner k = new Scanner(System.in);
	
	System.out.println("궁금한 월을 입력하세요");
	int month = k.nextInt();
	switch (month) {
	case 1,3,5,7,8,10,12:
		System.out.println("31일까지");
		
		break;
	case 4,6,9,11:
		System.out.println("30일까지");
	
	break;

	default:System.out.println("28일까지");
		break;
	}
```

# 출력형태의 간소화 관련

```java

	// 성적 평균점수와 등급을 알려주는 프로그램
	
	//입력받기 (중간, 기말)
	
	// 평점 구하기
	
	// 판정
	// 90점 이상 A (훌륭합니다)
	// 80점 이상 B (대단합니다)
	// 70점 이상 C (조금 더 노력하세요)
	// 60점 이상 D (공부좀 해라)
	// 나머지 F (그래..)
	
	Scanner k = new Scanner(System.in);
	
	System.out.println("중간성적을 입력하세요:");
	int middle = k.nextInt();
	System.out.println("기말성적을 입력하세요:");
	int last = k.nextInt();
	
	double average = ((double)middle + last)/2;
	//System.out.println("평점:"+average);
	
	if (average >=90) {
		System.out.println("평점 :"+average+"\n등급:A");
	}else if (average >= 80) {
		System.out.println("평점 :"+average+"\n등급:B");
	}else if (average >=70) {
		System.out.println("평점 :"+average+"\n등급:C");
	
	
}else if (average >= 60) {
	System.out.println("평점 :"+average+"\n등급:D");
}else {
	System.out.println("평점 :"+average+"\n등급:F");
}
```
하기와 같이 간소화 가능

```java

	Scanner k = new Scanner(System.in);
	
	System.out.println("중간성적을 입력하세요:");
	int middle = k.nextInt();
	System.out.println("기말성적을 입력하세요:");
	int last = k.nextInt();
	String grade = "F";
	double average = ((double)middle + last)/2;
	
	if (average >=90) { 
		grade = "A";
	}else if (average >= 80) {
		grade = "B";
	}else if (average >=70) {
		grade = "C";
	}else if (average >= 60) {
		grade = "D";
	}else {
		
		System.out.println("평점:"+average);
		System.out.println("등급"+grade);

```
 출력형태를 간단히 하므로써 유지보수가 쉬워졌다   

 But 모든형태를 간소화할 수 있는것이아니므로 무조건적인것은아님(설계에따라 달라진다)


***

## 알아두기


== 와 .equals() 는 다르다.   
(heap 영역관련 된 내용)  

```java  

	Scanner k = new Scanner(System.in);
	
	System.out.println("어려워요??");
	
	System.out.println("가. 그렇다\t\t나. 아니다");
	String ans = k.next();
	 	if (ans.equals("가")) {
		System.out.println("힘내세요");
	}else if (ans.equals("나")) {
		System.out.println("좋네요");
	}else {
		System.out.println("입력오류");
	}
```

상기와 같이.equals를 사용할 필요가 있음.

