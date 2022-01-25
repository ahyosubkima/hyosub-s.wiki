# SpringMVC

스프링의 컨트롤러는 일반클래스에 @Controller 어노테이션을 붙이면 컨트롤러 인식한다.

일반메소드에 @RequestMapping 어노테이션을 통해 get,post요청을 할수있다.

서버실행은 jsp와 달리 프로젝트에서 실행해야함.

url형태는 ip주소(localhost)/top-level(패키지명 마지막부분)/ 이부분은 마음대로 설정가능


```java
@Controller		//Spring이 컨트롤러로 인식
public class HC {

	@RequestMapping(value="/")
	public String goIndex() {
		
		// forward로 항상 엔딩을 쳤었는데 이걸 짧게 잘 정리해놓음
		//메서드 반환 String
		
		return "index"; //index.jsp로 포워딩
	}
	
	@RequestMapping(value="index.go") // value는 기본주소/ (여기)에 들어감
	public String ggggggggggggggggggggg() { //함수명은 상관없음
		
		System.out.prinatln("index.go로 요청받음");
		
		return "index"; 
	}
	@RequestMapping(value="index.do")
	public String ddddddddd() {
		
		System.out.println("index.do로 요청받음");
		
		return "index"; 
	}
	
	//top-level/t		get요청하면 콘솔에 ttt를 출력
	@RequestMapping(value="t")
	public String dd() {
		
		System.out.println("ttt");
		
		return "index"; 
	}
	
	// top-level/a.a	get 요청하면 콘솔에 aaa 출력
	@RequestMapping(value="a.a")
	public void aa() {
		
		System.out.println("aaa");
		// return 없으면 404뜸
	}
	
	// top-level/b 콘솔에 bbb 출력하고 index페이지나오게
	@RequestMapping(value="b", method = RequestMethod.GET)
	public String bb() {
		
		System.out.println("bbb");
		
		return "index"; 
	}
}

```

## View에서 값받아오기

기존방법으로도 가져올 수 있긴하다.


1) jsp떄 하던 req
```java

//값 받기(방법이 여러개)
	
	//1) jsp떄 하던 req
	//		(형변환)
	
	@RequestMapping(value = "/calc.do", method = RequestMethod.GET)
	public String aaa(HttpServletRequest req) {
		
		int a = Integer.parseInt(req.getParameter("a"));
		int b = Integer.parseInt(req.getParameter("b"));
		System.out.println(a);
		System.out.println(b);
		System.out.println(a*b);
		return "input";
	}

```

2) Spring @RequestParam사용
```java
	
	//2) Spring
	@RequestMapping(value = "/calc.do", method = RequestMethod.GET)
	public String bbb(@RequestParam(value="a")int aaa,@RequestParam(value="b")int bbb) {
		
                 //자동으로 형태바꿔줌
		
		
		System.out.println(aaa);
		System.out.println(bbb);
		System.out.println(aaa*bbb);
		return "input";
	}

```


3) 스프링 스타일 (객체형태) - 최종형태

```java
	
	//3) 스프링 스타일 (객체형태) - 최종형태
	@RequestMapping(value = "/calc.do", method = RequestMethod.GET)
	public String bbb(Data d) {
		//데이터클래스 맴버변수와 view의 input name이 같아야지 됨
		
		
		System.out.println(d.getA()*d.getB());
		return "input";
	}

```
