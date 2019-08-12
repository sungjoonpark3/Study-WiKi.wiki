****
### Spring board css/jss 추가하기
****
<img width="322" alt="스크린샷 2019-08-12 오전 10 23 08" src="https://user-images.githubusercontent.com/40480921/62842211-82d75f80-bceb-11e9-88bf-d0de02ab0ff2.png">
***

***

1. 관리자 템플릿 다운로드

***

2. 해당 템플릿 내에서 css 파일 안에  -> bootstrap.min.css /bootstrap.css  두개 파일을 import
    - (import 안될 시에는 강제로 끌어다가 import 해주면 OK!)

***

3. spring->appServlet->servlet-context.xml 파일로 이동해서 경로 설정 하기
   - 경로는 아래와 같다.
     <!-- css/js추가영역 -->
    - <_resources mapping="/resources/**" location="/resources/" />
    - <_resources mapping="/css/**" location="/css/"/>
    - <_resources mapping="/js/**" location="/js/"/>

***
4. 해당 .jsp파일/html 파일에 적용하는 방법

***
[적용 된 이미지]<br/>
<img width="449" alt="스크린샷 2019-08-12 오전 10 39 58" src="https://user-images.githubusercontent.com/40480921/62842488-9e436a00-bced-11e9-91b3-b61350635939.png">

***
5. 나머지 table 및 기타 css 적용하는 부분은 bootstrap 를 참고해서 적용<br/>
[참고URL]:https://getbootstrap.com/docs/4.0/components/buttons/
***


 


