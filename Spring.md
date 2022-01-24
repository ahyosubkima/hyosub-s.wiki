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
