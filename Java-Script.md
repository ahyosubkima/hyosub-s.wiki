html css는 디자인 언어로 값을 입력 할 수는 있지만 활용을 할 수 없다.

그것을 가능하게하는 것이 java, java script 같은 프로그래밍 언어이다.


# 자바스크립트 -프로그래밍언어
인터프리터 방식-> 한줄씩 컴파일되는 형식으로 에러잡기가 어렵다.
웹 브라우저에서 동작한다.

### 사용방법
1.html에 script 객체 생성후 그 사이에 작성   

2. script 객체에 src로 자바스크립트 가져오기

2번 방법이 정석

***

## var과 let

var과 let 모두 다양한 형태의 변수들을 담을 수 있다.

자바스크립트를 배우는 과정에서는 let 하기의 2가지 이유로 인하여 let을 사용할 것.

1.global Scope (hoisting)

var을 사용시 전역변수 처럼 인식.

```js
console.log(age) // let 의 경우 당연히 터진다.  변수선언 전이기 때문
let age = 30;
console.log('---------')

console.log(whyDontUse); //터져야하나 undefined로 계속코드진행됨
var whyDontUse;
whyDontUse = 1111;
```

2. 블락무시

상기와 같은 이유로 전역변수처럼 인식되기 때문에 중괄호 블록을 무시하고 값이 나와버림

```js
{
    var whyDontUse2
    whyDontUse2 = 22222;
    console.log(whyDontUse2)
}
console.log(whyDontUse2)

```

***
### "use strict";

js문법 작성시 오류 좀 더 정확히 지적해줌


### let상세

let 으로 string, boolean, number 등 다양한 타입을 저장할 수 있다.

java문법과 비슷한활용 (변수.기능)

예시

```js
//문자열 String

let heykk = "hey"; //let타입에 문자넣기 가능
let youkk= "you";
let q = "where are you from?";

console.log(heykk);
console.log(youkk);
console.log(q);

console.log(heykk + youkk + q);

console.log(q.length);

console.log(q.charAt(4)) //string method인 charAt등이 활용 가능
console.log(q.indexOf('r'))
console.log(q.replace('are','r'))
console.log(q)

// boolean

let t =true; // boolean 입력가능
let f =false;

console.log(typeof t)

let tt = 5>3;
console.log(tt)

// 이름: oo
// 나이: oo

let name = "그지"
let age = 30 // number입력가능

console.log(
    '이름 :'+name +'\n나이 : '+ age
)

```


***
## 자바스크립트 특성2

let에 들어간 데이터 타입이 다이나믹하게 정해진다.

예시

```js
let a=1; 
let b='1'; // 문자타입

let c=a+b;

console.log(typeof c)

console.log(a+b); // 숫자+문자열 (11)
console.log(a/b); // 숫자로 계산됨. 데이터 타입이 다이나믹하게 정해짐
console.log(a-b); (숫자로 계산됨)

console.log('------');
```
자바와 같이 연산자 사용이 가능

```js
/+-*/%

let x=5;
let y=2;

let hab = x+y;
let cha =x-y;
let gob = x*y;
let na = x/y;
let namoji = x%y;


//문자연산자
let hi ='hi~~~'
let hi2 = 'hello'

console.log(hi-hi2) // NaN(Not a Number)

// 복합연산자

x=x+1;
console.log(x)
x+=1;
console.log(x)
x++;
console.log(x)

/*
논리연산자: 결과가 boolean 나오는거
>, >=,<,<=,==,!=



*/
let x=10;
let y=20;
console.log(x>y)




/*
결합 연산자: 논리연산자 여러개 묶을 때
&&,||,!

*/

let a= x>5&&y<10;
console.log(a)


/*
삼항연산자 : 둘 중 하나

조건식 ? true값 : flase값

*/

// 나이가 10살 넘으면 welcome 아니면 go home

let age=5;

let result = (age>10) ? 'welcome':'go home';
console.log((age>10) ? 'welcome':'go home');
console.log(typeof result)

```

## ==와 ===의 차이

==는 타입안따짐 ===는 타입까지 비교

```js

    let stringNum ='10';
    let numberNum = 10;

    //타입안따짐
    console.log(stringNum==numberNum); //true
    console.log(stringNum!=numberNum); //false
    // 타입따짐
    console.log(stringNum===numberNum); //false
    console.log(stringNum!==numberNum); //true


    let me1={name : '길동', age :20};//객체
    let me2={name : '길동', age :20};
    let me3=me1;

    console.log(me1==me2) //false
    console.log(me1===me2) //false
    
    console.log(me1==me3) //true
    console.log(me1===me3) //true

```

## js 조건문, 반복문

java와 같은 문법 사용

```js
let score=70;

/*

80이상 - 상
50이상 - 중
그 이하 - 하


*/
if (score>=80) {
    console.log('상')
} else if(score >=50){
    console.log('중')
}else{
    console.log('하')
}

//printf

let a=6;
let b='헤헤'

if(a%2==0){
    console.log(a+'는 짝수다 '+b)
    console.log(`${a}는 짝수다 ${b}`)
}

//반복문구구단 2~9단출력

for ( let i = 2; i <= 9; i++) {
    console.log(`${i}단`)
    for (let index = 1; index <= 9; index++) {
        console.log(`${i}*${index}=${i*index}`)
        
    }
    
}
```

# html에서 자바스크립트 funtion 사용

html 객체에 onXXXX를 입력하면 'js문법을 사용하겠습니다' 라는 의미.


예시   
html 인풋값으로 콘솔에 출력하는 두가지방법

```html
<form name="myForm" onsubmit="return print99dan2()" >
        <input name="i1">
        <button>단 출력</button>
        
    </form>
    <input id="i2">
    <button onclick="print99dan3()">단 출력</button>

```

js내용

```js
function print99dan2(){
    let myInput = document.myForm.i1; // html도큐먼트의 name이 myForm에있는 name이 i1을 가져옴
    let myValue = myInput.value; // myinput의 값을 가져옴
    //alert(myValue); 

    for (let index = 1; index <= 9; index++) {
        console.log(`${myValue}*${index}=${myValue*index}`)
        
    }

    myInput.value=""
    myInput.focus()

    return false;
}
function print99dan3(){
    let myInput = document.getElementById('i2'); //id로 값을 가져옴
    let myValue = myInput.value;
    alert(myValue); //myValue 값표시

    for (let index = 1; index <= 9; index++) {
        console.log(`${myValue}*${index}=${myValue*index}`)
        
    }

    myInput.value="" // 인풋창 공백만들기
    myInput.focus() // 인풋창에 커서두기

}
```

onXXX를 통한 style변경

```html
 <button id="b1" style="
    background-color: black;
    color: white;
    width: 200px;
    height: 70px;
    font-size: 25pt;
    font-weight: 900;
    
    " onclick="
    document.getElementById('b1').style.backgroundColor='orange';
    document.getElementById('b1').style.color='blue';
    document.getElementById('b1').style.width='220px';
    document.getElementById('b1').style.height='75px';
    document.getElementById('b1').style.fontSize='27pt';
    ">버튼1</button>
<!-- onXXX로 js문법을사용, style.기능으로 css의 변경이가능 -->
```
this. 을 이용하여 id를 일일히 지정하지않고 해당 DOM객체에만 적용되게 지정할 수 있다.
```html
<button style="
    background-color: black;
    color: white;
    width: 200px;
    height: 70px;
    font-size: 25pt;
    font-weight: 900;
    
    " onclick="
    this.style.backgroundColor='orange';
    this.style.color='blue';
    this.style.width='220px';
    this.style.height='75px';
    this.style.fontSize='27pt';
    ">버튼50</button>
```

```
