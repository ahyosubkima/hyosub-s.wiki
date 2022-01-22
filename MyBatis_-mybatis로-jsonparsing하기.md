# JSON Parsing

구글 JSONsimple 라이브러리 사용(mvnrepository)

JSON파싱이란?

 JSON 형식의 문자열을 객체로 변환하는 것

## parsing 전 궁금한사항



### urlconnection 을 쓰고 httpsurlconnection 로 캐스팅하는 이유

https://blueyikim.tistory.com/2199

HttpsURLConnection은 추상클래스 이기때문에 객체 생성이 불가.




### inputstream inputstreamreader 에 대한내용

https://st-lab.tistory.com/41

간단히 말하면 inputstream은 데이터흐름을 연결해주는 빨대.

1Byte단위로 나뉘어 흐르게 된다. 상세는 링크참조.

inputreader는 inputstream의 데이터를 문자로 변환하는 중개역할.



### Bigdecimal 에 대한 설명

https://jsonobject.tistory.com/466

간단히 정리하면 double은 수를 저장할때 이진수의 근사치를 저장하기때문에 다시 십진수로 변환시 문제발생.

돈이나 소수점관련 계산시에는 bigdecimal을 사용할 것

그리고 정수와 소수모두 처리할 수 있다. 느린게 단점.

상세내용은 링크참조.


## 날씨 파싱하기

openweathermap에서 날씨데이터 받아서 db에 입력하기

```java


	try {
		SqlSession ss =  DBManager_new.connect();
		
		
		HttpsURLConnection huc =null; // HttpsURLConnection은 추상클래스 이기때문에 객체 생성이 불가. 그래서 url클래스에서 openConnection()객체를 만들어서 캐스팅 하는 것.

		Scanner k = new Scanner(System.in);
		
		System.out.println("city : ");
		String str = k.next();
		
		
		String url ="https://api.openweathermap.org/data/2.5/weather?q="+ str +"&units=metric&appid=e7b1a57cd2158c8d195bfb24b7597bad";
		URL u = new URL(url);
		huc = (HttpsURLConnection) u.openConnection(); // url로연결하기 
		
		InputStream is = huc.getInputStream(); //빨대(데이터 빨아냄)
		InputStreamReader isr = new InputStreamReader(is, "utf-8");
		
		// JSON 데이터 받은거 파싱하려면 jsonparser 필요 (구글 jsonsimple 라이브러리)
		JSONParser jp = new JSONParser();
		
		//만든 그 객체로 isr(받은데이터) 넣어서 파싱준비
		JSONObject weatherData =  (JSONObject) jp.parse(isr); //json형식의 문자열을 객체로 변경. 변경된 객체를 JSONobject에 넣음.
		
		//System.out.println(weatherData);
		
		//원하는 데이터 추출
		
		//온도
		JSONObject main = (JSONObject) weatherData.get("main");
		System.out.println("현재온도 : "+main.get("temp"));
		
		
		//국가
		JSONObject sys = (JSONObject) weatherData.get("sys");
		System.out.println("현재국가 : "+sys.get("country"));
		
		//도시
		System.out.println("도시 : "+weatherData.get("name"));
		
		//설명
		JSONArray weather = (JSONArray) weatherData.get("weather");
		JSONObject wObj = (JSONObject) weather.get(0);  //json배열의 첫번째 인덱스에 json 오브젝트가 들어있어서 wobj에 저장
		System.out.println("설명 : "+wObj.get("description"));
		
		//mybatis 작업
		
		Weather w = new Weather();
		
		w.setW_temp(new BigDecimal( main.get("temp") +"")); //json객체이기 떄문에 Stirng으로 변경후 bigdecimal로캐스팅하여 객체에 저장
		w.setW_country((String) sys.get("country"));
		w.setW_city(weatherData.get("name")+"");
		w.setW_description((String) wObj.get("description"));
		
		if (ss.insert("hsqqq.regCurWeather",w)==1) {
			System.out.println("db입력성공");
			ss.commit();
			
		};
		
		
	} catch (Exception e) {
		e.printStackTrace();
	}


```


xml파일

```xml
<insert id="regCurWeather" parameterType="com.hs.mb.Weather">
 insert into weather01 values(weather01_seq.nextval, 
 #{w_temp},#{w_country},#{w_city},#{w_description},sysdate)
</insert>
```

## select내용 외부파일(csv)로 저장하기

### csv란

CSV(영어: comma-separated values)는 몇 가지 필드를 쉼표(,)로 구분한 텍스트 데이터 및 텍스트 파일.


https://e-you.tistory.com/217
-- i.o 에 대한 간단한 설명

```java

try {
		SqlSession ss = DBManager_new.connect();
		
		List<Weather> weathers = ss.selectList("hsqqq.getAllweather");
		
/*		for (Weather w : weathers) {
			System.out.println(w);
		}*/
		
		FileOutputStream fos = new FileOutputStream("C:\\Users\\user\\Desktop\\qqq\\r.csv", true); // true는 기존내용 아래에쓰기, false는 덮어쓰기
		// 외부파일과 연결해주는 빨대

//fos 보다는 두꺼운 
		OutputStreamWriter osw = new OutputStreamWriter(fos, "euc-kr"); 
//fileOutputStream이 outputstream을 상속하기 때문에 바로 outputstreamwriter에 넣기가능.
// 인코딩형식 지정. 2byte 처리가능. 배열로 write하기 때문에 매우불편
		BufferedWriter bw = new BufferedWriter(osw); // 버퍼에 쓴후 한번에 출력하기때문에 좋다.
		
		
		for (Weather w : weathers) {
			bw.write(w.getW_city()+",");
			bw.write(w.getW_country()+",");
			bw.write(w.getW_temp()+",");
			bw.write(w.getW_description()+",");
			bw.write(w.getW_date()+"\r\n"); // 줄바꿈을위해 필히\r\n 작성필요 bw.newline으로 줄바꾸기가능
		}
		
		System.out.println("성공");
		bw.close();
		
		
	} catch (Exception e) {
		e.printStackTrace();
	}

```
