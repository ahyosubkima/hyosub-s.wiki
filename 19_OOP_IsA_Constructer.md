### 생성자 오버로딩

getter setter 없이 수퍼클래스의 private 속성에 접근하기
생성자는 상속이 되지않음.

하위 클래스의 오버로딩 생성자 생성후 파라미터를 받아주려면 수퍼클래스의 호출부분에도 파라미터를 넣어주어야 한다.

하위클래스에 추가적인 속성이 없을경우 필드를 사용한 생성자 만들기는 사용할 수 없기떄문에

source -> Create constructers from super class 를 이용해 생성자를 만들어야 한다.
(이걸로 만들면 수퍼클래스에 자동으로 파라미터값 입력)

```java

public class Car {
	private String model;
	private String num;

	public Car() {

	}

	public Car(String model, String num) {
		super();
		this.model = model;
		this.num = num;
	}

	void info() {
		System.out.println(model);
		System.out.println(num);
	}
}
```
Car클래스 상속
```java

public class SportCar extends Car {

	public SportCar() {

	}

	public SportCar(String model, String num) {
		super(model, num);
		// TODO Auto-generated constructor stub
	}

	@Override
	void info() {
		// TODO Auto-generated method stub
		super.info();
	}
}
```


## 수퍼클래스 메소드 재정의 연습

Car 클래스를 상위클래스로한 세단, 트럭클래스생성
Car클래스에 300이상은 못 만들게하면 앞으로 확장성에 제약이 있으므로 각 하위클래스에 if문으로 제약을 건다.

```java
class Car06 {
	int speed;

	void upSpeed(int speed) {

		this.speed += speed;
		System.out.println("현재속도(슈클)" + this.speed);
	}

}

class Sedan06 extends Car06 {

	@Override
	void upSpeed(int speed) {
		// TODO Auto-generated method stub
		super.upSpeed(speed);
		if (this.speed > 200) {
			this.speed = 200;
			System.out.println("현재속도(섭클) =>" + this.speed);
		}
	}

}

class Truck06 extends Car06 {

	@Override
	void upSpeed(int speed) {
		// TODO Auto-generated method stub
		super.upSpeed(speed);
		if (this.speed > 150) {
			this.speed = 150;
			System.out.println("현재속도(섭클) =>" + this.speed);
		}
	}

}

public class EX06 {
	public static void main(String[] args) {

		Truck06 truck1 = new Truck06();
		Sedan06 sedan1 = new Sedan06();

		truck1.upSpeed(200);
		sedan1.upSpeed(200);
	}
}
```

콘솔 출력내용

현재속도(슈클)200

현재속도(섭클) =>150

먼저 슈퍼클래스upspeed가 실행.-> if문으로 인하여 150으로 고정 되게 된다.
***



현재속도(슈클)200

세단은 최고속도 200이므로 슈퍼클래스만 호출.



***

final 메소드의 경우 상속은 되나 당연하게도 재정의는 되지 않는다.