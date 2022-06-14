## 내부 스크립트 외부로 분리 
`<script src = "JS파일경로"></script>`

## 변수
variable 은 변하는 데이터(value)를 저장할 수 있는 메모리 공간.<br>
변수에는 데이터가 오직 한 개만 저장됩니다. <br>
`var 변수명;`<br>
`var 변수명=값;`

* 문자형<br>
`var s="javascript";`<br>
`var num="100";`<br>
`var tag="<h1>String</h1>;`
* 숫자형<br>
`var s = 100;`<br>
`var t = Number("500");` <br>
* 논리형<br>
`var s = true;` <br>
`var k  = Boolean("hello");` //true <br>
`var d = Boolean(null);` // false <br>
undefined는 변수 s에 값이 등록되기 전의 기본값, null은 변수에 저장된 값이 null인 경우. null은 변수에 저장된 데이터를 비우고자 할 때 사용하는 값.
* typeof <br>
`document.write(typeof num);`<br>
변수명 첫글자로는 $,_,영문자만 가능함<br>
변수명 사용할 때 대/소문자 구분해야함.

## 연산자
% 나머지 <br>
~~~
<script>
    var num 1 = 15;
    var num2 = 2;
    var result;
    result = num1%num2;
    document.write(result, "<br>");
</script>
~~~
* 대입연산자<br>
A+=B 는 A=A+B <br>
A*=B 는 A=A*B 등등
~~~
var num1 = 10;
var num2 = 3;

num1 += num2; //num1 = num1(10)+num2(3);
document.write(num1) //13

num1 -= num2; // num1 = num1(13)-num2(3);
document.write(num1) //10

num1 %= num2; // num1 = num1(10)%num2(3);
document.write*num1) //1
~~~
* 증감연산자 <br>
숫자형데이터를 1씩 증가(++) , 1씩감소(--). <br>
증감연산자는 피연산자가 한개만 필요한 단항연산자로 변수의 어느위치에 오는가에 따라 결과값이 달라짐.<br>

`var a = ++b` b의값을 1만큼 증가가 실행되고, 증가된 b값을 a에 대입한다 <br>
`var a = b++` b의 값을 a에 대입하고, b의 값을 1만큼 증가시킨다.<br>

* 비교연산자 <br>
>, <, >=, <=, ==(값만일치), ===(자료형과 값 모두 일치), !=(값불일치), !==(자료형과 값 모두 불일치)
* 논리연산자<br>
|| or연산자 <br>
&& and연산자 <br>
! not연산자
* 연산자 우선순위 <br>
() > 단항연산자(--,++,!) > 산술연산자(*,%,/,-/+) > 비교연산자 > 논리연산자 > 대입연산자 <br>

## 조건문
~~~
if(조건식){
    자바스크립트코드1;
}else if(조건식2){
    자바스크립트코드2;
}else{
    자바스크립트코드3;
}
~~~
조건식에 0, null, "", undefined가 입력되면 false 를 반환함<br>

## 선택문(switch문)
변수에 저장된 값과 스위치문에 있는 경우(case)의 값을 검사하여 변수와 경우의 값에서 일치하는 값이 있을 때 해당 코드를 실행합니다.<br>
스위치문은 여러 경우의 값 중 일치하는 데이터를 찾아 그에 해당하는 코드를 실행시킬 때 사용합니다.
~~~
var 변수 = 초기값;
switch(변수){
    case 값1: 코드1;
    break;
    case 값2: 코드2;
    break;
    case 값3: 코드3;
    break;
    
    default: 코드4;}
~~~

## 반복문
### while 문
~~~
var 변수 = 초기값;
while(조건식){ 자바스크립트코드; 증감식;}
~~~
(예시)
~~~
var i = 1;
while(i<=30){
    if(i%2==0 && i%6==0){
    document.write(i, "<br>");}
    i++}
~~~
### do while 문
한번은 코드를 실행하고 조건식을 검사함 (while문의 경우에는 조건식의 만족여부를 먼저 검사 한 뒤 중관호에 있는 코드 실행여부는 결정함)
### for 문
`for(초기값; 조건식; 증감식){자바스크립트코드;}`
(예시)
~~~
for(var i =1; i<=10; i++){
    document.write("repeat" +i);
}
~~~
### break문
조건식과 상관없이 강제로 반복문을 종료합니다.
### continue문
반복문에서만 사용할 수 있습니다. while문에 사용할 경우 continue문 다음에 오는 코드는 무시하고 바로 조건식으로 이동해 조건 검사를 합니다.<br>
for문에서 continue문은 continue문 다음에 오는 코드는 무시하고 바로 증감식으로 이동하여 증감 연산을 실행함.

## 객체
자바스크립트는 객체 기반의 언어입니다. <br>
객체(object), method(켜다 끄다 볼륨을 높이다) , property(너비,높이,색상,무게) <br>
`객체.메서드();` <br>
`객체.속성;` <br>
`객체.속성=값;` <br>
### 객체의 종류
* 내장객체
* 브라우저객체모델(browser object model) BOM
window, screen, location, history, navigator
* 문서객체모델(Document object model) DOM

### 내장객체
`참조변수(인스턴스이름) = new 생성함수()` <br>
`var t = new Date();` <br>
날짜 정보를 가져올때(get) , 날짜 정보를 수정할 때(set) <br>
Math.random()  0~1사이의 난수를 반환합니다. <br>
배열객체, 문자열객체 

### BOM
* window객체
open("URL", "새창이름", "새창옵션") <br>
`window.open("winpopup.html", "pop1", "width=300, height=400, left=300, top=50, scrollbars=no")` <br>
alert(data) <br>
`alert("잘못입력했습니다")` <br>
prompt("질문","답변") <br>
`prompt("당신의연령은?", "0");` <br>
confirm("질문내용") 확인은 true, 취소는 false를 반환합니다 <br>
`confirm("정말로 삭제하겠습니까?");`<br>
일정한 시간 간격으로 코드 실행하기<br>
setInterval(). clearInterval(). setTimeout(). clearTimeout()<br>
* screen 객체
사용자의 모니터정보(속성)를 제공하는 객체. <br>
ex) screen.width;
* location 객체
ex) location.href="http://www.naver.com"; <br>
ex) location.reload();
* history 객체
ex) history.back();
* navigator 객체
ex) navigator.userAgent;

## 함수
자바스크립트 코드를 저장합니다. function이라는 키워드를 사용해서 선언합니다.
~~~
function 함수명(){
    자바스크립트코드;}
~~~
~~~
참조변수 = function(){
    자바스크립트코드;}
~~~
매개변수가 있는 함수 정의문 <br>
arguments 를 사용하여 변수로 참조하여 함수 정의문
* return문
함수에서 결과값을 반환할 때 사용합니다. 데이터를 반환하고 강제로 종료합니다.

* 전역변수 vs 지역변수
전역변수 : 자바스크립트 어디에서든 사용할 수 있는 변수, 지역변수 : 함수 스코프에서만 사용할 수 있는 변수