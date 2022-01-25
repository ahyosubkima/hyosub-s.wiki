# Spring Framework

여러모로 찾아 봤지만 와닿는 설명이 없어서 나중에 추가 작성하기.

기본적으로 스프링 프레임워크를 사용하는이유는 유지/보수의 편의성 때문이다.

스프링은 IoC로 DI해주는 프레임워크!

DI???? (Dependecy Injection) - 의존성 주입
(객체만들고 속성값 세팅을 외부에서 주입)


IoC?? (Inversion of Control) - 제어의 역전

제어의 역전이란 일반적으로 프로그램(프로그래머) 이 파일을 제어하는데 느슨한 결합을 위해서 프레임워크가 객체 생성들을 수행한다는 방식.

그런 방식을 구현하기위한 방법이 DI라고 한다.




### 1. 인터페이스를 사용하지 않을경우

아이폰2, 갤럭시 2로 바꾸면 전 코드에 수정필요. 

```java

public static void main(String[] args) {
	
	
	//phone
	
	//1. 버전 출시 후 수정 원하면 싹 다 갈아야됨
	Iphone i = new Iphone();
	i.logo(); // iphone 출력
	
	Galaxy g = new Galaxy();
	
	g.logo(); //갤럭시 출력
```

### 2. 인터페이스를 사용할 경우

인터페이스(상위타입)에 하위타입객체를 넣어줌으로써 객체만 바꿔주면된다.

어쩃든 객체부분에 수정이 필요해서 다시 수정, 재배포과정이 필요한데 이를 위해서 스프링 프레임워크를 사용한다.

### 스프링 프레임 워크를 통해 객체를(xml)로 밖에 두게된다. (DI , IoC와 연결)

```java

Phone p = new Galaxy();
	p.logo();
	
	p = new Iphone();
	p.logo();
}

```

## 스프링사용

스프링을 사용하면 코드상의 변경없이 객체를 교체할 수 있다. (xml파일에서 수정)

```java

public class SIMain {
public static void main(String[] args) {
	
	DefaultListableBeanFactory dlbf = new DefaultListableBeanFactory(); //bean 객체를 만들기위한 공장
	XmlBeanDefinitionReader xbdr = new XmlBeanDefinitionReader(dlbf); // 공장을 돌리기위한 내용을 가져오기위한 reader객체
	xbdr.loadBeanDefinitions(new ClassPathResource("asd.xml")); // asd.xml에서 내용 load.
	
	//2. 다형성
	Phone p = dlbf.getBean("phone", Phone.class); // 2번재 패러미터에 클래스타입이 들어가야 되므로 .class


// .class 를 쓸수 있는이유 - 모든 클래스에는 클래스 속성 중 일부를 쿼리하고 클래스의 새 인스턴스를 만드는 등의 작업을 수행할 수 있는 개체가 있다. 
// <ClassName>.class는 해당 객체에 대한 참조를 얻는 방법입니다. 그리고 인터페이스는 단지 특별한 유형의 클래스

	p.logo();
	
	
	
}
}
```

xml파일 (Spring Bean Configuration File)

src/main/resources

```xml

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
<!--   -->

<bean id="phone" class="com.hs.springdi.Galaxy"></bean> // springdi. xx 부분을 변경하므로써 다른내용이 출력가능하다.

</beans>

```

xml파일의 class 부분만 다른내용으로 바꿔주면 메인의 코드는 한글자도 바꾸지않고 객체변경이 가능하다.( 유지/보수 편리)

## 스프링 연습2

bean.xml 사용하기

### 강아지만들기

```java

// 강아지
	
			//이름
			//나이
			// 정보출력
	
	//beans.xml에 만들어놓은 id가 d인 객체를 불러오기
	//최초로 부를때 생성됨
	Dog d = dlbf.getBean("d",Dog.class);
	Dog d2 = dlbf.getBean("d",Dog.class);
	
	System.out.println(d);
	System.out.println(d2); //d와 같은주소출력
	d.info();
```

comment에 써둔 것 처럼 java에서 요청이 있을 때 객체가 생성된다.


요미, 초코 객체 생성.

```java

	Dog d4 = dlbf.getBean("d3",Dog.class);
	d4.info();
	System.out.println("-----------");
	Dog d5 = dlbf.getBean("d4",Dog.class);
	d5.info();
```

bean에서 constructor 사용 시 패러미터 순서를 지켜 작성해야한다.
property는 setter에 해당되므로 순서상관없음.

```xml
<bean id="d3" class="com.hs.springdi.Dog"> <!-- 생성자는 순서지켜야함 -->
<constructor-arg value="초코"/>
<constructor-arg value="1"/>
</bean>
<bean id="d4" class="com.hs.springdi.Dog"> <!-- 세터는 순서상관없음 -->
<property name="age" value="1"></property>
<property name="name" value="요미"></property> 
</bean>
```


### 커피만들기

coffee클래스

list와 hashmap 속성을 가질 때 xml의 설정방법을 확인하자.

```java
public class Coffee {

	
	private ArrayList<String> jaeryo; //재료들 원두,물...
										//마끼아또 원두, 우유, 시럽
	
	private HashMap<String, Double> info;	//영양정보(탄, 단, 지)
	
	public Coffee() {
		// TODO Auto-generated constructor stub
	}

	public Coffee(ArrayList<String> jaeryo, HashMap<String, Double> info) {
		super();
		this.jaeryo = jaeryo;
		this.info = info;
	}

	public ArrayList<String> getJaeryo() {
		return jaeryo;
	}

	public void setJaeryo(ArrayList<String> jaeryo) {
		this.jaeryo = jaeryo;
	}

	public HashMap<String, Double> getInfo() {
		return info;
	}

	public void setInfo(HashMap<String, Double> info) {
		this.info = info;
	}
	
	public void printInfo() {
		for (String s : jaeryo) {
			
			System.out.println(s);
		}
		System.out.println("-----");
		
		System.out.println(info.get("탄"));
		System.out.println(info.get("단"));
		System.out.println(info.get("지"));
		
	}
}
```

beans

list는 생성자 안에 list 태그 -> value태그 사이에 값입력.

hashmap은 생성자태그 안에 맵태그 -(키,값 타입설정 필수) -> enrty에 키, 밸류값을 입력한다,

```xml

<bean id="c" class="com.hs.springdi.Coffee">
<constructor-arg>
<list>
<value>원두</value>
<value>우유</value>
<value>바닐라시럽</value>
</list>
</constructor-arg>

<constructor-arg>
<map key-type="java.lang.String" value-type="java.lang.Double">
	<entry key="탄" value="10"></entry>
	<entry key="단" value="20"></entry>
	<entry key="지" value="30"></entry>
</map>
</constructor-arg>
</bean>

```

### 고양이만들기

그런데 이제 고양이 주인 정보를 가진..

```java
//고양이
	
	Cat cat = dlbf.getBean("cat", Cat.class);
	
	cat.info(); // 주인정보 출력
```

Cat 클래스

```java

package com.hs.springdi;

public class Cat {

	private Human master; // human 클래스 master 속성
	
	public Cat() {
		// TODO Auto-generated constructor stub
	}

	public Cat(Human master) {
		super();
		this.master = master;
	}

	public Human getMaster() {
		return master;
	}

	public void setMaster(Human master) {
		this.master = master;
	}
	
	
	public void info() {
		master.info(); //human클래스 info실행
	}
	
}
```

xml파일

cat bean 생성자가 catMaster를 참조

catMasterbean은 human 객체를 만든다.

```xml
<bean id="cat" class="com.hs.springdi.Cat">
<constructor-arg ref="catMaster"></constructor-arg>
</bean>

<bean id="catMaster" class="com.hs.springdi.Human">
<constructor-arg value="고양이주인 xx"/>
<constructor-arg value="20"/>
<constructor-arg value="170"/>
<constructor-arg value="50"/>
</bean>
```



