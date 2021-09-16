# 객체 지향 프로그래밍


객체란? 이 세상에 존재하는 모든 것.
	/커피 1잔을 보면 빨대, 뚜껑, 홀더, 컵, 커피내용물 다 객체.
	나이,이름, 체중 등 속성(추상화되지않은개념)도 객체.
	
***
객체를 만들려면?    
클래스 생성이 선행되어야함
	
클래스 = 붕어빵 틀 붕어빵 틀로 강아지(객체, 인스턴스)를 찍어낸다(실체화)

예시> 동물클래스 생성 후, 객체 생성(속성: 나이, 종류) (기능: 움직입니다)

```java

class Animal{
	
	String kind;
	int age;
	
	void sigusa(){
		System.out.println(kind+"가 움직입니다");
	}
	
}
public class Practice01 {
public static void main(String[] args) {
	

	Animal dog = new Animal();
	dog.kind = "강아지";
	dog.age = 8;
	
	Animal cat = new Animal();
	cat.kind = "고양이";
	cat.age = 13;
	
	System.out.println(dog.kind+"는"+dog.age+"개월");		
	System.out.println(cat.kind+"는"+cat.age+"개월");		
	dog.sigusa();
	cat.sigusa();
	
	
	
	
}	
	
	
	
	
}

```
## class 와  public class 차이점


한 .java 파일에서 하나의 public class만 가질 수 있다.


public class는 다른 패키지에서 접근이 가능하다.


public class 와 .java파일은 이름이 일치해야한다.



***


***

### private

private로 변수를 선언하면 해당 class에서 밖에 값을 담을 수 없다.


이를 캡슐화라고 한다.


why? 말이안되는 숫자등을 못넣게 하기위해서


예시>
```java

class Animal2{
	
	private	String kind;
	private int age;
	
	void sigusa(){
		System.out.println(kind+"가 움직입니다");
		
		
	}

	public String getKind() {
		return kind;
	}

	public void setKind(String kind) {
		this.kind = kind;
	}

	public int getAge() {
		return age;
	}

	public void setAge(int age) {
		if (age>100) {
		this.age = 99;
		}
		else {
			this.age = age;
			
		}
	}
	
}
public class Practice02 {
public static void main(String[] args) {
	//여기서 필드에 직접 접근하지 못하게 막기
	// 왜? 말이안되는 숫자등을 못넣게 하기위해서

	Animal2 dog = new Animal2();
	dog.setKind("강아지");
	dog.setAge(8);
	
	Animal2 cat = new Animal2();
	cat.setKind("고양이");
	
	cat.setAge(13);
	
	
	System.out.println(dog.getKind()+"는"+dog.getAge()+"개월");		
	System.out.println(cat.getKind()+"는"+cat.getAge()+"개월");		
	dog.sigusa();
	cat.sigusa();
	
	
	
	
}	
}
```

예시 처럼 getter setter를 사용하여 우회하여 값을 넣고 리턴받을 수 있다.


