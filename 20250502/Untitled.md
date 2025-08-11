**블록 요소 (Block Element)**

특징
- 한 줄 전체(가로폭 100%)를 차지하며, 항상 줄 바꿈이 일어남
- width, height, margin, padding 등 크기와 공간 조절이 가능함
- 내부에 다른 블록 요소나 인라인 요소를 포함할 수 있음
- 내부에 다른 블록 요소나 인라인 요소 포함 가능

- 대표 태그: `<div>`, `<p>`, `<h1>`~`<h6>`, `<ul>`, `<li>`, `<header>`, `<footer>`, `<section>`, `<form>`, `<table>` 등.
  

**인라인 요소 (Inline Element)**

특징:  
- 줄 바꿈 없이 한 줄에 나란히 배치됨 (줄 바꿈이 발생하지 않음)  
- width, height 설정 불가  
- margin, padding은 좌우만 적용됨 (상하 제한 있음)  
- 자신이 가진 콘텐츠 크기만큼만 공간을 차지하고, 옆에 다른 요소가 올 수 있음
- width, height, margin(상하), padding(상하) 등 크기 조절이 불가능함
- 내부에 다른 인라인 요소만 포함 가능(블락 요소는 포함할 수 없음.

- 대표 태그: `<span>`, `<a>`, `<img>`, `<input>`, `<label>`, `<strong>`, `<em>`, `<button>`, `<textarea>`, `<select>` 등

**인라인-블록 요소 (Inline-block Element)**
- 인라인처럼 한 줄에 나란히 배치되지만, 블록처럼 width, height 등 크기 조절 가능
- 대표 태그: `<img>`, `<input>`, `<button>` 등, 또는 CSS에서 `display: inline-block;` 사용

| 구분        | 줄바꿈    | 크기 조절 (width/height)    | 대표 태그 예시            |
| --------- | ------ | ----------------------- | ------------------- |
| 블록 요소     | O      | O                       | div, p, h1~h6, ul 등 |
| 인라인 요소    | X      | X                       | span, a, img 등      |
| 인라인-블록    | X      | O                       | img, input 등        |

**참고:** CSS `display` 속성으로 요소의 성격을 변경할 수 있음 (`display: block`, `display: inline`, `display: inline-block`)