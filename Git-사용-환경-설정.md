## 1. Git 설치
Git을 사용하려면 우선 Git SCM (Source Code Management)을 설치해야 한다. 

### Windows에 설치

공식 배포판은 [http://git-scm.com/download/win](http://git-scm.com/download/win)에서 다운로드하여 설치하면 된다.

### Mac에 설치

Mac에 Xcode Command Line Tools이 설치되어 있다면 터미널에서 'git'을 실행하는 것만으로 간단히 설치할 수 있다.  
좀 더 최신 버전의 인스톨러로 설치를 하려 한다면, Git 웹사이트에서 제공하는  
[공식 배포판](http://git-scm.com/download/mac)에서 다운로드하여 설치하면 된다.

### Linux에 설치

Linux에서 패키지로 Git을 설치할 때는 보통 각 배포판에서 사용하는 패키지 관리도구를 사용하여 설치한다. 
* Fedora에서 설치 : __$ sudo yum install git-all__
* Ubuntu에서 설치 : __$ sudo apt-get instal git-all__
* 그 외 다른 Unix 배포판에 설치하려면 http://git-scm.com/download/linux 에서 확인한다.

제대로 설치되었는지 확인하기 위해 __'윈도우키 + Q'__ 를 누르고 GitBash 라고 검색한 후 실행하면  
다음과 같은 윈도우가 뜨며, __git --version__ 입력 후 엔터를 쳐서 버전이 확인되면 정상적으로 설치된 것이다.  
윈도우 명령 프롬프트 cmd 창에서도 동일하게 확인 가능하다.

![doc1](https://user-images.githubusercontent.com/3771788/230291380-5f481691-1c21-4aa9-8933-c7a182d94ce3.png)

## 2. GitHub 계정 등록
[GitHub 공식 웹사이트](https://github.com/)에 방문해서 __[Sign up]__ 버튼을 클릭 후  
사용자 명, 이메일, 비밀번호를 입력하고, __[Create account]__ 를 클릭한다.

![doc2](https://user-images.githubusercontent.com/3771788/230291428-ab08c38c-c220-4556-b1cb-5702b864fdfa.png)

![doc3](https://user-images.githubusercontent.com/3771788/230291445-24d4f63e-59d8-4f50-b055-5bc048471023.png)

다음에 보이는 ‘Welcome to GitHub’ 페이지에서 질문에 대한 답변을 한 다음, __[Complete setup]__ 버튼을 클릭한다.  

![doc4](https://user-images.githubusercontent.com/3771788/230291489-be5ed5a3-35d6-462b-9cfe-3d988208d9cc.png)

받은 메일함에 다음과 같은 도착한 이메일을 클릭하여 __[Verify email address]__ 를 클릭하면, GitHub를 사용할 수 있는 상태가 된다.

![doc5](https://user-images.githubusercontent.com/3771788/230291521-732bbf9c-c386-46d2-843b-b55a86c20117.png)

## 3. 개발 환경 eGovFrame Perspective

개발 환경에서 __Window > Perspective > Open Perspective > Other > eGovFrame__ 을 선택한 후 __[Open]__ 버튼을 클릭한다.

## 4. 개발 환경에 Git 환경 설정
개발 환경에서 __'Ctrl + 3' 버튼 (맥OS는 'Command + 3')__ 을 클릭한 후 'Git'으로 검색, __'Git Repositories'__ 와 __'Git Staging'__ 을 선택한다.

![doc6](https://user-images.githubusercontent.com/3771788/230291548-34993090-5b28-43f5-8890-188ba2e8779b.png)

개발 환경에 다음과 같이 Git 관련 View를 확인한다.

![doc7](https://user-images.githubusercontent.com/3771788/230291571-1cf0aa11-f17e-4aee-95b0-72e1557c53cd.png)

