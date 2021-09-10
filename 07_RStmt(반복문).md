# 반복문   

for,while   

**반복 횟수가 명확하면 for**

*for(초기화; 조건; 증감) { 반복될 문장}

예시   


```java
	for (int i = 0; i < 5; i++) {
		System.out.println("ㅎㅎ");
```

**반복 횟수가 명확하지 않으면 while**   

*while (조건문) {조건문이 참일시 반복할 문장
  +z++; // 증감식 필수(없을 시 무한루프)   
}

예시

```java
int z =0;
	while (z<5) {
		System.out.println("ㅋㅋ");
		z++; //증감식 없으면 무한루프
	}
```

***
### for문 연습
```java
for (int i = 0; i < -1; i++) {
		System.out.println("1");
	}//참일때만 출력
```

예시1. 0, 2, 4, 6 출력
```java

for (int i = 0; i < 7; i+= 2) {
	System.out.println(i);
}
```

예시2. 0, 2, 4, 6, 8 출력(for문 속 if 중첩)
```java
for (int i = 0; i <= 8; i++) {
		if (i%2==0) {
			System.out.println(i);
	//		Thread.sleep(1000);
		}
		
	}
```

예시3. 1~10까지 더하기   

for 문 들어가기전 변수선언하여 사용.

```java
int sum = 0;
	for (int i = 1; i <= 10 ; i++) {
		sum= sum+i;
		
	}
	System.out.println("합:"+sum);
```


***

## 반복문 무한루프
for문, while문 모두 무한루르 시킬 수 있다.


```java

//for문 아무조건도 입력하지 않고도 실행가능.
for (;;) {
		System.out.println("for문 무한루프"+a);
		a++;
		if (a>10) {
			break;	// for문 탈출
		}

		int b=0;
	while (true) {
		System.out.println("while문 무한루프"+b);
		b++;
		if (b>5) {
			break; // while문 탈출.
```
### 반복문탈출   

**반복문 탈출을 위해 break를 사용한다**   
break: 	현재 위치에서 가장 가까운switch문 또는 반복문 탈출.

무한 루프시키고 for문 while문 안에서 break로 조건을 작성가능.

## 중첩 for

for, while 반복문 모두 중첩가능하다   

예시

```java
for (int dan = 2; dan <= 9; dan++) {
		System.out.printf("%d단\n",dan);
		for (int j = 1; j <= 9; j++) {
			System.out.printf("%d x %d = %d\n",dan,j,dan*j);
			
		}
		System.out.println();
	}

//9x9단 n단 안의 for문 9번반복 되는 모습이다.

```
2중for문 연습문제   

```java
/*   
	 * z   
	 * z   
	 * z z   
	 * z z   
	 * z z z   
	 *    
	 */

```

   
코드   
```java

	for (int i = 1; i <= 5; i++) {
			for (int j=3; j <= i; j++) {
				if (j>=3) {
					System.out.print("z");
					j++;
				}
				
				}
			
			
			System.out.print("z");
			System.out.println();
			}
			
			System.out.println("-----------------");
				
//********* 다양한 방식으로 접근 가능하다********************

			
//			String z = "z";
//			for (int i = 1; i <= 5; i++) {
//
//				// 라인
//				for (int j = 1; j < 2; j++) {
//
//					System.out.print(z);
//					if (i % 2 == 0) {
//						z += "z";
//					}
//				}
//				System.out.println("");
//		
//			}
			
//for (int i = 2; i < 7; i++) {
//				
//				for (int j = 0; j < i / 2; j++) {
//					System.out.print("z ");
//				}
//				System.out.println();
//			}
```

연습문제2

```java
	/*   
	 * z   
	 *  z   
	 *   z   
	 *    z   
	 *     z   
	 *    
	 */
```


코드   
```java	
			for (int i = 1; i <= 5; i++) {
				for (int j=1; j <= i; j++) {
						System.out.print(" ");
					
					}
				
				
				System.out.print("z");
				System.out.println();
				}
```

연습문제 3   

```java
		
	/*
	 * z    
	 *    
	 *   z   
	 *    
	 *     z   
	 *        
	 *       z   
	 *        
	 *         z
	 */

```


코드   

```java	
			for (int i = 1; i <= 5; i++) {
				for (int j=1; j <= i; j++) {
						System.out.print(" ");
					
					}
				
				
				System.out.print("z");
				System.out.println();
				System.out.println();
				}

```



# 반복문 이용한 간단한 게임 만들기

while문 이용하여 컴퓨터가 0~3사이 랜덤값을 뽑고, 컴퓨터가 뽑은 숫자와 일치할때까지 반복.   

```java

/ 0~3 사이 랜덤값
	
	Random r = new Random();
	Scanner k = new Scanner(System.in);
	
	
	int com = r.nextInt(4);
	int mynum = 5;
	
	// 내가 입력한게 컴 숫자랑 일치할때까지 반복(맞추면끝)
	
	while (com != mynum) {
		com = r.nextInt(4);
		System.out.println(com);
		System.out.println("입력하시오");
		mynum = k.nextInt();
	}
	//while문 속에 랜덤뽑는코드가 있기떄문에 틀리면 계속 새로운 수를 랜덤생성한다

//-------------


        //랜덤 수를 밖에서 뽑았기때문에 한번뽑은 랜덤숫자가 정답을 맞출 때까지 유지된다.
//	while (true) {
//		
//		System.out.println(com);
//		System.out.println("입력하시오");
//		mynum = k.nextInt();
//		if (com == mynum) {
//			break;
//		}
//	}
	
	
	System.out.println("정답");
	
```

while문에 if 사용하기   

```java
	
/*if문 사용
 * 
 * 1. 상품등록 2. 상품검색 3.상품삭제  4.종료
 * 
 * 몇  번 입력(입력받기)
 * 
 * 1번 입력하면 '등록합니다 2번이면 ' 검색합니다
 * 품명: (입력받기)<
 * 
 * 3번 입력하면 '삭제합니다
 * 4번입력하면 프로그램종료
 * 
 * 그외 번호 입력시 입력오류 출력
 */
	Scanner k = new Scanner(System.in);
	//
	while (true) {
		System.out.println("1. 상품등록 2. 상품검색 3.상품삭제  4.종료");
		int a = k.nextInt();
		if (a==1) {
			System.out.println("등록합니다");
			System.out.print("품명: ");
			k.next();
		}
		else if (a==2) {
			System.out.println("검색합니다");
			System.out.print("품명: ");
			k.next();
		}
		else if (a==3) {
			System.out.println("삭제합니다");
		}
		else if (a==4) {
			break;
	}
		else {
		System.out.println("입력오류");
		}
	}// else if 대신 다중if사용시 if문 전부 다 확인후 반복이기때문에 else if가 더효율적이다.
	

```
### break 와 continue

	break 현재 위치에서 가장 가까운 swith문 또는 반복문 탈출.
	

        continue 현재 반복을 건너뛰고 증감식으로 넘어감.(다음 반복을 진행)

예시
```java
for (int i = 1; i < 11; i++) {
		if (i%2==1) {
			continue; // continue 이후 진행하지 않고 돌아가 다음반복실행
		}
		System.out.println(i);
	}

```
결과로2,4,6,8,10만 출력한다.   

### 레이블   

레이블 이름이 붙은 것을 break로 종료시킨다.   

예시

```java
Scanner k = new Scanner(System.in);
	
	int ans = 0;
	
	aaa : for (int i = 0; i < 3; i++) {
		
	bbb : while (true) {
	
	System.out.println("정답은?");
	ans = k.nextInt();
	
	switch (ans) {
	case 1:
		System.out.println("1번");
		break;
	case 2:
		System.out.println("2번");
		
		break;
	case 3:
		System.out.println("3번");
		
		break;
	case 4:
		System.out.println("4번. 종료");
		
		//break bbb; //레이블 이름이 붙은 것을 종료시킴 (while문 탈출, for문에의해 추가반복3회)
			break aaa; //for문 종료
	default:
		System.out.println("오류");
		break;
	}

	}
	
	}



```


