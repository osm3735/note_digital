
- Ioc 컨테이너에 Bean(객체) 등록 어노테이션
	@Component : 일반 클래스 Bean 등록.
	@Controller : Controller 클래스를 Bean 등록.
	@Service : Service 클래스를 Bean 등록.
	@Repository : Repository 클래스를 Bean 등록.

- DI : Dependency Injection : 독립성 주입, Ioc Container의 빈(객체)를 변수에 주입
	@Autowired : 타입을 가져와 주입. Test 코드에서 사용.
	@RequiredArgsConstructor : 생성자 주입 (보안 강함), 클래스에서 선언.
	private finial QuestionRepository

- Controller  역할
	Client 요청을 받는다 -> 비즈니스 로직 처리  -> view 페이지로 throw.

MVC  모델 처리
```mermaid
graph LR;
	client --> Controller;
	Controller --> Service;
	Service --> Repository;
	B("Repository") --> Entity;
	Entity --> DB;
```

- Service : Controller  에서  Repository 를 접근할 경우, 보안 이슈 발생.
- Controller  에서 직접 비즈니스 로직을 구현할 경우, 중복 코드가 많이 발생할 수 있다.
- Service :  비즈니스 로직을 구현하면 중복 코드와 보안 이슈를 해결 가능하다.
- 유지 보수 쉽게 가능.


