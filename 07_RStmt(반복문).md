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

**반복문 탈출을 위해 break를 사용한다**   
break: 	현재 위치에서 가장 가까운switch문 또는 반복문 탈출.





