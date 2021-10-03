# 싱글톤객체

싱글톤객체는 단일 객체만 존재해야하는 경우에 사용.

기본생성자, 오버로딩 생성자 private로 잠그고 상수(static final)로 해당 클래스에 객체를 만듦.


메인
```java


public class SPMain {
	public static void main(String[] args) {

			// 싱글톤객체는 단일객체만 존재해야하는 경우에 사용
		// 기본생성자 오버로딩생성자 private로 잠그고 상수로 객체만듦

		System.out.println("--------------------");

		// 아이언맨: 이름, 나이 -> 정보출력

		Ironman i1 = Ironman.getIronman();
		i1.info();
		System.out.println(i1);
		Ironman i2 = Ironman.getIronman();
		i2.info();
		System.out.println(i2); // 변수명 다르게해서 객체 생성해도 syso찍어보면 같은 참조번지수가 나온다.

	}
}

```


아이언맨 클래스
```java


public class Ironman {
	private String name;
	private int age;

	public static final Ironman IRONMAN = new Ironman("아이언맨", 20); // 상수로객체생성

	private Ironman() {

	}

	private Ironman(String name, int age) { //생성자,오버로딩 생성자 private로 잠금
		super();
		this.name = name;
		this.age = age;
	}

//
//
//
//
	public static Ironman getIronman() {
		return IRONMAN;
	}

//
//	public String getName() {
//		return name;
//	}
//
//	public void setName(String name) {
//		this.name = name;
//	}
//
//	public int getAge() {
//		return age;
//	}
//
//	public void setAge(int age) {
//		this.age = age;
//	}
//
	public void info() {
		System.out.println(name);
		System.out.println(age);
	}
//	

}

```

