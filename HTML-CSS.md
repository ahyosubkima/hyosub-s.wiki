# HTML
HTML(HyperText Markup Language)은 웹을 이루는 가장 기초적인 구성 요소로, 웹 콘텐츠의 의미와 구조를 정의할 때 사용합니다. HTML 이외의 다른 기술은 일반적으로 웹 페이지의 모양/표현 (CSS), 또는 기능/동작 (JavaScript)을 설명하는 데 사용됩니다.

참조:https://developer.mozilla.org/ko/docs/Web/HTML


***


HTML은 Visual Studio Code를 이용해서 작성하면 편리하다.

비쥬얼스튜디오코드 EXPLORER-> 폴더 생성-> .html확장자로 파일을 만든 후 안에 코드를 작성한다.

코드 작성시 자동완성 html :5 선택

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
    <p>문단 나눌때</p>
    <button>버튼</button>

</body>
</html>