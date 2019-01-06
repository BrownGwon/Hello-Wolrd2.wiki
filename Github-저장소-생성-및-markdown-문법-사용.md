## Github 저장소 생성 및 Eclipse 연동하기

- Github 이란?
  - Local PC에서 프로그래밍한 코드를 Github이라는 저장소에 보관할수 있게 만들어 놓은 인터넷 저장소 
  - 나의 프로젝트를 공유 및 관리할수 있으며 오픈소스로 개방 및 개인적으로 이용할수 있으며 마크문법을 통해 
    문서 페이지도 작성가능 (현재 작성한 문서도 Github에서 제공한 Markdown 문법을 통해 작성)


## Eclipse 생성된 프로젝트 Gibhub과 연동하기 
1. Github와 연동할때 Loacl PC의 저장소를 만드는 방법
  - 좌측 Project 우측 클릭 -> Team ->  Share Project -> 창 화면에 USE or Create repository 클릭 (Local 저장하는것) 
    -> 하단 Hello World 클릭 -> Create Repository -> Finish  
    
2. Github와 eclipes 연동하여 Github에 코드 및 업데이트 하기
  - 좌측 Project 우측 클릭 -> Team ->  Add to Index -> 프로젝트 우측 클릭 -> Commit (Local PC에 저장하는것)
    -> 혹은 Commit후에 Push Branch "master"(Github저장소로 소스코드를 보내는 것) 클릭 -> 화면에 URI : Gibhub에 등록된
    저장소 URL 복사 후 삽입 (항상 코드를 작성한 후에 Github에 보낼려면 Run을 한 후에 Push Branch 에서 Commit 메세지를 작성해
    줘야  됨 아니면 Github저장소로 전송이 안됨) 
    추가로 하단에 Git Staging 창 -> Staged Changes에 있는 파일 -> Unstaged Changes 드래그 후에 - Commit and push 누르면
    코드 업데이트 됨 (반드시 Commit 메세지는 작성해야됨) 
