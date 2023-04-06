## 1. 수정된 소스를 내 로컬 저장소에 commit

표준 프레임워크 개발 환경에서 소스를 수정하면, Package Explorer 의 수정된 파일명 좌측에  
![doc1](https://user-images.githubusercontent.com/3771788/230294917-7323fa10-d586-4bb1-a25b-b56547d10f25.png) 처럼 '>' 문자가 표시된다. Git Staging View의 Unstaged Changes에도 표시된다.

![doc2](https://user-images.githubusercontent.com/3771788/230294978-6d45cd7a-9c85-4c41-87d7-054a3334c27a.png)

내 로컬 저장소로 commit 하기 위해 Git Staging View의 Unstaged Changes 의 수정된 파일을 선택 후  
![doc3](https://user-images.githubusercontent.com/3771788/230295016-2b37f09d-628a-4284-bfd4-c6f43c6c202a.png) 클릭 또는 Staged Changes로 드래그 앤 드롭 하면 다음과 같이 선택한 파일명 앞의 아이콘이 바뀌며 Staged Changes 에 추가된 것을 알 수 있다.

Commit Message 란에 작업 내용을 작성 후 __[Commit]__ 또는 __[Commit and Push...]__ 버튼을 클릭한다.
Commit 은 내 로컬 저장소로 반영하는 것이고, Commit and Push는 내 로컬 저장소와 내 원격 저장소에 동시에 반영하는 것이다.  
내 로컬 저장소로 Commit만 해 놓았다가, 내 원격 저장소로 한번에 Push할 수도 있다.

## 2. 수정된 소스를 내 원격 저장소로 Push

수정된 소스를 로컬 저장소로 Commit 한 후 바로 내 원격 저장소로 Push 하려면 Commit Message를 입력한 후 __[Commit and Push...]__ 버튼을 클릭한다.  
다음과 같이 원격 저장소를 확인 하는 대화창이 표시되며 __[Preview >]__ 버튼을 클릭한다.

![doc4](https://user-images.githubusercontent.com/3771788/230295095-d2a2d9f7-39d6-456a-8ff0-2d865ff69694.png)

Push Confirmation 창에서 내용을 한번 더 확인하고, __[Push]__ 버튼을 클릭한다.

![doc5](https://user-images.githubusercontent.com/3771788/230295116-266bf780-ef45-4240-b6d9-12095b0516b5.png)

GitHub 사이트의 내 원격 저장소에 commit 한 내용을 확인할 수 있다.

![doc6](https://user-images.githubusercontent.com/3771788/230295155-915d8a00-ae91-4d32-afc6-2139b406458e.png)

## 3. 원본 원격 저장소에 반영 요청 (Pull Request)

표준 프레임워크 원격 저장소(Upstream)에 나의 수정 사항을 반영 요청하기 위해, 내 원격 저장소의 
__[Pull Request]__ 를 클릭한다. 

다음과 같이 내가 수정한 내용을 확인 후 __[Create pull request]__ 녹색 버튼을 클릭한다.

![doc7](https://user-images.githubusercontent.com/3771788/230295298-c046e881-4db2-435f-ae23-bad438d9635f.png)

Pull request 요청 내용을 작성 후 __[Create pull request]__ 버튼을 클릭한다.

![doc8](https://user-images.githubusercontent.com/3771788/230295317-3e324363-1e3d-4a2b-b65f-ccc84c45c6f7.png)

표준 프레임워크 원격 저장소로 나의 Pull request가 요청되었음을 확인 할 수 있다.

![doc9](https://user-images.githubusercontent.com/3771788/230295335-900b6a0d-f0c2-4c9f-96ca-2433bf83196d.png)

## 4. Pull request 이후 검토 내용 확인

* 검토 내용 확인
표준 프레임워크 센터에서 작성한 검토 내용은 나의 받은 이메일함에서 확인 할 수 있다.

![doc10](https://user-images.githubusercontent.com/3771788/230295368-598fcd96-3cd7-46c2-9336-d6ddda7f2bb0.png)

* 원본 원격 저장소 브랜치에 병합 확인
표준프레임워크 원격저장소 브랜치에 병합되면, 다음과 같이 수신된 이메일로 확인할 수 있다.

![doc11](https://user-images.githubusercontent.com/3771788/230295391-4729ed2d-e7e8-4e22-bc53-a105b0204026.png)

## 5. 표준 프레임워크 원격 저장소와 최신 버전 동기화

시간이 흐르면서 원본 원격 저장소는 여러 개발자들로부터 Pull Request를 받아 브랜치에 병합하게 되면,  
내 로컬 저장소의 소스들과 달라지기 때문에 원본 원격 저장소의 최신 commit을 내 로컬 저장소에 반영해야 한다.

  #### 1. 개발 환경에 표준 프레임워크 원본 원격 저장소 추가
  개발 환경에 표준 프레임워크 원본 원격 저장소를 추가하기 위해 Git Repositories 창에서 Remote를 선택하고,  
  마우스 우클릭하여 __'Create Remote...'__ 선택한다.

  ![doc12](https://user-images.githubusercontent.com/3771788/230295449-20c8fc41-6ecc-488a-9c33-db68e8d5990f.png)

  Remote name을 입력, Configure fetch 선택 후 __[Create]__ 버튼을 클릭한다.  

  ![doc13](https://user-images.githubusercontent.com/3771788/230295529-9a5db920-2a94-4820-8a9d-f1539940f49e.png)

  Configure Fetch 다이얼로그 창에서 __[Change...]__ 클릭 후 표준 프레임워크 원본 원격 저장소 URL을 입력하고 [Finish]를 클릭한다.  
  Configure Fetch 창에서 __[Save]__ 를 클릭한다.

  ![doc14](https://user-images.githubusercontent.com/3771788/230295575-f91a1e99-7994-4d4c-9278-0c6e99511b52.png)

  ![doc15](https://user-images.githubusercontent.com/3771788/230295619-0db766b4-b045-4a8f-af56-0a54590a902f.png)

  ![doc16](https://user-images.githubusercontent.com/3771788/230295641-a8d0be7c-e2c8-46af-ae61-dcb59211c603.png)

  #### 2. 표준 프레임워크 원격 저장소로부터 최신 commit Pull

  표준 프레임워크 원격 저장소로부터 최신 commit를 가져오기 위해서 Package Explorer에서 프로젝트를 선택 후  
  마우스 우클릭하여 Context 메뉴에서 __Team > Pull...__ 메뉴를 선택한다. Remote를 표준프레임워크 원본 원격 저장소로 선택한 후 __[Finish]__ 를 클릭한다.

  ![doc17](https://user-images.githubusercontent.com/3771788/230295693-b37e723e-6cb3-4a1d-9094-f549542a6e4d.png)

  ![doc18](https://user-images.githubusercontent.com/3771788/230295725-a080c7fc-5b89-48f0-881a-649b59688a76.png)

  #### 3. Conflict 해결

  표준 프레임워크 원격 저장소로부터 최신 commit를 가져오기(Pull) 한 후 Conflict가 발생하는 경우엔   
  ![doc19](https://user-images.githubusercontent.com/3771788/230295773-838e83ce-b051-4727-8aa5-2857cb5a8d13.png) 처럼 빨강색 아이콘이 표시된다.  
  Git Staging View에서 Conflict 발생 파일을 선택 후 마우스 우클릭, Compare with index 메뉴를 선택한다.  
  Staged 파일 내용과 로컬 파일을 비교할 수 있도록 에디터 영역이 구성되며, 이를 참조하여 로컬 파일을 수정 및 테스트를 거쳐 가며 Conflict를 해결한다.

  ![doc20](https://user-images.githubusercontent.com/3771788/230295926-39afc1ea-7ad6-4559-a6bb-3ff43a8bb2f2.png)

  ![doc21](https://user-images.githubusercontent.com/3771788/230295944-c00e8c66-2b62-4f96-b6cc-fc580c67bb0b.png)

  #### 4. 내 원격 저장소로 Push

  내 로컬 저장소는 표준프레임워크 원격 저장소와 동기화 되었지만, 내 원격 저장소는 아직 반영이 되지 않은 상태이기 때문에 Push 하게 되면
원본 원격 저장소와 Forked 된 내 원격 저장소와 일치 된다.

  이후 개발 작업도 제 [3절](https://github.com/eGovFramework/egovframe-template-simple-backend/wiki/%EA%B0%9C%EB%B0%9C-%EC%9E%91%EC%97%85-%ED%9B%84-Push,-Pull-Request,-%EB%8F%99%EA%B8%B0%ED%99%94#3-%EC%9B%90%EB%B3%B8-%EC%9B%90%EA%B2%A9-%EC%A0%80%EC%9E%A5%EC%86%8C%EC%97%90-%EB%B0%98%EC%98%81-%EC%9A%94%EC%B2%AD-pull-request), [4절](https://github.com/eGovFramework/egovframe-template-simple-backend/wiki/%EA%B0%9C%EB%B0%9C-%EC%9E%91%EC%97%85-%ED%9B%84-Push,-Pull-Request,-%EB%8F%99%EA%B8%B0%ED%99%94#4-pull-request-%EC%9D%B4%ED%9B%84-%EA%B2%80%ED%86%A0-%EB%82%B4%EC%9A%A9-%ED%99%95%EC%9D%B8)을 반복하면 된다.

  
