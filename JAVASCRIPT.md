# JavaScript

# 1. Promise 와 Callback 차이를 설명해주세요

## A
     callback을 사용하면 비동기 로직의 결과값을 처리하기 위해서는 callback안에서만 처리를 해야하고, 콜백 밖에서는 비동기에서 온 값 
     을 알 수가 없습니다. 하지만 promise를 사용하면 비동기에서 온 값이 promise 객체에 저장되기 때문에 코드 작성이 용이해집니다.
     
     자바스크립트에서 비동기를 처리할 때 callback과 promise를 사용하게 되는데 이 둘의 차이점을 그저 callback을 썼을 때는 callback 
     hell 때문에 가독성이 떨어지는 것 말고 더 명확하게 알기 위해서 정리를 합니다.

<br><br>

# 2. var, let const 의 차이점에 대하여 설명해주세요.

## A 
      Var:  중복 선언 가능. 재할당 가능.
      (변수를 유연하게 사용할 수 있지만, 기존에 선언해둔 변수의 존재를 잊고 재선언 하는 경우 문제가 발생할 수 있다.)
     
      let: 중복선언 불가. 재할당 가능. 
      
     const: 중복선언 불가. 재할당 불가. 

      
----
     
**📌Var:  함수레벨 스코프 (function level scope)**
      
![image](https://user-images.githubusercontent.com/102947585/208714263-7417098a-69b6-4d25-927e-254d4ccc7c39.png)

      (함수내에서 선언된 변수는 함수 내에서만 유효하고, 함수 내에서는 블록 내외부에 관계없이 유효하다. 함수 외부에서는 참조불가. )
     
<br><br>
     
**📌let / const: 블록레벨 스코프 (block level scope)**

![image](https://user-images.githubusercontent.com/102947585/208714498-8b268713-476a-4ea9-a71c-e60161af4fda.png)

     (함수, if절 외 for, while, try/catch 등 모든 코드블록 ({..}) 내부에서 선언된 변수는 코드 블록 내부에서만 유효함. 블록 외부부터 참조 불가. )
    

var, let, const 는  javascript의 변수선언 방식이다. 

보완하기 위해 ES6 부터 추가된 변수선언 방식이 let 과 const 이다. 

<br><br>

# 3. 호이스팅(hoisting)에 대해 설명해주세요

## A

      인터프리터가 변수와 함수의 메모리 공간을 선언 전에 미리 할당하는 것을 의미합니다.
      **인터프리터(interpreter, 문화어: 해석기)는 프로그래밍 언어의 소스 코드를 바로 실행하는 컴퓨터 프로그램 또는 환경**
      
      var로 선언한 변수의 경우 호이스팅 시 undefined로 변수를 초기화합니다. 반면 let과 const로 선언한 변수의 경우 호이스팅 시 변수를 
      초기화하지 않습니다.

<br><br>

**📌var 선언문 호이스팅**

![image](https://user-images.githubusercontent.com/102947585/208723979-b8e47c62-d18b-4c07-92c3-5b8d71e63663.png)

    변수 a가 선언되기 전에 참조시, 에러가 발생하지 않고 undefined가 출력된다. 이는 코드 실행 전에 자바스크립트 내부에서 미리 a변수를 선언하여 undefined로 초기화를 해두었기 때문이다. 

<br><br>

**📌함수선언문 호이스팅**

![image](https://user-images.githubusercontent.com/102947585/208724408-6e3127bd-591c-4913-b3df-f9ec43f4fb75.png)

    함수 선언문 또한 함수 선언 전 호출시 test를 출력한다.

<br><br>


**📌let / const  선언문 호이스팅**

![image](https://user-images.githubusercontent.com/102947585/208724502-8be604f7-0cef-4e5f-8b29-648fdf7ef115.png)

   let의 경우 변수 a가 선언되기 전에 참조하면 에러가 발생한다.

   var 변수선언은 변수선언과 동시에 초기화가 이루어지지만 let, const 변수는 선언만 해놓고 초기화는 하지 않는다.

   코드실행과정에서 변수 선언문을 만났을때, 초기화를 수행한다. 때문에 호이스팅은 발생하였으나 변수의 선언과 초기화 사이에 일시적으로 변수값을 참조할수 없는 구간인 
   TDZ(Temporal Dead Zone)에 빠졌기 때문에 보이는 현상이다.

<br><br>

**📌함수표현식 호이스팅**

![image](https://user-images.githubusercontent.com/102947585/208724760-db10bde1-9708-4cbf-945e-36e4d7e5c005.png)

   함수선언이 아닌 함수표현식에서 마찬가지의 이유로 에러가 발생하는 것을 확인할 수 있다.
 
<br><br>

# 4. 클로져(Closure)에 대해 설명해주세요