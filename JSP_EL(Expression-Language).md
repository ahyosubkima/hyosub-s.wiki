# EL(Expression Language)란

한국어로는 '표현 언어'라고 할 수 있다. 표현 언어는 값을 스크립트로 사용하는 언어로서 JSP의 문법을 보완하는 역할을 한다. JSP에는 Java코드도 들어가지만 프론트엔드요소 (html 등)의 비중이 굉장히 높다.
그런데 JSP는 프론트엔드, 디자이너가 다루기에는 이질감이든다. 따라서 JSP를 효율적으로 프론트엔드 개발과 백엔드 개발로 나눠 쓸 수 있는 방법에 대해 고민하다가 Java보다 간결하고 직관적인 형태로 등장한 것이 EL이다.

출처:https://hijjang2.tistory.com/328

간단히 말해, 자바코드를 모르는 디자이너도 사용할 수 있게 자바코드 없이 활용 가능한 형태.

## 특징

- 연산자 사용 가능
```
${1+2} 
${5*5}
```

- Import 없어도 됨

- 값이 없으면 넘어감

## 사용법

### EL로 parameter읽기
```
${param.파라미터명}
```
### EL로 Attribute읽기
```
${Attribute 이름}
Attribute내 값 보기 ${Attribute이름, 멤버변수}
```
### 기본형[] or  ArrayList<기본형> 
```
 ${Attribute이름[인덱스번호]}
객체[] : ${Attribute이름{인덱스번호}.멤버변수}
```
## 예시

자바 계산클래스

```java
public class CalM {

	public static void calc(HttpServletRequest request) {
		try {
			request.setCharacterEncoding("utf-8");
		String name = request.getParameter("n");
		double mid = Double.parseDouble(request.getParameter("mid"));
		double fin = Double.parseDouble(request.getParameter("fin"));

		double avg = (mid + fin) / 2;

		String grade = "F";

		if (avg >= 90) {
			grade = "A";
		} else if (avg >= 80) {
			grade = "B";

		} else if (avg >= 70) {
			grade = "C";

		} else if (avg >= 60) {
			grade = "D";
		}

		String avg2 = String.format("%.2f", avg);
		
		Result r = new Result(avg2, grade, name, mid, fin);
		
		request.setAttribute("rr", r);
		
		/////////////////////////////////////////////
		
		request.setAttribute("a", "ㅋㄷ");
		request.setAttribute("b", "ㅎㅅㅎ");
		
		int[] ar = {3,6,9};
		request.setAttribute("c", ar);
		
		Result[] ar2 = new Result[2];
		ar2[0] = new Result("90", "A", "바보", 80, 70);
				ar2[1] = new Result("100", "A", "천재", 70, 60);
				
				request.setAttribute("d", ar2);
				
				ArrayList<Result> al = new ArrayList<Result>();
				
				al.add(new Result("50", "A", "김", 10, 20));
				al.add(new Result("60", "B", "나", 10, 20));
				al.add(new Result("70", "C", "박", 10, 20));
				
				request.setAttribute("e", al);
		
		
		} catch (Exception e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

}
```

JSP에서 EL로 받기

```html5

<!-- post로 날아온 index.html의 파라미터도 당연히 사용가능--!>
이름 : ${param.n}<br>
중간 : ${param.mid}<br>
기말 : ${param.fin}<br>
평균 : ${rr.avg2}<br>
등급 : ${rr.grade}<br>
<hr>

a : ${a}<br> ㅋㄷ 출력
b : ${b}<br> ㅎㅅㅎ 출력
c: ${c[1] }  6출력
<hr>
d1: ${d[0].name }<br> 바보 출력
d2: ${d[1].grade }  A 출력
<hr>
e1: ${e[0].name }<br> 김 출력
e2: ${e[1].name }<br> 나 출력
e3: ${e[2].name } 박 출력
```



