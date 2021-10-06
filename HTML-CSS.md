# HTML
HTML(HyperText Markup Language)은 웹을 이루는 가장 기초적인 구성 요소로, 웹 콘텐츠의 의미와 구조를 정의할 때 사용합니다. HTML 이외의 다른 기술은 일반적으로 웹 페이지의 모양/표현 (CSS), 또는 기능/동작 (JavaScript)을 설명하는 데 사용됩니다.

참조:https://developer.mozilla.org/ko/docs/Web/HTML


***


HTML은 Visual Studio Code를 이용해서 작성하면 편리하다.

비쥬얼스튜디오코드 EXPLORER-> 폴더 생성-> .html확장자로 파일을 만든 후 안에 코드를 작성한다.

코드 작성시 자동완성 html :5 선택


***


```html
<!DOCTYPE html>
<!-- HTML5 (원래 이자리에 버전 정보들 있음) -->

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>

```

```
    <xxx> : 시작(오프닝) 태그 <xxx 속성명="값" 속성명="값" ..>
        yyy: 텍스트(내용)
    </xxx> : 종료(클로징) 태그
```
이 한세트를 DOM객체라고 한다.(Document Object Model)

HTML은 DOM객체들로 구성, 홈페이지의 뼈대를 구성하는 '디자인' 언어

### 기본 작성구조

    html - 홈페이지 뼈대

    css - 디지인 처리

    javaScript - 이벤트 처리

로 이루어진다.

***


***
## Java와의 차이점


    컴파일(JAVA) : Java - 컴파일 - 기계어 번역됨(.class) -> 실행
                        => 실행하다가 에러나면 터짐

    인터프리터(HTML) : 실행하면 위에서부터 한줄씩 기계어로 바꿔서 실행
                    => 실행하다 에러나면 그냥 나는거
                    => 에러가 안남. => 실행이 어떻게 될지 모름
                    => 에러 찾기 힘듦.


***

### DOM객체 종류

```html
<html lang="en">
    <!-- 중간에 띄어쓰기 많이하면 오히려 가독성 떨어짐 -->
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>여기에 타이틀 작성(홈페이지 이름)</title>
</head>
<body>
    <!-- 바디 사이에 작성한 내용이 표시된다-->
    
줄바꿈<br>
    
<p>문단 나눌때(단락)</p>
    
가로선, 한줄 바꾸기<hr> 
    
<button>버튼</button>
    
<b>글자 굵게</b>

띄어쓰기:&nbsp;

<span>아무의미없음 따로 CSS설정시 필요</span>

부등호
a < b  a > b
a&lt;b a&gt;b (a less than b a greater than b)

<h1>제목용(제일큰놈)</h1>
<h6>제목용(작음)</h6>

<ol type="I"> <!--아이템 순서대로표시. 순서표현 타입으로 변경가능-->
    <li>HTML</li>
    <li>CSS</li>
    <li>JS</li>
</ol>

<ul style="list-style: square;">  <!--순서없는 리스트-->
    <li>쌀국수</li>
    <li>볶음밥</li>
    <li>짜장면</li>

</body>
</html>
```

### 이미지 및 동영상 등 가져오기

img, video, embed DOM객체 사용

```html
    <!-- 
        - 상대경로(.html 기준)
            802호 기준 801호 어디 => 옆 강의장

        ` 절대경로
            801호 어디? => 서울 종로 코어빌딩 8층

            .. : 한단계 위 폴더
            . : 현재 폴더
            / : 거기에
     -->
    <img title="귀요미" alt="강아지" src="../강아지_갸우뚱.jpg" width="300px">
    <img src="../unnamed.jpg" width="300px">

    <!-- .mp4 -->
    <video autoplay controls loop src="Waves - 70796.mp4" width="400px"></video>
    <!-- 그림 외 나머지 embed로 
    비디오도 됨, PDF -->
    <embed src="Waves - 70796.mp4" type="">
```

### table과 input 요소

```html
    <table border="1" style="width: 200px; height: 200px;"> <!-- 표만들기 <tr>행만들기 <td>열만들기-->
        <tr>
            <td> 음식</td>       
            <td>장소</td>
        </tr>
        <tr>
            <td> 치킨</td>       
            <td>종로</td>
        </tr>
        <tr>
            <td> 피자</td>       
            <td>강남</td>
        </tr>

    </table>

    <table border="1" width="200" height="200">
        <tr>
            <td colspan="3">1</td>
        

        </tr>
        <tr>
            <td>4</td>
            <td rowspan="2">5</td> 
            <td>6</td>

        </tr>
        <tr>
            <td>7</td>
            
            <td>9</td>

        </tr>
    <table border="1" width="200" height="200">
        <tr>
            <td colspan="2">1</td>
            <td rowspan="2">3</td>

        </tr>
        <tr>
            <td rowspan="2">4</td> <!-- 2행차지 -->
            <td>5</td>

        </tr>
        <tr>
            <td colspan="2">8</td> <!-- 2열차지 -->
        </tr>
    </table>

<!-- 다양한 인풋요소 아웃풋 스크린샷 참고-->

    <input type="text"> 1번 <br> 
    <input type="button" value="버튼"> 2번 <br>
    <button>버튼</button> 3번 <br>
    <input type="checkbox"> 4번 <br>
    <input type="password"> 5번 <br>
    <input type="file"> 6번 <br>
    <input type="datetime-local"> 7번 <br>
    <input type="radio"> 8번 <br>

    <!-- 
        값을 입력은 할 수 있는데
        활용을 못함.
        쓰려면 java, js 필요


     -->
```

***

구현 내용
![](https://user-images.githubusercontent.com/90039038/136179929-3269a3b7-d552-43d8-b97d-3e384e7883c1.png)


***
# CSS

CSS(Cascading Style Sheet)
html의 DOM객체에 디자인을 입힐 수 있는 언어.<style>돔 객체에 작성하거나 .CSS파일을 작성하여 <link>로 연결.link로 연결하는 것이 정석   
```html
선택자{
        속성명 : 값,
        속성명 : 값,
        ..
    }

    - 선택자 기본형```
        태그명{} : 해당태그 전부에 적용
        #id{} : id가 그거인 객체에 적용
        .class{} : class가 그거인 객체'들'

    - 선택자 상태형
        기본형 :상태{}

    -조합형
```

***

# 페이지 만들기 예제1

css 파일
```css

a {
    font-size: 60pt;
}

a:link{ <!-- a객체 link(방문전)-->
    color: red;
}

a:visited{  <!-- a객체 link(방문후)-->
    color: gold;
}

a, p{  <!-- a,p 객체 동시에-->
    background-color: green;
}

p .a2{ <!--p객체 안의 a2클래스-->
    font-weight: 900;
}

input{ 
    width: 200px;
    height: 50px;
    border-color: hotpink;
    border-width: 10px;
    border-radius: 10px;
    font-size: 30pt;
}

input:focus{ <!--인풋요소 선택했을때-->
    background-color: khaki;
    outline-color: lightseagreen;
    width: 230px;
    height: 60px;
}
```

html파일
```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="css2.css">
</head>
<style>
    a{
        font-size: 40pt;
    }

</style>
<body>
    
    <a href="https://wwww.naver.com" style="font-size: 20pt;">네이버로</a>
    <p><a href="https://wwww.naver.com" class="a2">다음으로</a>
    </p>
    <a href="https://nate.com">네이트</a>
    <hr>
    <input type=""><br>
    <input>

</body>
</html>

```


***

# CSS 활용하여 화면만들기 예제 2

css파일
```css
body{
    /* html 기본여백 없애기 */
    margin: 0px;
    padding: 0px;
    background-color: rgba(255, 105, 180, 0.801);
}

#siteTbl{
    position: fixed;
    top: 0px;
    width: 100%; /* 위치top으로고정하고 넓이 %로 꽉차게 */
background-color: lightsteelblue;
    
}

#siteTitle{
    background-color: rgb(173, 146, 228);
    font-size: 20pt;
    color: midnightblue;
    height: 60px;
    font-weight: 900;
}

#siteTitle:hover{
    color: goldenrod;
}

#siteMenuTbl{
    width: 100%;
    height: 50px;
}

#contentTbl{
    margin-top: 120px;
    width: 100%;
    height: 600px;
    background-color: ivory;
}
td{
    text-align: center;
}

#titleImg{
    width: 500px;
    border-radius: 50px;
    box-shadow:15px 15px 15px khaki;
}

.menuClass{
    color: red;
    text-decoration: none;
}

.menuClass:link{
    color: rgb(173, 146, 228);
    text-decoration: none;
}

.menuClass:visited{
    color: royalblue;
    text-decoration: none;
}

.menuClass:hover{
    font-size: 18pt;
    transition: font-size 0.3s ease-in;
}

```
html파일

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="index.css">
</head>
<body>
    

    <table  id="siteTbl">
       <tr>
        <td id="siteTitle">Khs's website</td> <!-- 테이블 첫행 첫열-->

       </tr>
       
        <tr>
            <td>
                 <table  id="siteMenuTbl"> <!-- 두번째 행에 또 다른 테이블 넣음-->
                    <tr>
                        <td><a class="menuClass" href="">메뉴1</a></td>
                        <td><a class="menuClass" href="">메뉴2</a></td>
                        <td><a class="menuClass" href="">메뉴3</a></td>
                        <td><a href="https://www.naver.com">네이버로</a></td>
                    </tr>
                </table>
                </td>
        </tr>
            </table>        
        <table  id="contentTbl">
            <tr>
                <td> <img id="titleImg" src="../강아지_갸우뚱.jpg" ></td>
            </tr>
        </table>


</body>
</html>
```

***

출력화면

![](https://user-images.githubusercontent.com/90039038/136191931-b69159ca-16ca-4fb8-8a29-42b3bfd4ecdc.png)

