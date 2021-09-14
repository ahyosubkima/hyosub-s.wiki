# Array

변수칸 여러개만들기.

같은 타입의 데이터를 연속된 공간에 나열시키고, 각데이터에 인덱스(번지 수)를 부여해 놓은 구조.!

```java

Scanner k = new Scanner(System.in);
	
	int aa[] = new int [4]; // 4칸 짜리 변수 (칸은 인덱스, 색인)
//  aa[0]~[3] 까지 변수를 선언.
	int hap = 0;
	
	System.out.println("1번 숫자 입력: ");
	aa[0] = k.nextInt();
	System.out.println("2번 숫자 입력: ");
	aa[1] = k.nextInt();
	System.out.println("3번 숫자 입력: ");
	aa[2] = k.nextInt();
	System.out.println("4번 숫자 입력: ");
	aa[3] = k.nextInt();

//각 변수에 값을 대입
	
	hap = aa[0]+aa[1]+aa[2]+aa[3];
	System.out.println(hap);

```

들어갈 값(요소,element)를 모를때 변수선언만 먼저 할 수 있다.
각 칸에는 0이 기본으로 들어가 있음.

```java

	int [] engScore = new int[5]; //5칸 0,1,2,3,4
	System.out.println(engScore);

```
***   

값을 알고 있을 때는 기존과 같이 변수선언과 초기화를 동시에 할 수 있다.

```java
//int[] engTest = new int[] {1,2,3,4,5}; 
	int[] engTest = {1,2,3,4,5}; // 상기 코드를 축약한 것.(선언, 초기화 한번에)
        System.out.println(engTest[1]); // engTest[1]에 넣은 값:2를 출력
	System.out.println(engTest.length); // 몇 칸짜리인지를 출력.

```

## Array와 for, foreach

Array는 for, foreach와 함께 자주 쓰인다.


## for 예시
```java
int[] jpTest = {50,60,70,80,90};

for (int i = 0; i < jpTest.length; i++) {
System.out.println(jpTest[i]);
 // jpTest[0]~jpTest[4]까지 변수선언 및 초기화 되어있으므로 50,60,70,80,90이 출력 된다.
}
```


## foreach   
for each 문은 array(배열)의 칸수(항목수) 만큼 실행 부분을 반복.
반복이 될 때마다 array값을 순차적으로 대입해준다.

for each 문은 오직 배열의 값을 가져다 사용할 수 만 있고 수정할 수는 없다.

```java

for (int asd : jpTest) {
		System.out.println(asd); //asd에 배열 값을 순차적으로 반복해준다.
	}

//for문 예시와 동일한 값 콘솔에 출력.
```


***

String 변수 array

```java

	String[] names = {"김초롱","재식","건우"};
	
	for (int i = 0; i < names.length; i++) {
		System.out.println(names[i]);
		
	}
	
	for (String s : names) {
		System.out.println(s);
	}
	
//상기 for, foreach모두 같은값을 출력한다
```

array 값 저장과 for

***
```java
int[] push = new int[5]; //5칸 짜리 array 생성.
	
	
	//만들고 초기화를 안하면 0이 자동으로 들어가 있음
	for (int i = 0; i < push.length; i++) {
		System.out.println(push[i]);
	}
	
	System.out.println("----");
	
	for (int i = 0; i < push.length; i++) {
		push[i] =i+1;
		System.out.println(push[i]); // push[0]~[3]에 1,2,3,4,5 입력
	}
	System.out.println("-------");
	// 저장된거 다 더하기
	int hab = 0; //합 변수 선언
	for (int i = 0; i < push.length; i++) {
	
		hab += push[i]; //상기 입력한 push값을 더한다. 
		System.out.println(hab);
	}
```


***
for, foreach 사용하여 하기와 같이 출력하기
```
aa[0] = 100	aa[1] = 200	aa[2] = 300	aa[3] = 400	
bb[0] = 100 	bb[1] = 200 	bb[2] = 300 	
cc[0] = 100 	cc[1] = 200 	
dd[0] = 100

```

```java

int aa[] = {100,200,300,400};
	
	int bb[] = new int[] {100,200,300};
	
	int cc[];
	
	cc = new int[] {100,200};
	
	int dd[]= new int[1];
	dd[0] = 100;

int num = 0;
	for (int i : aa) {
		System.out.printf("aa[%d] = %d\t",num,i);
		num++;
	}
	System.out.println("");  // foreach 사용하여 반복, num 변수 선언이 별도로 필요했다
	
	for (int i = 0; i < bb.length; i++) {
		System.out.printf("bb[%d] = %d \t",i, bb[i]); // 반복회수 별도 선언필요없이 i겂으로.
	}
	System.out.println("");
	for (int i = 0; i < cc.length; i++) {
		System.out.printf("cc[%d] = %d \t",i, cc[i]);
	}
	System.out.println("");
	for (int i = 0; i < dd.length; i++) {
		System.out.printf("dd[%d] = %d \t",i, dd[i]);
	}
	

```

##  2차원 배열

좌표 값처럼 행,열로 각각 값을 저장.

```java

// 학생들의 키, 체중 (한명만 만들게아님)

		int[][] stud = { { 180, 80 }, { 170, 70 }, { 160, 60 }, };  //3행(0~2) 2열(0~1)

		// 첫번째 학생의 키
		System.out.println(stud[0][0]); // 0,0 의값

		// 세번째 학생의 체중
		System.out.println(stud[2][1]); //2,1의 값

		
		// 두번째 학생의 키
		System.out.println(stud[1][0]); // 1,0의 값

```

**변수 먼저 선언하고 각 좌표값에 for문으로 값 넣기**

```java

int[][] ar = new int[3][4];  // 3행(0~2)4열(0~3)을 생성
	int num = 1;
	// 값을 세팅
	// 이중 for 문
for (int i = 0; i < 3; i++) {
	for (int j = 0; j < 4; j++) {
		 // 값 대입
		//ar[i][j] = ++num++;; 
		// 전위 후위 연산자 : 변수 끝에서 잘라서 연산자있으면 먼저더하고 아니면 나중에더한다
		
		
		ar[i][j] =num;  //0,0 부터 0,1 0,2 순으로 순차적으로 숫자를 대입한다.
				num++;
				System.out.print(ar[i][j]+"\t" );
	}
	System.out.println("");
}
```

***

**3차원 배열**  
면,행,열로 이루어진 배열.   
java에서는 많이 사용되지 않는다고한다.


```java

int[][][] aa = {
	{
	
	{1,2,3},
	{4,5,6},
	{7,8,9}
	},	
	{
		
	{10,11,12},
	{13,14,15},
	{16,17,18}
	}
	}; // 2면 3행 3열(2x3x3) 총 18개 값이 입력가능한 array.
	
	System.out.println(aa[0][2][2]); // 9출력
	System.out.println(aa[1][1][0]); // 13출력
	
	
	}
```

