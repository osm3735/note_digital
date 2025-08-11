jar - Tomcat 내장 O
war -  내장 X

- DTO: 계층 간(Controlelr, View, Business Layer) 데이터 교환을 위한 Java Bean
	- setter, getter

- Repository : DAO, ORM
	- DAO Data Access Object : DB Table  에 직접 접근하는 객체
		- Client -> Controller ->  DTO -> DAO -> DB Table
	- ORM : 자바의 객체를 DB의 테이블과 연결하는 기술, MyBaties, JPA
		method 를 사용해 DB 의 테이블에 객체를 보낸다.

- JPA Repository 에서 상속 받아오는 메소드
	- findAll() : select * from question
	- findById() : select * from question where id = 1;
	- save() : insert, update 
	- delete() : delete
- @Autowired
	- Ioc 컨테이너에 등록된 객체를 자동으로 수입 : DI
	- 