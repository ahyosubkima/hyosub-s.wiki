# 인터페이스란?
매개체.

컴퓨터-사람이면 키보드,마우스와 같은 것.
장치와 장치 장치와 사람을 이어주는 느낌.

## 다형성(Polymorphim)
다형성이란 여러객체에 동일한 명령을 내렸을 때 서로 다르게 반응하는 현상.

ex)동물 인터페이스 혹은 수퍼클래스에 '짖다' 라는 추상메소드를 가진다고 했을때
개 와 고양이 클래스는 각각 '짖다'에 대해 '멍멍' '야옹'으로 반응할 수 있다.


***
* 인터페이스에는 기본적으로 추상메소드.(abstract생략가능)
* default 메소드에는 바디를 쓸 수 있다.

```java
interface Coffee3 {

	abstract void name();

	void price(); //abstract 생략가능

	default void hotOrIced() { // default 메소드에서는 바디구현가능

	};
}

```

interface는 implements로 상속가능

```java
class Espresso3 implements Coffee3 {

	@Override
	public void name() {
		// TODO Auto-generated method stub
		System.out.println("에스프레소");
	}
```

### 다형성예시(클래스 생략메인만)

```java
public class OIMain3 {
	public static void main(String[] args) {

		// 콘솔에 안내

		// 주문 하시겠어요?
		// 1. 에스프레소 2. 카페라테 3. 바닐라라테 4.프라푸치노
		// 5. 돈이없어요->(그럼가세요 break;)
		// 그 외번호 -> 메뉴판에 없네요

		// 2,3 번 선택시0> hot or iced 물어보기
		// 나머지 메뉴 선택시 메뉴명, 가격 출력해주기

		// scanner,반복문,if

		while (true) {
			System.out.println("주문하시겠어요?");
			System.out.println("1. 에스프레소 2. 카페라테 3. 바닐라라테 4.프라푸치노 5. 돈이없어요");

			Scanner k = new Scanner(System.in);
			int num = k.nextInt();
			Coffee3 coffee = null;  //coffee 인터페이스만듦
			if (num == 1) {
				coffee = new Espresso3(); 
//인터페이스 자체는 생성자를 가질 수 없지만coffee3인터페이스를 상속받은 클래스의 생성자는 coffee 인터페이스에 담을 수 있다.
				// continue;
			} else if (num == 2) {
				coffee = new Cafelatte3();
			} else if (num == 3) {
				coffee = new Vanilalatte3();
			} else if (num == 4) {
				coffee = new Frappuccino3();
			} else if (num == 5) {
				System.out.println("그럼 가세요");
				break;
			} else {
				System.out.println("메뉴판에 없네요");
				continue;
			}
			coffee.name();
			if (num == 2 || num == 3) {
				coffee.hotOrIced();
			}
			coffee.price();
		}
```
coffee.name(), coffee.price()같은 형태이지만 다른값을 출력(다형성)

요약하자면
* 인터페이스 자체는 생성자를 가질 수 없다.
* 인터페이스를 상속한 클래스의 생성자는 인터페이스에 담을 수 있다.
* 인터페이스에 담아 통일 시키므로서 추후 확장성이 확보된다.

## 인터페이스 다중상속

인터페이스는 다중상속이 가능하다

```java

interface Car11 {
	// String CAR_TYPE = "승용차";// 인터페이스에서는 속성은 상수밖에 쓸수가없다.

	void work();

	// 추상클래스 일반속성ㅇ 상수 ㅇ 일반메소드 ㅇ 추상메소드 ㅇ
	// 인터페이스 x o x o
	// 객체 생성 안됨

	// 자바는 기본적으로 다중상속x. 인터페이스를 이용하면 다중상속가능
}

interface Cannon {
	void fire();
}

interface MachineGun {
	void shoot();
}

class Tank implements Car11, Cannon, MachineGun {

	@Override
	public void work() {
		System.out.println("탱크가 굴러갑니다");
	}

	@Override
	public void fire() {
		System.out.println("대포발사");
	}

	@Override
	public void shoot() {
		System.out.println("기관총발사");
	}
}

public class EX11 {
	public static void main(String[] args) {

		Tank tank1 = new Tank();

		tank1.fire();
		tank1.shoot();
		tank1.work();

	}
}
```
### 추상클래스 인터페이스 차이

 추상클래스 일반속성ㅇ 상수 ㅇ 일반메소드 ㅇ 추상메소드 ㅇ

 인터페이스 일반속성x  상수 ㅇ 일반메소드x(default가능)  추상메소드 ㅇ