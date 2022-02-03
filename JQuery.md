jQuery.js : JS 전반 관련해서 함수 정리된 라이브러리.

쓰면 편하고 아직까지 사용처가 있어서 사용법은 알아두어야 하지만 기본 JS가 훨씬중요.

jquery 홈페이지에서 다운받아서 사용.

사용법

1. jquery 불러오기

2. jQuery(선택자).이벤트(콜백함수); 형태로 사용



3. document.ready

참조 - https://lifejusik1004.tistory.com/entry/Jquery-%EC%A0%9C%EC%9D%B4%EC%BF%BC%EB%A6%AC-%EC%84%A0%ED%83%9D%EC%9E%90%EC%99%80-documentready-%EC%82%AC%EC%9A%A9

 선택자를 이용해 요소에 접근하다 보면 DOM이 전부 만들어지기 전에 접근하는 경우가 있어 선택자가 요소를 찾지 못하는 경우가 있습니다. 

document.ready 메서드를 사용하면 DOM이 전부 만들어지고 난 다음에 메서드가 실행되기 때문에 이러한 문제를 방지할 수 있습니다.

```html
jQuery(document).ready(function(){});
```
ready함수 안에는 인자로 DOM이 만들어지고 나서 실행될 콜백 함수를 넣어주면 됩니다.

```html
$(function() {})
```
위와 같이 축약형으로 사용할 수 있습니다.

4. callback 함수

이벤트에 연결이 되어서 그 이벤트가 발생하면 자동으로 호출

```html
$("button").click(function () {
		alert('wow!')
	}); // 클릭시 뒤의 함수 자동호출
```

# CSS 바꾸기

```html

// DOM객체 전부 load 후 실행 : onload 이벤트
<script type="text/javascript" src="jQuery.js"></script>
<script type="text/javascript">

//java main처럼 실행준비
$(function() {});
</script>
```

스크립트내용

```html
$(function() {
	
	// jQuery / javaScript : 컨트롤러 거치지 않고 html을 수정
	// css 수정
	
	$('#b1').click(function () {
		alert('aa');
		//$(선택자).css("속성명","값");
		$('h1').css('color','red');
		
	});
	
	$('#b2').click(function() {
		$('h1').css("font-family","궁서").css("background-color","yellow");
	});
	
	//한번에 여러개 효과
	// $(선택자).함수().함수() // 따로써도 됨
	
	
	//getter, setter 따로 없음
	// 바꿀 내용 넣으면 setter  바꿀내용 안 넣으면 getter
	$('#b3').click(function() {
		$('h1').css("color","blue") // java의 setter 역할
		let c = $('h1').css('color');							// getter
		alert(c);
	});
	
	$('#b4').click(function() {
		let h1Color = $('h1').css("color");
		$('#b4').css("background-color", h1Color);
	});
	
	setInterval(function() {
		let x = Math.random() * 500;
		let y = Math.random() * 500;
		$("img").css("top", x + 'px'); //기본위치 설정되어있어야 적용됨
		$("img").css("left", y + 'px');
		
	}, 500);
	
	$('.test').click(function() {
		
		alert($('.test').val()); // jQuery value 볼때는 val()
		
		if ($('.test').val() == 'night mode') {
			$('body').css('background-color','black');
			$('body').css('color','white');
			$('.test').val('day mode');
			$('.test').text('day mode');
		} else{
			$('body').css('background-color','white');
			$('body').css('color','black');
			$('.test').val('night mode'); //input은 value값이니 val()
			$('.test').text('night mode');//button은text값
		}
	});
	
	
	
	
});
```

바디내용
```html

<body>
	<h1>ㅋㅅㅋ</h1>
	<button id="b1">b1</button>
	<button id="b2">b2</button>
	<button id="b3">b3</button>
	<button id="b4">b4</button>
	
	<img alt="" src="images.jpg" style="max-width: 150px; position: fixed; transition: all 0.5s ease-out;">
	
	<input type="button" class="test" value="night mode">
	<button class="test">night mode</button>

</body>
```

# 토글바만들기(이동,투명도조절,안보이기)

스크립트,스타일

```html
ipt type="text/javascript">
	$(function() { 
			let t1Visible = false;
		$('#b1').click(function() { //클릭시 메뉴 왼쪽으로숨었다 나왔다 반복
			if (t1Visible) {
				
			$('#t1').css('left','-68px');
			}else{
			$('#t1').css('left','0px');
			}
			t1Visible = !t1Visible;
			
		});
		
		$('#b2').click(function() { //클릭시 투명해졌다 보였다 반복
			if (t1Visible) {
				
			$('#t2').css('opacity','0');
			}else{
			$('#t2').css('opacity','1');
			}
			t1Visible = !t1Visible;
			
		});
		
		$('#b3').click(function() { //클릭시 보였다 안보였다 반복
			if (t1Visible) {
				
			$('#t3').css('visibility','visible');
			}else{
			$('#t3').css('visibility','hidden');
			}
			t1Visible = !t1Visible;
			
		});
		
		
		
		
	});
</script>
<style type="text/css">


#t1{
position: fixed;
left:-68px;
transition: all 0.2s ease-out;

}

#t2{
opacity: 0;
transition: all 0.2s ease-out;

}

#t3{
visibility: visible;
}

</style>
```

바디

```html
<body>
	<button id="b1">메뉴</button>
	<table border="1" id="t1">
		<tr>
			<td> <a href=> 구글로 </a></td>
		</tr>
		<tr>
			<td><a href=> 네이버로 </a></td>
		</tr>
		<tr>
			<td><a href=> 다음으로 </a></td>
		</tr>
	</table>
	
	<button id="b2">메뉴</button>
	<table border="1" id="t2">
		<tr>
			<td> <a href=> 구글로 </a></td>
		</tr>
		<tr>
			<td><a href=> 네이버로 </a></td>
		</tr>
		<tr>
			<td><a href=> 다음으로 </a></td>
		</tr>
	</table>
	
	<button id="b3">메뉴</button>
	<table border="1" id="t3">
		<tr>
			<td> <a href=> 구글로 </a></td>
		</tr>
		<tr>
			<td><a href=> 네이버로 </a></td>
		</tr>
		<tr>
			<td><a href=> 다음으로 </a></td>
		</tr>
	</table>

</body>
```

# 계산해서 이동하기
```html

$(function () {
		
	$('#b3').click(function() {
		let aa = $('#menuTbl').css("right");
		aa = aa.replace("px","");
		
		alert(aa);
		
		
		// +'px' '250px' 도 비교가능
		if(aa> 250){
			
		
		$('#menuTbl').animate({
			marginLeft : "+=100px",
		},300,"swing",function(){
		});
		} else{
			$('#menuTbl').css("marginLeft","0px");
		}
		
		
	});
	
});


</script>

<style type="text/css">
#menuTbl{
position: fixed;
top : 40px;
left: 110px;
transition : all 0.2s ease-out;
}
</style>
</head>
<body>
<button id="b1">-></button>
<button id="b2">-></button>
<button id="b3">-></button>

<table border="1" style="width: 700px; height: 60px" id="menuTbl">
<tr>
<td align="center">a</td>
<td align="center">b</td>
<td align="center">c</td>
</tr>


</table>

</body>
</html>

```
# $(this) 및 부모, 자식 DOM객체 찾기 활용

```html
$('button').click(function() {
		
		
		//$(this) : 이벤트가 발생한 '그' 객체
		$(this).css('background-color','red'); //여기서 this는 button
```

```html
// 버튼을 누르면 눌러진 그 버튼이 소속된 td의 색
		$(this).parent().css('background-color','black'); //button의 바로상위인 td색 변경
```
```html
//.closest : 상위 중 가장 가까운것 찾기
		$(this).closest('table').css("width","400px");
```

```html
$('td').click(function() {
		//alert('aa');
	// td를 눌렀을 때,해당 td의 배경색을 pink로
	$(this).css('background-color','pink');
	// td를 눌렀을 때,해당 td 안에 있는 버튼의 배경색을 red로
	$(this).find('button').css('background-color','red');
	// td를 눌렀을 때,해당 td 안에 있는 버튼 width를 150px 로
	$(this).children('button').css('width','150px');
	
	});
```

# DOM 객체 정의 및 jquery 반복
* DOM 객체?? -> 오프닝태그 클로징태그 사이내용까지 합쳐서 DOM객체라고함

```html
$(function() {
	
	$('#b1').click(function() {
		// int[] ar = {1,2,3}; //java
		let aa = [1,2,3];
		
		for (var i = 0; i < aa.length; i++) {
			alert(aa[i]);
		}
	});
	
	$('#b2').click(function() {
		
		let obj = {"name" : "mz", "age" : "20"};
		//alert(obj);
		
		let ar = [{"name" : "mz", "age" : "20"},{"name" : "js", "age" : "25"}];
		for (var i = 0; i < ar.length; i++) {
			alert(ar[i].name);
			alert(ar[i].age);
		}
		
	});
	
	$('#b3').click(function() {
		let ar = [
			{"name" : "mz", "age" : "20"},
			{"name" : "js", "age" : "25"},
			{"name" : "hs", "age" : "30"},
			];
		
		for (var i = 0; i < ar.length; i++) {
			alert(ar[i].name + ":"+ar[i].age)
		}
	});
	
	$('#b4').click(function() {
		let ar = [
			{"name" : "mz", "age" : "20"},
			{"name" : "js", "age" : "25"},
			{"name" : "hs", "age" : "30"},
			];
		
		// JS 대상(json)
		// $.each(배열, function(인덱스, 객체))
			$.each(ar, function(i, p) {
			//	alert(ar[i].name)
			//	alert(ar[i].age)
			alert(p.name)
			alert(p.age)
			})
		
	});
	
	$('#b5').click(function() {
		$('button').each(function(i,b) {
			$(b).css('font-size',(i+1)*5+'pt')
		})
	});
	
	
	$('#b6').click(function() {
		let ar = [
			{w:100, c:'red'},
			{w:500, c:'orange'},
			{w:150, c:'yellow'},
			{w:200, c:'greed'},
			{w:120, c:'blue'},
			{w:160, c:'purple'}
			
		];
		
		// DOM 객체?? -> 오프닝태그 클로징태그 사이내용까지 합쳐서 DOM객체라고함
		//DOM 객체 대상
			// 이런식이면 버튼 6개 선택
		$('button').each(function(i,b) {
			// 6개니까 당연히 6번 반복
			$(b).css('width',ar[i].w + 'px').css('color', ar[i].c);
		})
	});
	
});
</script>
<body>
		<button id="b1">배열</button>
		<button id="b2">객체</button>
		<button id="b3">배열 + 객체</button>
		<button id="b4">배열 + 객체(jQuery)</button>
		<button id="b5">DOM 객체 대상</button>
		<button id="b6">버튼 6</button>



</body>
```
