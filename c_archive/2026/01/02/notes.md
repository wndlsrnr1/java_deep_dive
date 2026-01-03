오디오 저장 주고
SessionRecording 
audioFilePath
Session과 1:1 관계

Minutes Entity
summary
fullContent

mintues 뚜샤쇼
Session? 

OK? 

그러면 뭘 만들어야 하지? 

1. refactoring -> filepath를 받도록 
2. FilesotrageService
3. session id가 있다면? 없다면 생성. 


현재 구현해야하는것 step by step으로 하자면? 

session id를 받아서 mintues 생성하기
sessionid가 없다면? session 새로 생성하기

session은 리팩토링해야함 fileservice 이용하도록

그래서 업로드 요청 받음.

그리고 저장 끝. 

여기 까지 endpoint 한개

그리고 template을 받아서 

그것에 따라서 정보를 만들어야함

만들 정보는 template에 따라서 만들어야함. 

template id 가져오기

template 정보에 따라서 ai로 요청하기 

여기에서는 구조 다시 설계해야함. OK 

일단 오디오파일 업로드부터 만들기