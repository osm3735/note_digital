- npm install --global yarn


#### React Project 생성
- npx create-react-app myapp1
- npm create vite@latest my-app3
#### 프로젝트 실행
- npm run 
- npm run dev


- App.js - 컴포넌트 : 자주 쓰는 코드를 재사용하기 위함. 
	- return : jsx 문법. (함수형 컴포넌트를 사용.)

```javascript
function App() {
  // 자바스크립트 코드
  return (
    <div>
       {/*JSX*/}
       Hello
    </div>
  );
}

export default App;
```
- rfce : 함수형 컴포넌트 자동 코드 생성.
- rafce : 화살표 함수로 컴포넌트 생성.

JSX 주의 사항
1. 최상위 테그(element)는 반드시 하나로 묶어져야한다.
2. 중괄호 내부는 자바스크립트 표현식만 가능하다.
3. 숫자, 문자열, 배열 값만 렌더링 됨.
4. 반드시 모든 테그는 닫아 져야 한다.
5. 리턴(return) 은 소괄호로 처리 해야 하고 한 라인으로 들어갔을 때는 생략해도 된다.
6. 리턴에 들어가는 코드가  jsx, body 에 출력되는 블럭이다.
7. jsx 블럭에서는 if, for 문을 사용할 수 없다. 삼항연산자, AND, OR 등 사용 가능.
8. 클레스 이름을 부여할 때 :  class="이름", classname="이름" ( JSX )
9. 인라인 스타일 적용시 :  style={{ 스타일 적용 }}

Props : 컴포넌트 사이로 데이터를 전송.
1. 단방향이다. 부모 컴포넌트에서 자식 컴포넌트로 전송 ( 자식 → 부모 (X))
2. 자식 컴포넌트는 읽기용이다.
3. 컴포넌트의 재사용을 높힌다.

useState :  리엑트에서 제일 많이 사용하는 훅.