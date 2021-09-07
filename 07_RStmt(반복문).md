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



