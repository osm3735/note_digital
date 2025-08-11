- Web img  link  확장자
	.jpg .png .gif 만 link 로 사용 가능.

- CSS 구성
	- 선택지 Selevtor :
	- 속성
	- 속성값(value) 

-  CSS  스타일
	1. 인라인 스타일 시트 : HTML 테그 내부에  CSS를 적용, 간단하게 처리.  우선순위가 높다.
	2. 내부 스타일 시트 : HTML 문서에 적용, head 블럭에 ``<style> css </style>`` 
	3. 외부 스타일 시트 : 외부 파일(``*.css``)에 적용. 

- css 중복 적용한 경우 우선 순위
	css 는 기본적으로 스타일이 부모에서 부터 상속, 누적되어 적용된다.
	중복 항목이 있는 경우, 아래 순서대로 우선 순위가 적용된다.
		0. !important
		1. 인라인 스타일
		2. 내부 스타일
		3. 외부 스타일
		4. 기본 브라우저 스타일0


- class id selector
	- class selector :  각 태그 내에서 class="깂",  ``.값``으로 불러야함.
		- 페이지 내에서 중복 해서 작동함.
	- id selector : 각 태그 내에서 id="값",  ``#값``으로 불러옴.
		- 페이지 내에서 고유한 값으로 처리함.


- alt + shift + 이렛쪽 화살표
- alt + shift + f