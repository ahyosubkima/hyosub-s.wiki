**조건문(if)**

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
		