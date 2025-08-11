- SPA : ingle Page Application : Link <= 컴포넌트,  페이지를 호출.
	- link : 변경된 것만 refresh.
	- React, Vue, Anguler - Client Side Randering,  Json으로 서버에서 값을 받아온다, API Server.
- MPA : Multi {age Application : b <= 전체 페이지 호출
	- a 테그 : ancker tag : 전체 페이지.
	- JSP, Thymeleaf - Server Side Randering (WAS: Tomcat)

- useNavigate() : 이벤트가 발생할 때 특정 페이지 이동 ( location.href = "/"  ) <= 전체 페이지
	- 원하는 컴포넌트,  페이지만 호출.

- React router 설치  : npm install react-router-dom


- Router 세팅
	BrowserRouter : 리엑트의 모든 컴포넌트를 처리하는 곳에서 감싸줘야 함.
		ex) main.jsx, index.jsx
	Routes



- react-router-dom :  v6 기능
	1. Path Variable 사용 가능 : "127.0.0.1:3000/edit/:id", useParm() 에서 처리.
	2. Query String 사용 가능 : 
		"127.0.0.1:3000/edit2?id=1&mode=abc&name=홍길동", useSearchParms() 에서 처리
	3. useNavigate 사용 가능
		