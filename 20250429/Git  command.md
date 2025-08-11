-  git clone "주소" :  원격 repository로부터 모든 폴더 및 파일을 로컬에 갖고 오는 것.
### Branch
- 기본 branch : main 
- 테스트 : 특정 시점의 커밋된 정보를 확인.
- git branch dev1 : 메인 브렌치를 그대로 복사하여  dev1으로 생성.
- git checkout  + hash:
	- 특정 커밋 시점으로 이동 가능.
	- 시행 시, 브렌치가 망가진다.
- git branch -D dev1 :  dev1 branch 삭제, 해당 브랜치에 접속시 삭제 안됨.
```
git branch dev1
git checkout dev1
git commit [commit hash]
git checkout main
git branch -D dev1
```

#### Readme.md
- 프로젝트를 설명하는 Markdown 파일
- 프로젝트의 최상단 루트 폴더에 위치한다.

#### Gitignore.io
- Github 에 전송할 필요가 없는 파일까지 전송하는 것을 막는다.
- OS + IDE + 개발 언어.
- 프로젝트의 최상단 루트 폴더에 위치한다.
- ``*.tmp, *.swap`` 파일 등 소스 코드와 관련 없는 내용의 파일은 제외.
```
git commit -m .gitignore
```
