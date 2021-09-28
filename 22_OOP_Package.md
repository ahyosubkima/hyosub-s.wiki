## 패키지명명 방법
* 소문자로 작성한다
* 회사이름이나 도메인 등으로 작성한다(유일하기 때문,중복방지)
```java
ex//

        //도메인.회사이름.플랫폼.프로그램이름

	//com.mz.android.testapp
```

## 접근제한자
public, private, protected, default

* 필드의 접근범위를 설정

	* public :아무데서나 접근가능
	* protected : 같은클래스o,같은패키지o, 하위클래스(상속관계)o
	* default : 같은패키지o
	* private : 같은 클래스 에서만

```java
import com.khs.product.Computer; // 타 패키지의 computer클래스를 가져옴

public class OPMain {
	public static void main(String[] args) {

		// 컴터: 이름, 가격

		Computer c = new Computer("수퍼컴", 1000000);

		c.cpu = "i7"; // public 이라 가능
		// c.ram = 200; // default는 같은패키지 안에서만 접근가능하므로 안됨
		// c.hdd = 500; //protected쓰려면 내가 어디서 사용하는지 잘봐야됨

	}
}

```
