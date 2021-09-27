# 추상클래스

말그대로 추상적인 클래스.

class 앞에 abstract를 붙인다.

추상클래스는 객체(인스턴스)를 만들 수 없다.

```java
abstract class Car08 {
	int speed;
	String color;

	void upspeed(int speed) {
		this.speed = speed;
	}

}

class Sedan08 extends Car08 {

}

class Truck08 extends Car08 {

}

public class EX08 {
	public static void main(String[] args) {

		// Car08 car1 = new Car08(); //추상클래스로 인스턴스 만들 수 없다

		Sedan08 sedan1 = new Sedan08();
		System.out.println("승용차생성!");
		Truck08 truck1 = new Truck08();
		System.out.println("트럭생성!");

	}
}
```

또한 추상클래스는 추상메소드를 가질 수 있는데 추상메소드는 바디(중괄호)를 가질 수 없다.
추상메소드를 가지려면 반드시 추상클래스여야만하나 추상클래스는 일반 메소드를 가질 수 있다.

```java
abstract class Car09 {
	int speed;
	String color;

	void upspeed(int speed) {
		this.speed = speed;
	}

	abstract void work(); // 추상 메소드는 바디를 가질 수 없음.
							// 추상 메소드를 가질려면 반드시 추상 클래스여야만함.
}

class Sedan09 extends Car09 {
	@Override
	void work() {
		// TODO Auto-generated method stub

	}
}

class Truck09 extends Car09 {
	@Override
	void work() {
		// TODO Auto-generated method stub

	}
}

public class EX09 {
	public static void main(String[] args) {

		// Car08 car1 = new Car08(); //추상클래스로 인스턴스 만들 수 없다

		Sedan09 sedan1 = new Sedan09();
		System.out.println("승용차생성!");
		Truck09 truck1 = new Truck09();
		System.out.println("트럭생성!");

	}
}
```

추상메소드는 바디가 없기 때문에 상속받은 하위클래스에서 사용시 내용을 반드시 입력해줘야한다.