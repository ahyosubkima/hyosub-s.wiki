# 컬렉션 프레임워크란

다수의 데이터를 쉽고 효과적으로 처리할 수 있는 **표준화된 방법**을 제공하는 **클래스의 집합**.
데이터를 저장하는 자료구조와 데이터를 처리하는 알고리즘을 구조화하여 클래스로 구현해 놓은것.

이러한 컬렉션 프레임 워크는 자비의 interface를 사용하연 구현된다.

## 프레임 워크와 라이브러리 차이

라이브러리: 내가 필요할 때 내가 가져와서 쓰는 것


프레임워크: 프레임워크가 필요한 양식을 제시하면 내가 그 **룰**에 맞추어 작성하는 것.


***
![](https://user-images.githubusercontent.com/90039038/135751785-bb127901-7bab-46dc-af8c-dc432e431bdb.png)

출처: https://juyoung-1008.tistory.com/45


***
ArrayList

```java
import java.util.ArrayList;
import java.util.Iterator;

public class CMain2 {
	public static void main(String[] args) {

		// List 계열 : 가변 사이즈 배열 - 가장 많이 사용
		ArrayList al = new ArrayList();

		al.add(1);
		al.add(2);
		al.add(33.1);
		al.add("보"); // 자료형섞어쓰는것도 가능하나 잘안씀

		System.out.println(al.size());
		System.out.println("-----------");

		// <클래스명> : generic -> 데이터 타입을 강제.

		ArrayList<String> al2 = new ArrayList<String>();
		al2.add("ㅎㅎㅎ");
		al2.add("ccc");
		al2.add("ㅍㅍ");

		System.out.println(al2.size());
		System.out.println(al2.get(2));

		for (String s : al2) { //foreach al2배열수만큼반복
			System.out.println(s);
		}

		System.out.println("------------");

		al2.add("ㅅㅅ"); // 언제든지 추가
		al2.add(0, "gg");// 위치지정가능
		al2.set(1, "ㄱㅅ"); // 데이터 값 변경 가능
		al2.remove(0); // 데이터값 삭제 가능

		for (int i = 0; i < al2.size(); i++) {
			System.out.println(al2.get(i));
		}

		// al3 만들어서 10. 20을 넣고 다 출력
		// 잘 안쓰는 형태x

		ArrayList<Integer> al3 = new ArrayList<Integer>(); // 정수의 참조타입

		al3.add(10);
		al3.add(20);

		for (Integer ii : al3) {
			System.out.println(ii);
		}

	}
}
```

## ArrayList 활용

```java
import java.util.ArrayList;
import java.util.Comparator;

public class CMain3 {
	public static void main(String[] args) {

		ArrayList<String> al = new ArrayList<String>();

		al.add("asd");

		ArrayList<Student> students = new ArrayList<Student>(); //generic student클래스

		Student s1 = new Student("효섭", 20, 80, 70, 50);
		students.add(s1);

		students.add(new Student("병관", 30, 50, 60, 90));
		students.add(new Student("하늬", 23, 10, 10, 10));
		students.add(new Student("제현", 33, 50, 60, 90));
		students.add(new Student("유진", 24, 70, 60, 90));
		students.add(new Student("재식", 21, 100, 100, 100));
		students.add(new Student("태림", 40, 89, 60, 90));

		// 학생 수

		System.out.println(students.size());

		// 두번째 학생의 국어점수
		System.out.println(students.get(1).getKr());// students어레이리스트 1번인덱스의 국어성적

		// 세번쨰 학생의 이름
		System.out.println(students.get(2).getName());

		// 일곱번째 학생의 일본어 점수
		System.out.println(students.get(6).getJp());

		// 다섯번재 학생의 이름과 나이
		System.out.println(students.get(4).getName() + "," + students.get(4).getAge());

		// 여섯번째 학생의 영어,국어,일어 평균점수
		int result = 0;
		result = (students.get(5).getEng() + students.get(5).getKr() + students.get(5).getJp()) / 3;

		System.out.println(result);

		// 이름 가나다 순 정렬

		Comparator<Student> c = new Comparator<Student>() {

			@Override
			public int compare(Student o1, Student o2) {
				String o1Name = o1.getName();
				String o2Name = o2.getName();

				return o1Name.compareTo(o2Name);
			}
		};

		students.sort(c);

		for (Student s : students) {
			s.info();
			System.out.println("-----");
		}

		System.out.println("----------------------");
		// 나이순 정렬

		// 기본형 int 를 참조형 integer로 바꿔야 메소드 사용가능
		Comparator<Student> d = new Comparator<Student>() {

			@Override
			public int compare(Student o1, Student o2) {
				Integer o1Age = o1.getAge();
				Integer o2Age = o2.getAge();

				return o1Age.compareTo(o2Age);

			}
		};

		students.sort(d);
		// students.sort(d.reversed()); // 역순 정렬
		for (Student s : students) {
			s.info();
			System.out.println("---------------");
		}

		System.out.println("++++++++++++++++++++++++++++");

		// 종합 성적순

		Comparator<Student> e = new Comparator<Student>() {

			@Override
			public int compare(Student o1, Student o2) {
				Double o1Avg = (o1.getEng() + o1.getKr() + o1.getJp()) / 3.0;
				Double o2Avg = (o2.getEng() + o2.getKr() + o2.getJp()) / 3.0;

				return o1Avg.compareTo(o2Avg);
			}
		};

		students.sort(e);

		for (Student s : students) {
			s.info();
			System.out.println("----------------");

		}

		System.out.println("======1등, 꼴등=========");

		// 1등 학생의 전체 정보 출력
		students.get(students.size() - 1).info();
		System.out.println("----------------");

		// 꼴등 학생 전체 정보 출력
		students.get(0).info();
		System.out.println("----------------");

	}
}
```

## HashSet

가변사이즈, 중복 자동 제거, 순서랜덤배치

```java

import java.util.ArrayList;
import java.util.HashSet;
import java.util.Random;

public class CMain4 {
	public static void main(String[] args) {

		// Set 계열 가변사이즈, 중복자동제거, 순서랜덤배치 -- 잘 안씀

		HashSet<Integer> hs = new HashSet<Integer>();
		hs.add(10);
		hs.add(20);
		hs.add(30);
		hs.add(10);
		hs.add(20);
		hs.add(30);

		// 사용하려면 Set -> List로 바꿔서 사용

		ArrayList<Integer> al = new ArrayList<Integer>(hs);

		System.out.println(hs.size());// 중복 제거되어3개
		for (Integer i : hs) {
			System.out.println(i);
		}
		System.out.println("----------");
		System.out.println(al.get(0));

		HashSet<Student> students = new HashSet<Student>();

		students.add(new Student("민우", 20, 10, 10, 10));
		students.add(new Student("솔리", 30, 20, 20, 20));
		students.add(new Student("솔리", 30, 20, 20, 20));

		// 데이터만 같지 둘은 전혀 다른 사람이므로 3이나와야함

		System.out.println(students.size());

		Student s = new Student("헤수", 20, 30, 50, 80);

		students.add(s);
		students.add(s);
		students.add(s);

		// 객체 s를 세번 넣은 것 (중복)

		System.out.println(students.size() + "-------------");

		// 로또

		Random r = new Random();
		//System.out.println(r.nextInt(10) + 1);
		HashSet<Integer> lotto = new HashSet<Integer>();

		while (true) {
			lotto.add(r.nextInt(45) + 1);

			if (lotto.size() == 6) {

				break;
			}

		}
		System.out.println("------");
		// 위에꺼 바꿔서 사용
		ArrayList<Integer> lotto2 = new ArrayList<Integer>(lotto);
		for (Integer i : lotto2) {
			System.out.println(i);
		}
	}
}
```


## HashMap

가변사이즈, 순서시스템 x , 키,값 으로 이루어져 이씀

```java
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Scanner;
import java.util.Set;

public class CMain5 {
	public static void main(String[] args) {

		// Map 계열 : 가변사이즈, 순서시스템x, 키-값 쌍으로이루어짐

		HashMap<String, Integer> hm = new HashMap<String, Integer>();

		hm.put("탄수화물", 50);
		hm.put("단백질", 500);
		hm.put("지방", 5000);

		System.out.println(hm.get("단백질"));
		System.out.println("----------");

		// 찾을 학생이름 하나 쓰면 내용 볼 수 있게

		// 학생을 뭘로 찾느냐를 따져보기

		// 학생을 번호로 찾으면 ArrayList 가 적절

		// 지금처럼 이름으로 찾겠다면 HashMap이 적절

		// 주력은 ArrayList인데 지금처럼 특수한 목적일때 Map

		HashMap<String, Student> students = new HashMap<String, Student>();

		students.put("준석", new Student("준석", 20, 10, 20, 30));
		students.put("지호", new Student("지호", 30, 30, 30, 30));

		System.out.println(students.get("준석").getAge());

		// 누구 찍는건 좋은데 누가 있는지좀 보여주기
		// 키 값만 뺴고 (누구있는지 볼라고)

		Set<String> sNames = students.keySet();

		ArrayList<String> sNames2 = new ArrayList<String>(sNames);

		for (String s : sNames2) {
			System.out.println(s);
		}

		Scanner k = new Scanner(System.in);
		System.out.println("누구");
		String name = k.next();

		System.out.println(students.get(name));// 입력한 사람의 객체 주소
		students.get(name).info();

	}
}
```
