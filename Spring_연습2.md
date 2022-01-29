# Spring 연습2

DefaultListableBeanFactory (dlbf)가 객체를 불러올때 딱 생성해주기때문에 더 좋은 방식이지만


Spring의 어떤 기능들에서는 AbstractApplicationContext (aac)방식을 '반드시' 써야만하는 경우가 꽤 있음

그래서 2가지방법 소개

##  AbstractApplicationContext

beans.xml에 등록된거 그냥 다 생성(안불러도 생성함)

```java

AbstractApplicationContext aac = new ClassPathXmlApplicationContext("beans.xml");
	
	//aac가 없어질때 등록된 객체들 메모리 정리하기
	
	aac.registerShutdownHook();

System.out.println("-------------------");
	
	Tumbler t1 = aac.getBean("tum",Tumbler.class);
	
	t1.info(); // 텀블러주인 aa 출력
	
	Tumbler2 t2 = aac.getBean("tum2",Tumbler2.class);
	
	t2.info(); // 고양이주인 xx 20 170 50 출력

```

xml파일

xml 태그의 추가 사용을 위해서는 최상위 beans에 주소 추가가 필요하다!

*Namespaces에서 추가할 수 있으나 전자정부프레임워크3.10이상 버전에서는 사용할수 없음

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:context="http://www.springframework.org/schema/context"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.1.xsd">
<!-- 위처럼 주소추가시 추가태그사용가능 -->

<bean id="catMaster" class="com.hs.springdi.Human">
<constructor-arg value="고양이주인 xx"/>
<constructor-arg value="20"/>
<constructor-arg value="170"/>
<constructor-arg value="50"/>
</bean>

<context:annotation-config></context:annotation-config> <!-- autowired사용을 위해 필요 -->

<bean id="tum" class="com.hs.springdi.Tumbler">
<!-- <constructor-arg ref="tumMaster"/> -->
</bean>

<bean id="tum2" class="com.hs.springdi.Tumbler2">
</bean>

<bean id="tumMaster" class="com.hs.springdi.Human2">
<property name="name" value="텀블러주인 aa"></property>

</bean>

```


Tumbler 클래스

## Autowired 

어노테이션을 달아주면 xml에서 Human2로 만들어진 객체를 찾아 자동으로 이어준다.



```java
public class Tumbler {
	@Autowired	//자동을만들고 연결해주는..(DI)
	private Human2 owner;
	
	public Tumbler() {
		// TODO Auto-generated constructor stub
	}

	public Tumbler(Human2 owner) {
		super();
		this.owner = owner;
	}

	public Human2 getOwner() {
		return owner;
	}

	public void setOwner(Human2 owner) {
		this.owner = owner;
	}
	
	public void info() {
		owner.info();
	}
```

Tumbler2 클래스

Human 클래스로 만들어진 bean이 xml파일에 다수 있기때문에 Qualifier 어노테이션으로 찾아주면 자동으로 이어준다.

```java

public class Tumbler2 {

	@Qualifier("catMaster")
	@Autowired
	private Human owner;
	
	public Tumbler2() {
		// TODO Auto-generated constructor stub
	}

	public Tumbler2(Human owner) {
		super();
		this.owner = owner;
	}

	public Human getOwner() {
		return owner;
	}

	public void setOwner(Human owner) {
		this.owner = owner;
	}
	
	public void info() {
		owner.info(); // 주인 이름,나이,키,채중 출력
	}
}
```

## Spring은 어노테이션을 어떻게 사용하고 있을까?

Spring에서 애플리케이션을 실행 시 @Service나, @Component가 붙은 클래스들을 스캔해서 IoC 컨테이너에 등록해주는 과정이 있습니다.


