# 메인구성

```java

public class BMIMain {
public static void main(String[] args) {
	
	// 객체지향 설계
	
	// 현실을반영
	
	//의사
	Doctor d = new Doctor();
	
	// 손님
	Guest g = new Guest();
	Guest b = new Guest();
	
	d.act1(g); //닥터 클래스의 act1메소드를 실행
	d.act1(b);
}
}

```

## 닥터 클래스
```java

public class Doctor {

	public void act1(Guest g) { //g는 변수로 b객체를 만들어 실행하면 b로 받는다.
		// 손님한테 정보 물어보기
		// 검사할려면 손님 정보 필요
		g.act2(); //게스트 클래스의 act2매소드를 실행
		act3(g); // bmi 수치구하기
		act4(g); // 판정 및안내
	}

	public void act3(Guest g) {
		// bmi
		if (g.height > 3) {
			g.height /= 100;
		}

		g.bmi = (g.weight / (g.height * g.height));

	}

	public void act4(Guest g) {
		String grade = "";

		if (g.bmi >= 30) {
			grade = "비만";
		} else if (g.bmi >= 25) {
			grade = "과체중";
		} else if (g.bmi >= 20) {
			grade = "정상";
		} else {
			grade = "저체중";
		}
		System.out.printf("BMI : %.2f\n", g.bmi);
		System.out.println(g.name + "님 " + "당신은," + grade + "입니다");

	}

}
```

### 게스트

```java
import java.util.Scanner;

public class Guest {
		String name;
		double height;
		double weight;
		Scanner mouth;
		
		double bmi; //필요한 속성 설정
	
	public void act2() {
		mouth = new Scanner(System.in);
		
		System.out.println("이름 : ");
		name = mouth.next();
		System.out.println("키 : ");
		height = mouth.nextDouble();
		System.out.println("체중 : ");
		weight = mouth.nextDouble();
		
	}

```

