## Prerequisites

1. [Flutter 이해하기](https://github.com/flutter-moum/flutter-moum/wiki/Flutter-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)
2. [Flutter Contribution 환경 이해하기](https://github.com/flutter-moum/flutter-moum/wiki/Flutter-Contribution-%ED%99%98%EA%B2%BD-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)
3. [Git과 GitHub 이해하기](https://github.com/flutter-moum/flutter-moum/wiki/Git%EA%B3%BC-GitHub-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0)
4. [개발 환경 세팅하기](https://github.com/flutter-moum/flutter-moum/wiki/%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85%ED%95%98%EA%B8%B0)

## 작업 순서

1. [Flutter 소스코드](https://github.com/flutter/flutter) Fork 뜨기
2. 자신의 포크에서 git clone 받기
3. 환경변수에 flutter/bin 경로 추가하기 (터미널 아무 곳에서나 flutter 명령어 사용하기 위해)
4. ```cd flutter```
5. ```git remote add upstream https://github.com/flutter/flutter.git```
6. ```flutter update-packages``` (실패하면 ```git fetch upstream```로 최신 레포를 다시  땡겨오고 다시 시도)
7. ```git push origin```, ```git checkout origin/master -b <name_of_your_branch>```로 로컬에 새 브랜치 생성
8. 커밋하기 전에 현재 로컬 프로젝트에서의 자신의 user.name과 user.email이 맞는지 확인
  (1) ```git config user.name```
  (2) ```git config user.email```
9. 로컬 브랜치에서 코드 수정 및 commit (git commit ...)
10. ```flutter analyze --flutter-repo```로 Style Guide에 준수하지 못한 부분이 있는지 체쿠
11. 테스트를 추가했다면(e.g. flutter/test/material/tabs_test.dart) ```flutter test test/material/tabs_test.dart```로 테스트가 모두 통과하는지 체쿠
12. ```git push origin```
13. 자신의 포크 레포에 돌아가보면 풀리퀘 날릴거냐? 라는 새로운 팝업이 보일거임. 클릭해서 고고!