# Flutter Plugin 만들기
### 0. 플러터 플러그인이란?
### 1. 플러터 개발 환경 셋팅
> 플러터를 설치하고 개발 환경을 구축합니다.
1. Flutter SDK 설치 및 환경변수 설정
2. Flutter doctor 실행
3. Android 에뮬레이터 / iOS 시뮬레이터 설정
4. 에디터 설정<br/>Android Studio, IntelliJ, VS Code 에디터 플러그인을 설정합니다.<br/>

**1. Flutter SDK 설치 및 환경변수 설정**
> 운영체제에 적합한 플러터를 설치합니다. (Windows, macOS, Linux)<br/>
> Flutter 명령을 실행하기 위한 Path 환경 변수를 추가합니다.

**Windows**<br/>
1. 설치 번들을 다운로드하여 Flutter SDK의 최신 stable 릴리즈를 다운로드합니다.
2. zip 파일의 압축을 풀고 `flutter`를 원하는 설치 위치에 놓습니다. (예시. `C:\src\flutter`)
3. 시작 검색 표시줄에서 env를 입력하고 계정에 대한 환경 변수 편집을 클릭후 사용자 변수 아래 Path 항목을 체크합니다.
   - 항목이 있는 경우 기존 값에서 구분 기호 `;` 로 `flutter\bin`을 사용할 전체 경로를 추가합니다.
   - 항목이 없는 경우 사용자 변수 `Path` 에 전체 경로를 값으로 사용합니다.

**macOS**<br/>
1. 설치 번들을 다운로드하여 Flutter SDK의 최신 stable 릴리즈를 다운로드합니다.
2. 다음 예시처럼 원하는 위치에 압축을 풉니다.
```
       $ cd ~/development
       $ unzip ~/Downloads/flutter_macos_v1.9.1+hotfix.5-stable.zip
```
3. `flutter` 도구를 `path`에 추가합니다.
```
       $ export PATH="$PATH:`pwd`/flutter/bin"
```
4. 선택적으로, 개발 바이너리를 사전에 다운로드합니다.
```
       $ flutter precache
```

**Linux**<br/>
1. 설치 번들은 다운로드하여 Flutter SDK의 최신 stable 릴리즈를 다운로드합니다.
2. 다음 예시처럼 원하는 위치에 압축을 풉니다.
```
       $ cd ~/development
       $ tar xf ~/Downloads/flutter_linux_v1.9.1+hotfix.5-stable.tar.xz
```
3. `flutter` 도구를 `path`에 추가합니다.
```
       $ export PATH="$PATH:`pwd`/flutter/bin"
```
4. 선택적으로, 개발 바이너리를 사전에 다운로드합니다.
```
       $ flutter precache
```
### 2. 플러그인 템플릿 만들기
플랫폼 별 API를 호출하는 패키지를 개발하려면, 플랫폼 API를 호출할 플러그인 패키지를 개발해야 합니다.<br>
플러그인 패키지는 다트 플랫폼 채널 ```MethodChannel```을 사용하여 플랫폼에 연결되고, 연결된 플랫폼에서 각각 Android(Java 또는 Kotlin),  iOS(Object-c 또는 Swift)코드로 구현합니다.
플랫폼 별 API를 호출하는 패키지를 개발하려면, 플랫폼 API를 호출할 플러그인 패키지를 개발해야 합니다.

플러그인 패키지는 다트 패키지의 특별한 버전으로,

플랫폼 채널을 사용하여 플랫폼에 각각 연결되고, 연결된 플랫폼에서 각각 android(Java 또는 Kotlin), 또는 ios(Object-c 또는 Swift)코드로 로 각각 구현합니다. 



#### 1. 플러그인 생성

플러그인 패키지를 작성하려면 다음 것을 권장 합니다.

> flutter create --template=<템플릿옵션> --org <패키지명> <프로젝트 명>*


<img width="831" alt="스크린샷 2019-10-19 오후 1 53 20" src="https://user-images.githubusercontent.com/18343294/67137960-e1830180-f277-11e9-8e62-4eeba9829335.png">

- ```--template 또는 -t```: 프로젝트의 타입을 설정합니다.
  - app(default) : 플러터 어플리케이션
  - pakage : 다트코드가 포함된 플러터 패키지 생성
  - plugin : 플랫폼 api를 호출할 dart api를 포함한 프로젝트 생성 (추천)
- ```--org```: 프로젝트 패키지명을 역도메인 이름으로 구성하고 싶으면 작성합니다. android 패키지와 ios 번들도 공통으로 작성됩니다.
- ```-i 또는 --ios-language``` : ios 플랫폼 언어 선택 (objc 또는 swift(default))

- ```-a 또는 --android-language``` : android 플랫폼 언어 선택 (java 또는 kotlin(default))

추가적인 정보는 ```flutter create --help``` 명령어로 확인할 수 있습니다.



#### 2. 패키지 구조

- /lib/xxx.dart : 플랫폼을 호출하는 플러그인 Dart API.

- /example/main.dart : 플러그인 사용법을 보여주는 flutter 예제 앱 코드

- android/src/main/java/com/example/hello/ : 플러그인 API의 Android 구현 

- ios/Classes/ : 플러그인 API의 iOS구현 
### 3. 네이티브 기능 구현(MethodChannel, EventChannel 예제 & 설명 2명)

### 4. 플러그인 배포하기(+ homepage, description, author 내용)
1. pubspec.yaml 파일로 이동
2. pubspec.yaml 파일에 homepage, description, author, version 작성
    - homepage : 플러그인 코드 저장소
    - description : 플러그인 간략 설명
    - author : 플러그인 개발자(작성자) 이름 및 이메일 ex) Gildong Hong<<Gildong@gmail.com>>
    - version : 플러그인 버전
3. CMD 혹은 Terminal 에서 Flutter Project 위치로 이동
4. ``` flutter pub pub publish --dry-run ```
5. ``` flutter pub pub publish ```

### 5. 플러그인 업데이트 
플러그인 업데이트는 플러그인 배포와 같은 방식으로 진행됩니다.  
1. CMD에서 Flutter Project 위치로 이동하기
2. ``` flutter pub pub publish --dry-run ```
3. ``` flutter pub pub publish ```   
cf)   :scream: 만약 변경된 사항이 업데이트되지 않는다면, 버전 번호를 바꾸어주세요!  
(Flutter Plugin Project Root Directory의 pubspec.yaml 파일에 있습니다.)

### 6. Score 높이기
##### Score 감점 당하지 않는법.
#### 1. description
<img width="785" alt="스크린샷 2019-10-17 오후 8 57 17" src="https://user-images.githubusercontent.com/46750574/67006889-1c265600-f121-11e9-810a-7bceaad59535.png">

* pubspec.yaml 에서 description이 없거나 혹은 너무 짧거나 긴 경우에 점수가 감점

#### 2. documents API
<img width="686" alt="스크린샷 2019-10-17 오후 8 58 26" src="https://user-images.githubusercontent.com/46750574/67006888-1c265600-f121-11e9-9cba-11cb3fd13909.png">

* 플러그인에 대한 코드를 외부 유저들의 가독성을 높여줄 수 있게 주석을 작성하지 않으면 감점

#### 3. pre-release
<img width="717" alt="스크린샷 2019-10-17 오후 8 57 58" src="https://user-images.githubusercontent.com/46750574/67006887-1b8dbf80-f121-11e9-8dbe-cc13e8ed424c.png">

* 해당 요인은 버전이 stable하지 않은 버전일 경우, 생기는 감점요인

#### 4. 0.0.*
<img width="709" alt="스크린샷 2019-10-17 오후 8 57 38" src="https://user-images.githubusercontent.com/46750574/67006886-1b8dbf80-f121-11e9-99b2-e7aef56b6836.png">

* 플로터 버전이 0.0.* 인 경우에 생기는 감점요인

#### 5. example
<img width="708" alt="스크린샷 2019-10-17 오후 9 12 59" src="https://user-images.githubusercontent.com/46750574/67008047-a8397d00-f123-11e9-8fbc-c6a17e9f683c.png">

* example 의 짧은 demo 를 보여주지 않은 경우 생기는 감점요인