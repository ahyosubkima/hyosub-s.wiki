# 기본 생성자와 생성자 와 메소드 오버로딩

main에서 person 생성

```java
Person p1 = new Person();
```

person class에서 기본생성자로 Person(){}을 만들지 않았지만 자동으로 만들어줌.

즉, public Person(){}이 보이지 않아도 존재하고 있는것.


***

**메소드 오버로딩**: 같은 이름의 메소드를 만드는 것
매개변수의 갯수, 매개타입이 다르면 같은 이름의 메소드를 만들 수 있다.

```java
//Person class에 name, gender 속성선언
public class Person {

	String name;
	String gender;
```

우클릭 후 source-> generate constructer using fields를 선택하면 자동생성.

```java
public Person(String name, String gender) {
		super();
		this.name = name;
		this.gender = gender;
                // 여기까지 자동생성된다.

		System.out.println("응애"); 
	}

```

위와 같이 메소드를 만들고 main에서 아래와 같이 사용가능하다.

```java
//새로운 사람이 태어날 때 "응애" 출력
		
	Person p2 = new Person("건우", "남");

```

# 메소드 오버로딩 

정수 몇 개를 넣든 다 더해주는 메소드 만들기.



```java

public static void add_free(int...a) { //가변인수 ,배열
	//	System.out.println(a); //번지수 나옴
		
		int hab= 0;
		for (int i = 0; i < a.length; i++) {
			hab += a[i]; //배열이라 배열인덱스형식으로 적어줘야 값이들어감
		}
		System.out.println("총합"+hab);
	}

```

