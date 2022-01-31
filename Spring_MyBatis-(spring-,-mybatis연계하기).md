spring 기본세팅을  참조하여

web.xml, pom.xml, servlet-context.xml, mapper, interface파일 세팅을 완료한다.

## 전체메뉴조회하기

1. view 생성

view 에서 태그주소는 기능과 관련있는 이름으로 만든다.

```jsp



<h1><a href="menu.show"> 전체 메뉴 조회</a></h1>

```

2. 홈컨트롤러 설정

2-1) 함수호출(비즈니스로직처리)를 위한 객체 필요.

HomeController
```java
@Autowired  //autowired로 자동연결
	private MDAO mDAO;
```

2-2) view에서 menu.show로 설정했으므로 @requestmapping에 동일한 name으로 value를 설정해준다.

```java

@RequestMapping(value = "/menu.show", method = RequestMethod.GET)
	public String getAllMenu(HttpServletRequest req) {
		//모델
			//select
		mDAO.getAllMenu(req);
		
		//그래서 가고싶은 최종목적지
		return "select";
	}
```

3. DAO

@serivce 어노테이션을 통해 xml에 별도 Bean등록 필요없이 객체를 자동생성한다.

* SQL 연결(connection con, preparedstatement~ , sql문 , close 등)을 하기 위해 Mybatis 사용필요.

mybatis를 활용하기 위한 세션을얻기 위해 세션선언 후 자동연결.
(sqlsession bean은 servlet-context 에 등록되어 있으므로 객체생성에 문제없음)


```java
@Service
public class MDAO

@Autowired
	private SqlSession ss; // servlet-context의 bean객체 자동생성
	
	public void getAllMenu(HttpServletRequest req) {
		// 전체조회
		MyMapper mm = ss.getMapper(MyMapper.class); // 생성된 sqlsession객체를 인터페이스와 매핑한다.
		List<Menu> menus = mm.showAllMenu();
		
		req.setAttribute("menus", menus);
	}

```

4. MyMapper 인터페이스

myMapper.xml과 연결을 위한 인터페이스를 설정한다.


```java
public interface MyMapper {

	
	// select (결과가 여러개)
		//List
	List<Menu> showAllMenu();
```

5. myMapper.xml

* namespace에 풀패키지경로 써줄것

* sql문 id에 interface에 작성한 함수이름과 같은 id로 작성할 것.

```xml

<mapper namespace="com.hs.smb.MyMapper">

<select id="showAllMenu" resultType="com.hs.smb.Menu">
	select * from menu01
</select>

```

6.output view 설정

```jsp

<body>

<h1>결과</h1>

<c:forEach var="m" items="${menus }">
<h3>메뉴명 : ${m.m_name } 가격 : ${m.m_price }
<button onclick="del(${m.m_no})">삭제</button>
<button onclick="update(${m.m_no})">수정</button>
<button onclick="location.href='menu.modi.go?m_no=${m.m_no}'">수정(JSP)</button>
<button onclick="location.href='menu.detail.go?m_no=${m.m_no}'">상세조회</button>
</h3>

</c:forEach>


</body>
```

## 등록하기 (사진포함)

1. view에서 만들기

파일 업로드를 위해 enctype, post 설정이 필요하다  

```jsp
<h3>상품등록</h3>
<form action="reg.product" enctype="multipart/form-data" method="post">

 품명: <input name="p_name"> <p>
 사진: <input name="p_img" type="file"> <p>
 가격: <input name="p_price"> <p>
 유통기한: <input name="p_exp" type="date"> <p>
<button>등록</button> 
```

2. 홈컨트롤러


* requestmapping 에 method post설정

* 패러미터에 값 전달을 위한  객체 product p와, 결과값 표시를 위한 req 설정.



```java

@Autowired
	private ProductDAO pDAO; 

@RequestMapping(value = "/reg.product", method = RequestMethod.POST)
	public String regProduct(Product p, HttpServletRequest req) {
		
		pDAO.regProduct(p, req);
		pDAO.getAllProduct(req);
		return "index";
	}
```

3.DAO

* 홈컨트롤러의 autowired의 연결을 위해 @service 어노테이션 선언(bean안 만들고 자동객체 생성)

* sql매핑을 위한 sqlsession 객체 자동연결을위한 autowired선언(xml에 세팅되어 있기떄문에 자동연결)

* multipart는 객체에 자동주입이 안되기때문에 따로 set해줘야함



```java
@Service
public class ProductDAO {

	@Autowired
	SqlSession ss;

public void regProduct(Product p, HttpServletRequest req) {

		try {
		String saveDirectory = req.getSession().getServletContext().getRealPath("resources/file");
			MultipartRequest mr = new MultipartRequest
					(req, saveDirectory, 1024 * 10245 * 30, "utf-8", new DefaultFileRenamePolicy());
	
	String name = 	mr.getParameter("p_name");
	String img =	 mr.getFilesystemName("p_img");
	String price =	mr.getParameter("p_price");
	String exp =	mr.getParameter("p_exp");
	
	System.out.println(name);
	System.out.println(price);
	System.out.println(img);
	System.out.println(exp);
	
	
	SimpleDateFormat sdf = new SimpleDateFormat("yyyy-mm-dd");
	
	
	p.setP_name(name);
	p.setP_price(new BigDecimal(price) );
	p.setP_img(img);
	p.setP_exp(sdf.parse(exp));
	
	
			
	if(	ss.getMapper(ProductMapper.class).regProduct123(p)==1) {
		
		req.setAttribute("r", "등록성공");
	}else {
		req.setAttribute("r", "등록실패");
		
	}
		
		} catch (Exception e) {
			
			e.printStackTrace();
		}
	}
```

4.sql실행을 위한 mapper및 mapperinterface 설정


ProductMapper interface


* db등록후 결과값 one row effected 이므로 int.

```java
public interface ProductMapper {

	

	int regProduct123(Product p);
```

productMapper.xml

* id는 mapperinterface의 함수이름과 동일해야한다.

* 등록이므로 parametertype 설정. 


```xml

<mapper namespace="com.hs.smb2.ProductMapper">

<insert id="regProduct123" parameterType="com.hs.smb2.Product">

insert into product02 values(product02_seq.nextval,#{p_name}, #{p_img}, #{p_price}, #{p_exp})
</insert>

```

완료


## 수정하기 (분기처리)


1. url 도착주소부터 다르게해서 분기처리

2. 도착 후 패러미터 값의 존재 유무에따리 분기처리

3. mybatis dynamic query를 이용해 분기처리

다양한 방법이 있으나 3번만 적음.


view 페이지

```jsp

<!-- 가격만 수정하는 js -->
<script type="text/javascript">
function del(val){
	
	function update(noo){
		let price = prompt("수정할가격?")
		alert(price);
		if (price != '' && price != null) {
			location.href = 'menu.update.do?m_no='+noo+'&m_price='+price;
		}
}
</script>

<!-- 별도페이지 이동 -->
<button onclick="location.href='menu.modi.go?m_no=${m.m_no}'">수정(JSP)</button>

```

update.jsp

mybatis 동적 sql을 통해 메뉴 혹은 가격이 공백일 때도 sql변경 가능하도록 설정.

```jsp
<!-- 이름과 가격 둘다변경 가능 -->
<form action="menu.update.do">
	
			메뉴명: <input name="m_name">
			가격: <input name="m_price">
			<input type="hidden" value="${param.m_no }" name="m_no"> 
			<button>수정</button>
			</form>
```


HomeController

menu.update.do = menu.modi.do 
(기존 수업내용 때문에 나누어져있는것. 같은내용)

```

@Controller
public class HomeController {
	
	@Autowired //자동연결
	private MDAO mDAO;

@RequestMapping(value = "/menu.update.do", method = RequestMethod.GET)
	public String updateMenuDo(Menu m, HttpServletRequest req) {
		
		mDAO.updateMenu(m ,req);
		
		mDAO.getAllMenu(req);
		
		//그래서 가고싶은 최종목적지
		return "select";
	}
	@RequestMapping(value = "/menu.modi.go", method = RequestMethod.GET)
	public String modiMenuGo(Menu m, HttpServletRequest req) {
		
		//update를 위한 별도 페이지로 이동
		return "update";
	}
	@RequestMapping(value = "/menu.modi.do", method = RequestMethod.GET)
	public String modiMenuDo(Menu m, HttpServletRequest req) {
		
		mDAO.updateMenu(m ,req);
		
		mDAO.getAllMenu(req);
		//그래서 가고싶은 최종목적지
		return "select";
	}

```

 DAO

```java

@Service // 자동 객체생성을 위한 서비스 어노테이션
public class MDAO {

public void updateMenu(Menu m, HttpServletRequest req) {
		//가격수정
		MyMapper mm = 	ss.getMapper(MyMapper.class);
		
		int row = 0;
		
		
		row = mm.updateMenu(m);
				
		if(row == 1) {
			System.out.println("수정성공");
			req.setAttribute("r", "수정성공");
		}	else {
			
			req.setAttribute("r", "수정실패");
		}
	}

```


MyMapper interface

```java

int updateMenu(Menu m);

```

myMapper.xml

* 동적 sql사용으로 여기서 분기처리.

* m_name == null 이면 false(무시), m_name == ''(emptyString)이여도 무시.

m_name이 값을 가잘 때만 변경된다.

* set에 동적sql 사용시 set 태그를 사용해야한다.

```xml
<update id="updateMenu" parameterType="com.hs.smb.Menu">

update menu01 
<set>
<if test="m_name !='' and m_name != null">
	m_name = #{m_name}
</if>

<if test="m_name !='' and m_price != null">
,
</if>
<if test="m_price != null">
	m_price =#{m_price}
</if>
</set>
where m_no = #{m_no}

</update>

```


## Attribute 이름 설정시 주의점


파라미터값을 받아서 작업한 메소드의 경우 setAttribute를 할 때,

스프링이 자바 bean 이름과 같은 어트리뷰트 값 만들어주기 때문에 해당 이름으로 어트리뷰트를 쓰면 원하는 값이 나오지 않음

```java
public void detailMenu(Menu m, HttpServletRequest req) {
		MyMapper mm = ss.getMapper(MyMapper.class);
		Menu menu = mm.detailMenu(m);
		System.out.println(menu.getM_no());
		//System.out.println( menu.getM_name());
		//System.out.println( menu.getM_price());
		req.setAttribute("menu1", menu); // attribute명을 menu로 설정시 스프링이 자동생성한 어트리뷰트가 우선 된다 (덮어쓰기 안됨)

```

output view

```jsp

${menu.m_no } <!-- menu attribute를 써서 보내지 않아도 스프링에서 자동으로 만들어놓은 attribute가 있기때문에 출력이 된다. -->

<td>${menu1['m_no']}</td>
<td>${menu1['m_name']}</td>
<td>${menu1['m_price']}</td>

```