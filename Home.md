# Flutter Plugin 만들기
### 0. 플러터 플러그인이란?
### 1. 플러터 개발 환경 셋팅
### 2. 플러그인 템플릿 만들기 - 만들어진 프로젝트의 트리 설명도 필요
>  작성예정
1. 플러그인 생성 (터미널에서 생성)
2. 플러그인 생성 (안드로이드 스튜디오에서 생성)
3. 플러그인 트리 구조 설명
    - /lib/xxx.dart , /example/main.dart
    - 안드로이드 (java or kotlin)
    - IOS (object-c or swift)
### 3. 네이티브 기능 구현(MethodChannel, EventChannel 예제 & 설명 2명)
### 4. 플러그인 배포하기(+ homepage, description, author 내용)
### 5. 플러그인 업데이트 
플러그인 업데이트는 플러그인 배포와 같은 방식으로 진행됩니다.  
1. CMD에서 Flutter Project 위치로 이동하기
2. ``` flutter pub publish --dry-run ```
3. ``` flutter pub publish ```   
cf)   :scream: 만약 변경된 사항이 업데이트되지 않는다면, 버전 번호를 바꾸어주세요!  
(Flutter Plugin Project Root Directory의 pubspec.yaml 파일에 있습니다.)

### 6. Score 높이기
