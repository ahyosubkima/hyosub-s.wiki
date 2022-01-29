## 1. spring legacy project 생성

이하 순서상관 x

## 2. post 방식 한글 처리 - src/ web-inf/ web.xml 파일에 하기 내용추가.

```xml
<filter>
 
    <filter-name>encodingFilter</filter-name>
 
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
 
    <init-param> 
       <param-name>encoding</param-name> 
       
<param-value>UTF-8</param-value> 
    
</init-param> 
    <init-param> 
       
<param-name>forceEncoding</param-name> 
       
<param-value>true</param-value> 
    
</init-param> 

 </filter> 

 <filter-mapping> 
 
   <filter-name>encodingFilter</filter-name> 

    <url-pattern>/*</url-pattern>
 
 </filter-mapping>
```

## 3.jar 파일 (maven 에 라이브러리들 추가) - pom.xml

// 라이브러리 간단 설명

* MyBatis와 mybatis-spring과의 연동을 위해 필요한 라이브러리 목록은 아래와 같다.
   



**Spring-jdbc**

**Spring-tx(transaction)**

* 🔍 위 두 개의 라이브러리는 스프링에서 데이터베이스 처리와 트랜잭션 처리를 담당한다. 

(해당 라이블리들은 MyBatis와 무관해보이나, 추가하지 않은 경우에 에러를 발생시킬 수 있다.)

   


* Apache 재단의 Connection Pool 기능을 위한 라이브러리

   

**commons-dbcp**

**commons-pool**


   

* MyBatis와 스프링 연동을 위한 관련 라이브러리

**mybatis**

**mybatis-spring**


* Spring-orm은 주석처리해도 구동가능한것 확인.

이유는 mybatis는 orm이아닌 sqlmapper이기 떄문일 것으로 추정..?? 

## ORM( object relational mapping) 이란??

ORM은 데이터베이스 객체를 자바 객체로 매핑함으로써 객체 간의 관계를 바탕으로 SQL을 자동으로 생성해주지만 SQL Mapper는 SQL을 명시해줘야 한다.


https://gmlwjd9405.github.io/2018/12/25/difference-jdbc-jpa-mybatis.html --참고필수

```xml


<!--Spring 환경에서 ORMFramework사용 가능하게 -->
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-orm</artifactId>
	<version>${org.springframework-version}</version>
</dependency>

<!-- Transaction : DB서버로 명령어 전송해서 실행, 결과 받고..
 Spring환경에서 Transaction할 수 있게 -->
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-tx</artifactId>
	<version>${org.springframework-version}</version>
</dependency>


<!-- Spring환경에서 ConnectionPool 사용 가능하게 -->
<dependency>
	<groupId>org.apache.commons</groupId>
	<artifactId>commons-dbcp2</artifactId>
	<version>2.5.0</version>
</dependency>

<!-- Spring환경에서 DB와 연결 할 수 있게 -->
<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-jdbc</artifactId>
	<version>${org.springframework-version}</version>
</dependency>
<dependency>
	<groupId>org.mybatis</groupId>
	<artifactId>mybatis</artifactId>
	<version>3.5.4</version>
</dependency>

<!-- Spring환경에서 MyBatis쓸 수 있게 -->
<dependency>
	<groupId>org.mybatis</groupId>
	<artifactId>mybatis-spring</artifactId>
	<version>1.3.2</version>
</dependency>
  <dependency>
    <groupId>com.oracle.ojdbc</groupId>
    <artifactId>ojdbc8</artifactId>
    <version>19.3.0.0</version>
</dependency>
<dependency>
	<groupId>com.jfinal</groupId>
	<artifactId>cos</artifactId>
	<version>26Dec2008</version>
</dependency>





<!-- -->
<!-- https://mvnrepository.com/artifact/javax.xml.bind/jaxb-api -->
<dependency>
    <groupId>javax.xml.bind</groupId>
    <artifactId>jaxb-api</artifactId>
    <version>2.3.1</version>
</dependency>
<dependency>
	 <groupId>com.sun.xml.bind</groupId>
	 <artifactId>jaxb-core</artifactId>
	 <version>2.3.0.1</version> </dependency>

<dependency> 
 <groupId>com.sun.xml.bind</groupId>
 <artifactId>jaxb-impl</artifactId>
 <version>2.3.1</version> </dependency>
<!-- https://mvnrepository.com/artifact/org.codehaus.jackson/jackson-mapper-asl -->
<dependency>
    <groupId>org.codehaus.jackson</groupId>
    <artifactId>jackson-mapper-asl</artifactId>
    <version>1.9.13</version>
</dependency>

```

## 4. db Spring + mybtis

- 안에있는 servlet-context.xml 설정

src/main/webapp/WEB-INF/spring/appServlet/servlet-context.xml 수정 (전체복사 붙여넣기)



* https://thiago6.tistory.com/70 --servlet-context.xml, root-context.xml, web.xml 차이점 알기

위 블로그를 참고했을 때 root context에 해야될것 같지만 일단은 배운대로할 것.

* []<-- 부분에 패키지명,파일명, db아이디 등 잘 바꿔서 넣기

* classpath : src/main/resources 에 만들기

* mapper.xml과 인터페이스 이름 동일하게 할것! (인터페이스는 java파일이므로 첫글자 대문자인 것만 다르게)

* mapper.xml의 namespace에 인터페이스명 입력시 반드시 풀패키지 경로를 써줘야한다.

```xml

<?xml version="1.0" encoding="UTF-8"?>
<beans:beans xmlns="http://www.springframework.org/schema/mvc"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:beans="http://www.springframework.org/schema/beans"
	xmlns:context="http://www.springframework.org/schema/context" xmlns:tx="http://www.springframework.org/schema/tx"
	xmlns:jdbc="http://www.springframework.org/schema/jdbc" xmlns:jee="http://www.springframework.org/schema/jee"
	xmlns:aop="http://www.springframework.org/schema/aop"
	xsi:schemaLocation="http://www.springframework.org/schema/jee http://www.springframework.org/schema/jee/spring-jee-3.1.xsd
		http://www.springframework.org/schema/jdbc http://www.springframework.org/schema/jdbc/spring-jdbc-3.0.xsd
		http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.1.xsd
		http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd
		http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
		http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-3.0.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">

	<annotation-driven />
	<context:annotation-config />
	<tx:annotation-driven />
	<resources mapping="/resources/**" location="/resources/" />

	<beans:bean
		class="org.springframework.web.servlet.view.InternalResourceViewResolver">
		<beans:property name="prefix" value="/WEB-INF/views/" />
		<beans:property name="suffix" value=".jsp" />
	</beans:bean>

	<context:component-scan base-package="[패키지명]" />

	<beans:bean id="dataSource" class="org.apache.commons.dbcp2.BasicDataSource">
		<beans:property name="driverClassName" value="oracle.jdbc.driver.OracleDriver" />
		<beans:property name="url"
			value="jdbc:oracle:thin:@[IP]:[port]:[sid]" />
		<beans:property name="username" value="[username]" />
		<beans:property name="password" value="[password]" />
	</beans:bean>

	<beans:bean id="transactionManager"
		class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
		<beans:property name="dataSource" ref="dataSource" />
	</beans:bean>

	<beans:bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
		<beans:property name="dataSource" ref="dataSource" />
		<beans:property name="typeAliasesPackage" value="[패키지명]" />
		<beans:property name="mapperLocations">
			<beans:list>
				<beans:value>classpath:[mapper.xml파일명]</beans:value>
			</beans:list>
		</beans:property>
	</beans:bean>

	<beans:bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate">
		<beans:constructor-arg name="sqlSessionFactory"
			ref="sqlSessionFactory" />
	</beans:bean>

</beans:beans>

```