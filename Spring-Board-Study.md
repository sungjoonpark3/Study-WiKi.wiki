
***
### Spring 전체적인 구조

***

- View : 화면 표현 구현

- Controller : 화면에서 요청한 URL을 사용하여 매핑하는 역할

- Service : 비즈니스 로직, 기능적인 부분을 구현하는 곳

- DAO : 데이터 처리를 담당, 하나의 DAO는 하나의 테이블과 연결지어져서 데이터가 처리된다.

***
### SqlSession Template 
- 기본적인 트랜잭션 관리나 쓰레드 처리의 안정성을 보장
- DB의 연결과 종료를 관리(개발자가 직접적으로 트랜잭션관리를 하는 작업을 줄여준다)

***

***
조회 리스트를 만들때 생각 할 수 있는 개인적인 순서부분
***


- mapper 작성
- mybatis-config.xml vo클래스 및 typeAliases 태그를통해 vo를 추가
- VO,DAO 클래스를 생성->VO는 DB에서 가져온 데이터를 전달 또는 화면에서 온 데이터를 디비로 전달하는 역할
- VO에 Setter/Getter 메소드 생성 
- DAO에 인터페이스 작성(public List<MemberVO> selectMember() throws Exception;) 
- mapper에 쿼리문 작성
-     <select id="selectMember" resultType="memberVO">
-        SELECT ID, PW ,NAME FROM TEST
-     </select>
- MemberDAOImpl에 SqlSession을 주입받고 memberMapper.xml에 등록된 쿼리문실행
- @Repository
- public class MemberDAOImpl implements MemberDAO {
-    @Inject
-   private SqlSession sqlSession;
    
-    private static final String Namespace = "com.example.mapper.memberMapper";
    
-    @Override
-    public List<MemberVO> selectMember() throws Exception {
 
-    return sqlSession.selectList(Namespace+".selectMember");
- }
->위의 작업을 한 후에는 root-context.xml에 빈을 등록해준다.
- <context:component-scan base-package="com.example.dao"></context:component-scan>
- Service를 만들어서 동일하게 root-context.xml에 등록해준다(스캔).
- 마지막으로 컨트롤러를 선언해서 사용한다.
 








