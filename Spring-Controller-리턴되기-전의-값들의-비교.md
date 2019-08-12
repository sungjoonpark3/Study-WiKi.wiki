    
***
### Controller에서 확인 해야 하는 것들
***
- 단순하게 URL만 변경해서 페이지를 로딩 할 순 없고 그 안에 리턴 되기 전에 
  해당 URL에 접근하기전에 로직 처리를 추가해서 페이지가 로드 되기전에 로직을 수행 한 후에 페이지가 로드 될 수 있도록 처리 해야한다. 

- 아래 두개의 소스 코드는 비교 코드 <model부분 참조> 
- 같은 페이지를 바라보지만 수행하는 로직이 달라서 View 부분에 보이는 화면이 다르다.

***

<img width="712" alt="스크린샷 2019-08-12 오전 10 58 56" src="https://user-images.githubusercontent.com/40480921/62842869-65f15b00-bcf0-11e9-8b83-74b15a926772.png">

***

<br/>

    @RequestMapping(value="/board/boardList.do")
    public String boardList(@ModelAttribute("boardVO") BoardVO boardVO, Model model) throws Exception{
                
        List<BoardVO> list = boardServiceImpl.selectBoardList(boardVO);
        
        model.addAttribute("list", list);
        
        return "board/boardList";
    }
<br/>

***

<img width="666" alt="스크린샷 2019-08-12 오전 10 58 42" src="https://user-images.githubusercontent.com/40480921/62842853-4ce8aa00-bcf0-11e9-8f49-f333adfc5751.png">

***

    @RequestMapping(value = "/", method = RequestMethod.GET)
    public String home(Locale locale, Model model) throws Exception{
 
        logger.info("home");
        
        List<MemberVO> memberList = memberService.selectMember();
        
        model.addAttribute("memberList", memberList);
 
        return "board/boardList";
    }
