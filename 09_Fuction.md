# 함수

Method.
관련있는 작업을 한데 묶어 정의하고, 필요할 때 불러쓴다.

함수 정의


public static void or 자료형태 (매개변수) { 내용 }


 1) 함수의 인자(argument), 매개변수(parameter):함수 수행에 필요한 것들
   	public static void 함수명(자료형 변수명, 자료형 변수명,..(parameter)){
   		내용
   		}
   		
   //호출할 때
   2) 함수명(2);		// 여기서 숫자 2가 인자(argument) : 실제 그값


예시))

```java
public static void pushUp(int cnt) {
		System.out.println("엎드려");
		System.out.println("--------------");
		
		
		for (int i = 0; i < cnt; i++) {
			System.out.println("팔 굽혀");
			System.out.println("팔 펴");

public static void main(String[] args) {
	pushUp(5);// 여기 쓴 숫자 5가 인자(argument)

// main 메소드 밖에서 메소드 생성 후 위와같이 불러와서 사용할 수 있다.

```
### return

함수(메소드) 내에서 동작하고 얻은 결과를 반환해준다.

return 값은 메소드 자료형과 동일 해야한다.


예시)

```java

// 숫자 2개를 넣으면 더 큰 숫자를 구해주는 함수
	public static int getBigger(int a, int b) {
//		if (a<b) {
//			return b;
//		}
//		
//			return a; // return 특징 때문에 else가 필여없음 *return만나면 method끝남.
			return (a<b) ? b: a;

```


