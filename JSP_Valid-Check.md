# 유효성 검사

-form태그를 이용하여 out페이지로 값 들을 제출할 때, 유효성 검사를 실시하므로서 서버자원의 낭비를 막을 수 있다.

-form태그에서 onsubmit을 활용하여 javascript함수로 유효성 검사를 실시한다.(클라이언트 리소스 활용)

```html
<script type="text/javascript" src="bmiVc.js"></script>
<script type="text/javascript" src="validCheck.js"> </script>
<!- script 태그로 js파일과 연결  -!>

<form action="bmi.jsp" name="myform" enctype="multipart/form-data" method="post" onsubmit= "return call()">

<!- onsubmit으로 제출시 함수 호출 -> return으로 호출하므로써 call()함수가 false값이 나오면 제출되지 않는다.  -!>

```

## 유효성 검사 라이브러리 화

일반적으로 유효성 검사하는 것들을 정리하여 라이브러리화. 

일단 만들어 두면 상황에 맞추어 쓰기만 하면 된다.

JS 라이브러리

문제가 있으면 true, 문제 없으면 false.

```javascript

// <input>을 넣으면
// 거기에 글자가 없으면 true, 있으면 false
function isEmpty(input){
	if(input.value ==""){
			return true;
		
		// return !input.value;  값이 없다. 값이 있으면 true 없으면 false로 간주
                
	}
	
}

//<input>랑 글자 수를 넣으면
// 그 글자 수 보다 적으면 ture, 아니면 false

function lessThan(input, length){
	return input.value.length < length;
	
	
}


//<input>을 넣으면 
// 한글/ 특수문자가 들어 있으면 true, 아니면 false.

function containKR(input){
	let ok = "qwertyuiopasdfghjklzxcvbnmQWERTYUIOPASDFGHJKLZXCVBNM1234567890@._"
	
	for(let i=0; i<input.value.length; i++){
		
		if(ok.indexOf(input.value[i])== -1){
			return true;

//String.indexOf(searchValue[인덱스번호]) ==> 해당값이 String에 없는 경우 -1을 반환한다.
// ex) input =ㅁㄴㅇ 인 경우 input.value[0] = ㅁ이 반환 ㅁ을 ok String에서 찾아 그 인덱스 값을 반환한다.

		}
		
	}
}


// <input>x2 넣으면
// 내용이 다르면 true, 아니면 false

function notEquals(input1,input2){
	//if(input1!=input2){
		//return true;
	//	}
		
		return input1.value != input2.value;
}


//<input>, 문자열 세트
// 그 문자열 세트가 포함 안되어있으면 true
// 들어있으면 false

function notContains(input, set){
	// input :1qwerASD
	// set :1234567890 숫자를 반드시 포함시키고 싶다
	// set : QWERTYUIOPASDFGHJKLZXCVBNM 영어 대문자를 반드시 포함시키고 싶다.
	
	
	
	for(let i=0; i<set.length; i++){
		
		if(input.value.indexOf(set[i]) != -1){
			return false;

//set의 i 번째 인덱스에 해당하는 글자가 input.value에 들어가있는지 확인
		}
		
	}
	return true;
}


//<input>넣어서
// 숫자가 아니면 true, 숫자면 false

function isNotNumber(input){
	return isNaN(input.value);
	
}

```

## valid check 라이브러리 활용

함수자체를 불러와 매번 같은 내용을 작성하지 않고도 빠르게 만들 수 있다.

```javascript

function call(){
	let myInputName = document.myform.name;
	let myInputWeight = document.myform.weight;
	let myInputHeight = document.myform.height;
	let myInputFile = document.myform.file;
	
	if(isEmpty(myInputName)){
	alert("이름을 입력하세요");
	myform.name.focus();
	return false;
	}
	
	if(isEmpty(myInputHeight)|| isNotNumber(myInputHeight)){
	alert("키에러");
		myform.height.focus();
		myform.height.value="";
		return false;
	}
	
	if(isEmpty(myInputWeight)|| isNotNumber(myInputWeight)){
	alert("체중에러");
		myform.weight.focus();
		myform.weight.value="";
		return false;
	}
	
	if(isEmpty(myInputFile)){
	alert("파일을 입력하세요");
	myform.file.focus();
	return false;
	}
	
	}

```

# html자체 제한

input 태그안에 placeholder를 이용하여 사용자에게 양식을 알려 줄 수 있다.

input 태그안에required를 이용하여 사용자에게 필수입력사항을 알려 줄 수 있다.

input 태그안에 maxlength를 이용하여 글자길이를 제한할 수 있다.

input 태그안에 type="number"를 이용하여 숫지만 입력하게 할 수 있다.








