## context API & redux 차이

Context API를 사용해서 글로벌 상태를 관리 할 때에는 일반적으로 기능별로 Context를 만들어서 사용하는 것이 일반적입니다. 

반면 Redux에서는 모든 글로벌 상태를 하나의 커다란 상태 객체에 넣어서 사용하는 것이 필수입니다.


## props 와 state 차이

 props 는 (함수 매개변수처럼) 컴포넌트에 전달되는 반면 state 는 (함수 내에 선언된 변수처럼) 컴포넌트 안에서 관리

##key props 사용이유

Key는 React에서 element list를 만들 때 포함해야 하는 문자열 속성으로, 어떤 항목을 변경, 추가 또는 삭제할지 식별하는 것을 돕는다.
 key값이 없는 element로 이루어진 트리에서 새로운 element가 추가될 경우, React는 <ul>의 모든 자식요소를 다시 변경하므로 비효율적이고 성능이 좋지 않다.