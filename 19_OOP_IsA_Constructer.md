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

