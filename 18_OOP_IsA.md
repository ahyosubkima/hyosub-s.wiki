# 클래스 상속
부모클래스(수퍼클래스)를 상속받음으로서 부모클래스의 속성, 메소드를 물려받게 된다.

```java

public class IAMain {
public static void main(String[] args) {
	//사람 = 이름,나이 자기소개(정보출력
	
	Human h1 = new Human();
	
	Student s1 = new Student();
	
	s1.age = 20;
	s1.name = "건우";
	s1.jpScore = 200;
	s1.info();
	
			System.out.println("------------------------");
	// 선생 = 이름, 나이, 담당과목
			//mz, 27, java
	//자기소개 다 가능
	
	Teacher t1 = new Teacher();
	t1.name = "mz";
	t1.age = 27;
	t1.subject = "java";
	t1.info();
	
	
	
	
	
}
}
```

휴먼클래스

```java


public class Human {

	int age;
	String name;

	public Human() {

	}

	public Human(int age, String name) {
		super();
		this.age = age;
		this.name = name;

	}

	public void info() {
		System.out.println("이름" + name);
		System.out.println("나이" + age);
	}

}
```
학생클래스
override의 경우 완전히 똑같이 써야 된다.

```java

public class Student extends Human {
	// Human에 있는 거 다 물려받아서 사용

	// 이름, 나이, 일어점수
	int jpScore;

	// 물려받은 메소드가 기능이 부족(jp스코어를 못출력함)
	// info() 메소드를 재정의 : 오버라이딩
	// 자기소개

	@Override
	public void info() {
		// TODO Auto-generated method stub
		super.info(); //슈퍼클래스의 인포메소드 실행
		System.out.println("일본어 점수 :" + jpScore);
	}

}
```

private는 상속되지 않는다.
접근하고자 할떄는 setter를 만들어 setter를 상속시켜서 우회적으로 접근해야한다.
```java

class Car04 {
	private String color;
	int speed;

}

class Sedan04 extends Car04 {

	void setspeed(int speed) {
		this.speed = speed;
	}

	// void setColor(String color) {

	// } // private는 상속되지 않으므로 set불가
}

public class EX04 {
	public static void main(String[] args) {

		Sedan04 sedan1 = new Sedan04();
		sedan1.setspeed(100);
		System.out.println("세단 속도->" + sedan1.speed);

	}
}

```
### 하위클래스 생성자관련

하위클래스 생성자 생성시 super();를 생략하면 자동으로 슈퍼클래스의 기본생성자를 호출한다.

따라서 부모클래스에 기본생성자를 만들어 놓지 않았다면 에러가 발생한다.

생성자를 만들때 기본생성자를 만들어 두는편이 좋은이유.

필수인지 아닌지는 모르곘음.

```java

class Car03 {
	public Car03() {
		System.out.println("슈클 생성자(파라미터 없음)");
	}

	public Car03(String str) {
		System.out.println("슈클 생성자 ->" + str);
	}
}

class Sedan03 extends Car03 {
	public Sedan03(String str) {
		super(str); // 생략하면 자동으로 기본생성자 호출
		System.out.println("섭클생성자->" + str);
	}
}

public class EX03 {
	public static void main(String[] args) {

		Sedan03 sedan1 = new Sedan03("das");
	}
}

```

### 재귀함수

자기자신을 return 하는 것.

```java
import java.util.Random;

public class Box extends Random {

	@Override
	public int nextInt(int value) {
		// TODO Auto-generated method stub
		int temp = super.nextInt(value);
		if (temp % 2 == 0) {
			return temp;
		}
		return nextInt(value); // if 문 불충족(홀 수) 일시 다시 뽑음
	}
}
```
