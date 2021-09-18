# static

static으로 필드 혹은 메소드를 생성하게 되면 heap과 stack영역보다 앞선 static 영역에 저장되게된다.

객체생성 이전에 이미 저장되어 있는 내용이므로

main 에서 사용할때 클래스.변수명으로 바로 사용이 가능하다.

```java

class Car10{
	String color;
	int speed;
	static int count =0;
	static String Car_Type= "승용차";
	
	public Car10() {
		count++;
	}
	
}
public class EX01_10 {
	public static void main(String[] args) {
		
		Car10 myCar1 = new Car10();
		System.out.println(myCar1);
		System.out.println("현재까지 생성된 차"+myCar1.count);

		Car10 myCar2 = new Car10();
		System.out.println(myCar2);
		System.out.println("현재까지 생성된 차"+myCar2.count);
		
		Car10 myCar3 = new Car10();
		System.out.println(myCar3);
		System.out.println("현재까지 생성된 차"+myCar3.count);
		
		System.out.println(myCar1.count);
		//3이 나오는 이유 = static이기 떄문. myCar생성할때 count를 1증가시키는데 count는 stack 영역에 저장되어 있기 때문에 3이 출력딘다.
		
		//즉 뭘넣어도 static에 저장된 공유자원 값을 불러오기 때문에 클래스.으로 불러 와도 똑같은것
		
			System.out.println(Car10.count);
		System.out.println(Car10.Car_Type);
		
		
		
}
}
```

# static, static final, final의 차이


static	객체마다 가질 필요가 없는 **공용**으로 사용하는 필드 혹은 인스턴스 필드를 포함하지 않는 메소드


-final	한 번 값이 정해지고 나면 값을 바꿀 수 없는 필드

예시
```java
public class Shop{

  final int closeTime = 21; // 닫는 시간은 21시 고정
  final int openTime; // 오픈시간은 몇 시든 객체별로 자유로우나 한 번 정하면 바꿀 수 없음.

  public Shop(int openTime){
    this.openTime = openTime;
  }
}
```


-static final	모든 영역에서 고정된 값으로 사용하는 **상수**

**상수는 상수명 설정시 전부 대문자로 쓰는 것이 원칙**
```java
public class Goods {

	private String name;
	private int price;
	private static final String MAKER = "애플";

```
