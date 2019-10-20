# Flutter Plugin 만들기
### 0. 플러터 플러그인이란?
> 플러터 플러그인은 네이티브 코드(Android : Kotlin or Java / iOS : swift or object-C)를 사용할 수 있도록 포장 해놓은 것입니다.

![Untitled1](https://user-images.githubusercontent.com/9532432/67140588-e30ff200-f296-11e9-9df0-4d1eb37afb3f.png)

플루터 앱의 디렉토리 구조를 보면, Dart 코드가 있는 lib 디렉토리 뿐만 아니라 android, ios 디렉토리가 있는 것을 확인하실 수  있습니다. 이들은 각 플랫폼의 호스트를 포함하고 있으며, 이 네이티브가 컴파일된 Dart 프로젝트를 실행시킬 것입니다. 

아래의 그림에서 작동 방식을 확인할 수 있습니다.

![Untitled](https://user-images.githubusercontent.com/9532432/67140557-afcd6300-f296-11e9-9ace-5e3b2a94bb43.png)

Platform Channel (MethodChannel, EventChannel)을 Dart와 호스트 양쪽에 생성함으로써 네이티브 코드와 상호작용 할 수 있습니다. 

**왜 필요할까?**

플러터는 아직 GPS, 스크린샷, 화면 방향 감지 등 많은 기능들을 자체적으로 지원할 수가 없습니다. 모바일 플랫폼을 개발함에 있어 필수적인 기능들도 포함되어 있기에, 이러한 기능들을 사용하기 위해서 Android, iOS의 네이티브 코드로 작성된 plugin을 사용해야만 합니다. 네이티브 코드를 활용하여 비로소 각 플랫폼에서 제공하는 APIs를 사용할 수 있습니다.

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
   - 항목이 있는 경우 - 기존 값에서 구분 기호 `;` 로 `flutter\bin`을 사용할 전체 경로를 추가합니다.
   - 항목이 없는 경우 - 사용자 변수 `Path` 에 전체 경로를 값으로 사용합니다.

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

**2. Flutter doctor 실행**
> Flutter 디렉토리로 이동한 후 설정을 완료하는 데 필요한 플랫폼 의존성이 있는지 확인하기 위해 아래 명령을 실행합니다.<br/>
> 이 명령은 당신의 환경을 체크하고 Flutter 설치 상태에 대한 보고서를 보여줍니다.

**Windows**<br/>
```
C:\src\flutter>flutter doctor
```
**macOS** / **Linux**<br/>
(자세한 출력을 원한다면, -v 플래그를 추가하세요.)
```
$ flutter doctor
```

_실행 결과 예시_:<br/>
```
[-] Android toolchain - develop for Android devices
    • Android SDK at /Users/obiwan/Library/Android/sdk
    ✗ Android SDK is missing command line tools; download from https://goo.gl/XxQghQ
    • Try re-installing or updating your Android SDK,
      visit https://flutter-kr.io/setup/#android-setup for detailed instructions.
```

**3. Android 에뮬레이터 / iOS 시뮬레이터 설정**
**Android 설정**<br/>

- Android 스튜디오 설치
  1. [Android 스튜디오](https://developer.android.com/studio) 다운로드 및 설치.
  2. Android 스튜디오를 시작하고 ‘Android 스튜디오 설치 마법사’를 실행합니다.<br/> 설치 마법사는 Flutter로 Android를 개발할 때 필요한 최신 Android SDK, Android SDK 플랫폼 도구, Android SDK 빌드 도구를 설치합니다.
- Android 기기 설정
  > Android 기기에서 Flutter 앱을 실행하고 테스트하기 위해서, Android 4.1 (API 16) 이상에서 동작하는 Android 기기가 필요합니다.
  1. 기기에서 **개발자 옵션**과 **USB 디버깅**을 활성화 해야합니다. 자세한 사항은 [Android 문서](https://developer.android.com/studio/debug/dev-options)에서 확인하실 수 있습니다.
  2. 윈도우인 경우: [구글 USB 드라이버](https://developer.android.com/studio/run/win-usb)를 설치하세요.
  3. SB케이블을 이용하여 기기를 컴퓨터에 연결하세요. 장치에 관한 메시지가 나타나면, 컴퓨터가 장치에 접근할 수 있도록 권한을 부여하세요.
  4. Flutter에 안드로이기 기기가 연결됐는지 확인하기 위해 터미널에서 `flutter` `devices` 명령을 실행하세요. 기본적으로, Flutter는 `adb` 도구에 연결된 버전의 Android SDK를 사용합니다. 다른 곳에 설치된 Android SDK를 사용하고 싶다면, `ANDROID_HOME` 환경 변수를 해당 디렉토리로 변경해야 합니다.
- Android 에뮬레이터 설정
  > Android 에뮬레이터에서 Flutter 앱을 실행하고 테스트하기 위해, 아래 단계를 수행하세요:
  1. 기기에서 [VM 가속화](https://developer.android.com/studio/run/emulator-acceleration)를 활성화하세요.
  2. **Android Studio > Tools > Android > AVD Manager**를 실행하고 **Create Virtual Device**를 선택하세요. (**Android** 하위 메뉴는 Android 프로젝트 내부에 있을 때만 나타납니다.)
  3. 기기 해상도를 선택하고 **Next**를 누르세요.
  4. 가상화하려는 Android 버전에 맞게 1개 이상의 시스템 이미지를 선택하고 **Next**를 누르세요. x86 또는 x86_64 를 권장합니다.
  5. 에뮬레이터 성능에서, [하드웨어 가속화](https://developer.android.com/studio/run/emulator-acceleration)를 위해 **Hardware - GLES 2.0**를 선택하세요.
  6. AVD 구성이 올바른지 확인하고 **Finish**를 선택하세요.<br/>
     위 단계에 대한 자세한 내용은 [AVD 관리](https://developer.android.com/studio/run/managing-avds)를 참고하세요.
  7. Android 가상 기기 관리자에 있는 툴바에서 **Run**을 클릭하세요. 에뮬레이터가 시작되고 선택한 OS 버전과 기기의 기본 캔버스가 표시됩니다.

**iOS 설정**<br/>

- Xcode 설치
  iOS용 Flutter 앱을 개발하기 위해서는 Xcode가 설치된 맥이 필요합니다.
  1. 최신 안정 버전의 Xcode를 설치하세요([웹에서 다운로드](https://developer.apple.com/xcode/) 혹은 [맥 앱스토어](https://itunes.apple.com/us/app/xcode/id497799835)를 통하여).
  2. 아래 명령을 실행하여 새롭게 설치된 버전을 사용하도록 Xcode 커멘드라인 도구를 설정하세요<br/>
 ```
 sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
 ```
  3. Xcode를 한 번 열어 확인을 선택하거나 커멘드라인에서 `sudo xcodebuild -license`를 입력하여 Xcode 라이센스 계약이 서명되었는지 확인하세요.
- iOS 시뮬레이터 설정
  > iOS 시뮬레이터에서 Flutter 앱을 실행하고 테스트하기 위해서, 아래 단계를 수행하세요:
  1. 맥에서 Spotlight를 통해 혹은 아래 명령을 입력하여 시뮬레이터를 찾으세요.
  2. 시뮬레이터의 **Hardware > Device**메뉴의 설정에서 시뮬레이터가 64비트 기기(iPhone 5s 이상)를 활용하고 있는지 확인하세요.
  3. 기기 화면 크기에 따라서, 시뮬레이터에서 높은 해상도의 iOS 기기가 화면을 초과할 수 있습니다. 시뮬레이터의 **Window > Scale** 메뉴에서 기기의 스케일을 설정하세요.

**4. 에디터 설정**<br/>
- Android Studio, IntelliJ, VS Code 에디터 플러그인을 설정합니다.<br/>
https://flutter.dev/docs/get-started/editor?tab=vscode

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

Flutter에서 Android, iOS별 네이티브 코드를 호출하기 위한 통로는 [MethodChannel](https://api.flutter.dev/flutter/services/MethodChannel-class.html)과 [EventChannel](https://api.flutter.dev/flutter/services/EventChannel-class.html)이 있습니다.
MethodChannel은 단발성 호출을 할 때 사용되며(e.g. 화면 켜기, 화면 끄기 등),
EventChannel은 네이티브 코드로부터 지속적인 이벤트를 받아야 할 때 사용됩니다(e.g. 화면 상태가 바뀔 때 마다 이벤트 받기 등).

#### MethodChannel 로 플러그인 개발하기

[MethodChannel](https://api.flutter.dev/flutter/services/MethodChannel-class.html)을 호출하는 방식은 크게 두가지로 나뉩니다.

1. Flutter 에서 invokeMethod 를 이용하여 iOS, Android 의 네이티브 함수를 실행시키는 법
2. 각 네이티브(iOS, Android)에서 invokeMethod 를 호출하여 Flutter 의 함수를 실행시키는 법

바로 밑 예제에서 쓰일 대부분의 코드는 [flutter_screenshot_callback](https://github.com/flutter-moum/flutter_screenshot_callback)에서 확인해볼 수 있습니다.

##### 1. Flutter -> iOS, Android

###### Flutter 코드

먼저 Flutter 와 네이티브를 연결할 고유한 METHOD_CHANNEL 을 설정합니다.
이는 dart 코드와 android, iOS 코드 모두에서 동일해야 합니다.

```dart
const String METHOD_CHANNEL_NAME = 'your.package.name';
static const MethodChannel _channel = const MethodChannel(METHOD_CHANNEL_NAME);
```

이를 이용하여 네이티브와 연결하는 Flutter 코드는 다음과 같습니다.
비동기로 연결하기 때문에 async/await 으로 통신해야합니다.

```dart
Future<String> getVersion() await{
  final String version = await _channel.invokeMethod("getPackageVersion");
  return version;
}
```

전체 Flutter 소스 코드는 다음과 같습니다.

```dart
const String METHOD_CHANNEL_NAME = 'your.package.name';
static const MethodChannel _channel = const MethodChannel(METHOD_CHANNEL_NAME);

Future<String> getVersion() await{
  final String version = await _channel.invokeMethod("getPackageVersion");
  return version;
}
```

이를 통하여 연결될 네이티브 코드를 알아보겠습니다.

###### Android 코드

예제는 Java 언어로 작성되었으며, 코틀린도 문법만 다를 뿐, 전체적인 흐름은 같습니다.
먼저 Flutter 와 같은 채널명 `METHOD_CHANNEL_NAME`을 연결해주는 코드를 작성합니다.
Flutter plugin 으로 프로젝트를 생성하면 해당 코드가 생성되어 있을 것입니다.

```java
import io.flutter.plugin.common.MethodChannel;
import io.flutter.plugin.common.MethodChannel.MethodCallHandler;

public class MethodChannelPlugin implements MethodCallHandler {
  private static MethodChannel channel;
  private String METHOD_CHANNEL_NAME = "your.package.name";

  //메소드 채널 초기화
  public static void registerWith(Registrar registrar) {
    channel = new MethodChannel(registrar.messenger(), METHOD_CHANNEL_NAME);
    channel.setMethodCallHandler(new MethodChannelPlugin());
  }
}
```

그리고 난 후에, Flutter 에서 Android 로 호출했을 때, 실행 되는 콜백 함수(onMethodCall)를 오버라이딩 하여 작성해줍니다.
함수 이름은 보통 switch 문으로 분기하여줍니다.

```java
@Override
public void onMethodCall(MethodCall call, Result result) {
  if (call.method.equals("getPackageVersion")) {
    result.success("1.0.0");
  } else {
    result.notImplemented();
  }
}
```

getPackageVersion 함수를 받아 Flutter 에 `"1.0.0"` String 값을 반환하여줍니다.

###### iOS 코드

본 예제는 swift 로 작성되었습니다.

Android 와 마찬가지로 iOS 와 Flutter 를 연결해주는 코드를 작성해줍니다.
해당 코드도 plugin 프로젝트를 만들면 자동 생성됩니다.

```swift
import Flutter
import UIKit

public class SwiftMethodChannelPlugin: NSObject, FlutterPlugin {
  static var channel: FlutterMethodChannel?
  static let METHOD_CHANNEL_NAME = "your.package.name"

  public static func register(with registrar: FlutterPluginRegistrar) {
    channel  = FlutterMethodChannel(name: METHOD_CHANNEL_NAME, binaryMessenger: registrar.messenger())

    let instance = SwiftMethodChannelPlugin()
    if let channel = channel {
      registrar.addMethodCallDelegate(instance, channel: channel)
    }
  }
}
```

Flutter 에서 호출하는 콜백함수인 iOS handle 함수를 작성해줍니다.
함수 이름은 handle 이어야 하며, 다를 시에 실행되지 않습니다.

```swift
public func handle(_ call: FlutterMethodCall, result: @escaping FlutterResult) {
  if(call.method == "getPackageVersion"){
    result("1.0.0")
  }else{
    result("")
  }
}
```

##### 2. iOS, Android -> Flutter

네이티브에서 Flutter 함수를 호출해주는 방법도 굉장히 비슷합니다.
Flutter 와 각 네이티브 프레임워크와 Method Channel 을 연결해주는 구현부는 위의 Flutter -> iOS, Android 와 동일하므로 생략하도록 하겠습니다.

###### Flutter 코드

각 네이티브에서 Flutter 함수를 호출하여 받아오는 방법은 다음과 같습니다.

```dart
class MethodChannelCallback {
  static const MethodChannel _channel =
      const MethodChannel("your.package.name");

  //생성자에서 callback 함수 handler를 초기화해줍니다.
  MethodChannelCallback(){
    _channel.setMethodCallHandler(_handleMethod);
  }

  Future<dynamic> _handleMethod(MethodCall call) async {
    switch (call.method) {
      case 'handleCallback':
        print("handleCallback 함수 실행");
        break;
      default:
        throw ('method not defined');
    }
  }
}
```

이제 각 네이티브에서 handleCallback 함수를 실행시키는 코드를 알아보겠습니다.

###### Android 코드

기본적으로 `channel.invokeMethod("exampleCallback");` 와 같이 invokeMethod 를 실행시켜 flutter 의 함수를 실행시킵니다.
하지만 Android 의 java 의 경우, Android 내부 패키지에서 실행되는 콜백 함수에서 invoke 를 바로 실행시켜주면 에러가 나면서 Flutter 에 제대로 전달되지 않습니다.
결론적으로, invokeMethod 를 반드시 MainThread 를 통하여 실행시켜야합니다. (Handler 객체를 이용하여 해결합니다.)

```java
public class MethodChannelPlugin implements MethodCallHandler {
  private static MethodChannel channel;
  private String METHOD_CHANNEL_NAME = "your.package.name";
  private Handler handler;

  //메소드 채널 초기화
  public static void registerWith(Registrar registrar) {
    channel = new MethodChannel(registrar.messenger(), METHOD_CHANNEL_NAME);
    channel.setMethodCallHandler(new MethodChannelPlugin());

    //메인 Thread에서 코드를 실행시킬 수 있는 핸들러를 초기화해줍니다.
    handler = new Handler(Looper.getMainLooper());
  }

  //안드로이드에서 특정 이벤트가 발현되었을 때 실행되는 함수입니다.
  public void somethingEventFired(){
    //메인 Thread를 통해 run 함수 내부의 코드를 실행시켜줍니다.
    handler.post(new Runnable() {
      @Override
      public void run() {
        //flutter의 handleCallback 함수를 실행시켜줍니다.
        channel.invokeMethod("handleCallback", null);
      }
    });
  }
}
```

###### iOS 코드

iOS 도 마찬가지로 flutter 와 METHOD_CHANNEL 을 연결해줍니다.

```swift
import Flutter
import UIKit

public class SwiftMethodChannelPlugin: NSObject, FlutterPlugin {
  static var channel: FlutterMethodChannel?
  static let METHOD_CHANNEL_NAME = "your.package.name"

  public static func register(with registrar: FlutterPluginRegistrar) {
    channel  = FlutterMethodChannel(name: METHOD_CHANNEL_NAME, binaryMessenger: registrar.messenger())

    let instance = SwiftMethodChannelPlugin()
    if let channel = channel {
      registrar.addMethodCallDelegate(instance, channel: channel)
    }
  }

  //iOS 내부에서 어떤 이벤트가 발현되었을때 실행되는 함수입니다.
  public func somethingEventFired(){
    //옵셔널 변수를 벗겨줍니다.
    if let channel = SwiftMethodChannelPlugin.channel {
      //flutter의 handleCallback 함수를 실행시켜줍니다.
      channel.invokeMethod("handleCallback", arguments: nil)
    }
  }
}
```

#### EventChannel로 플러그인 개발하기

[EventChannel](https://api.flutter.dev/flutter/services/EventChannel-class.html)은 dart 코드에서 네이티브 프레임워크(Android/iOS)의 특정 이벤트를 감지해야 하는 플러그인을 작성할 때 사용됩니다.
예컨대 플러터 앱에서 네이티브 프레임워크의 화면 회전 이벤트를 감지해야 하는 상황을 들 수 있고, 이 상황을 예로 들겠습니다.

우선, 플러그인의 dart 파일 경로는 `lib/orientation.dart`라고 가정합니다.

MethodChannel을 사용할때와 마찬가지로 고유의 채널 이름을 설정합니다.
채널 이름은 앱 내에서 고유해야 하므로 보통 플러그인의 패키지명을 포함시킵니다.
이 값은 dart 코드와 android, iOS 코드 모두에서 동일해야 합니다. 아래 코드를 `lib/orientation.dart`에 추가합니다.

```dart
const ORIENTATION_CHANNEL_NAME = 'your.package.name.orientation';
```

다음으로 위 값을 사용하여 EventChannel을 생성합니다. 아래 코드를 `lib/orientation.dart`에 추가합니다.

```dart
import 'package:flutter/services.dart';

const EventChannel orientationEventChannel = EventChannel(ORIENTATION_CHANNEL_NAME);
```

이제 플러터 앱에서 해당 플러그인을 사용할 때 접근할 api(즉, 함수)를 정의합니다. 아래 코드도 `lib/orientation.dart`에 추가합니다.

```dart
import 'dart:async';

// 이벤트를 날릴 때 사용하는 더미 클래스
class OrientationEvent { } 

Stream<OrientationEvent> _orientationEvents;

/// 플러터 앱에서 접근할 함수
Stream<OrientationEvent> get orientationEvents {
  if (_orientationEvents == null) {
    // 플러터 앱에서 몇번을 접근하든 하나의 Stream만 생성하여 재사용합니다.
    _orientationEvents = _orientationEventChannel
        .receiveBroadcastStream()
        .map((dynamic event) => OrientationEvent());
  }
  return _orientationEvents;
}
```

아직 네이티브 프레임워크의 구현부를 작성하지 않았기 때문에 동작은 하지 않지만, 플러터 앱에서는 이제 아래와 같이 해당 이벤트를 사용할 수 있습니다.

```dart
import 'dart:async';
import 'package:<your-package-name>/orientation.dart';

StreamSubscription<OrientationEvent> _orientationEventSubscription;

_orientationEventSubscription = orientationEvents.listen((OrientationEvent event) {
    // orientation event occurred!
});
```

`lib/orientation.dart`의 풀 소스는 아래와 같습니다.

```dart
import 'dart:async';
import 'package:flutter/services.dart';

const ORIENTATION_CHANNEL_NAME = 'your.package.name.orientation';

const EventChannel orientationEventChannel = EventChannel(ORIENTATION_CHANNEL_NAME);

// 이벤트를 날릴 때 사용하는 더미 클래스
class OrientationEvent { } 

Stream<OrientationEvent> _orientationEvents;

/// 플러터 앱에서 접근할 함수
Stream<OrientationEvent> get orientationEvents {
  if (_orientationEvents == null) {
    // 플러터 앱에서 몇번을 접근하든 하나의 Stream만 생성하여 재사용합니다.
    _orientationEvents = _orientationEventChannel
        .receiveBroadcastStream()
        .map((dynamic event) => OrientationEvent());
  }
  return _orientationEvents;
}
```

dart 코드는 완성되었으니 이제 Android, iOS 각각의 구현부를 완성시킵니다.

##### Android

아래 예제는 코틀린으로 작성되었으며, 플러그인의 안드로이드 파일을 `OrientationPlugin.kt`라고 가정합니다.

우선, 위에서 사용한 이벤트 채널 이름을 똑같이 `OrientationPlugin.kt`에도 정의해줍니다.
그리고 dart 파일때와 마찬가지로 해당 채널 이름을 사용하여 EventChannel을 생성합니다.

```kotlin
import io.flutter.plugin.common.EventChannel
import io.flutter.plugin.common.PluginRegistry

class OrientationPlugin {
    companion object {
        private const val ORIENTATION_CHANNEL_NAME = "your.package.name.orientation"
        
        @JvmStatic
        fun registerWith(registrar: PluginRegistry.Registrar) {
            // EventChannel 생성
            val orientationChannel = EventChannel(registrar.messenger(), ORIENTATION_CHANNEL_NAME)
        }
    }
}
```

이제 위의 EventChannel에 [StreamHandler](https://api.flutter.dev/javadoc/io/flutter/plugin/common/EventChannel.StreamHandler.html)를 달아주어야 합니다.
StreamHandler는 dart 코드에서 해당 EventChannel에 접근했을 때, 해당 dart 코드로 이벤트를 보내주는 실제 구현부를 담게 됩니다.

```kotlin
// EventChannel 생성
val orientationChannel = EventChannel(registrar.messenger(), ORIENTATION_CHANNEL_NAME)
orientationChannel.setStreamHandler(OrientationStreamHandler(registrar.activity()))
```

마지막으로 `OrientationStreamHandler`를 구현해주면 완성입니다. 이 코드 또한 `OrientationPlugin.kt` 하단에 추가합니다.

```kotlin
import android.app.Activity

class OrientationStreamHandler(private val activity: Activity): EventChannel.StreamHandler {

    // dart 코드에서 이 StreamHandler가 달린 EventChannel에 처음 접근했을 때 호출됩니다.
    override fun onListen(args: Any?, sink: EventChannel.EventSink?) {
        watchOrientationChange {
            // sink?.success를 호출하면 dart 코드의 EventChannel로 결과가 전송됩니다.
            sink?.success(0)
        }
    }

    // dart 코드에서 EventChannel을 더이상 사용하지 않을 때 호출됩니다.
    override fun onCancel(args: Any?) {
        stopWatchingOrientationChange()
    }
    
    // 구현은 알아서.. ㅎㅎ
    private fun watchOrientationChange(callback: Callback) { ... }
    
    private fun stopWatchingOrientationChange() { ... }
    
}
```

`OrientationPlugin.kt`의 풀 코드는 아래와 같습니다.

```kotlin
import android.app.Activity
import io.flutter.plugin.common.EventChannel
import io.flutter.plugin.common.PluginRegistry

class OrientationPlugin {
    companion object {
        private const val ORIENTATION_CHANNEL_NAME = "your.package.name.orientation"
        
        @JvmStatic
        fun registerWith(registrar: PluginRegistry.Registrar) {
            // EventChannel 생성
            val orientationChannel = EventChannel(registrar.messenger(), ORIENTATION_CHANNEL_NAME)
            orientationChannel.setStreamHandler(OrientationStreamHandler(registrar.activity()))
        }
    }
}

class OrientationStreamHandler(private val activity: Activity): EventChannel.StreamHandler {

    // dart 코드에서 이 StreamHandler가 달린 EventChannel에 처음 접근했을 때 호출됩니다.
    override fun onListen(args: Any?, sink: EventChannel.EventSink?) {
        watchOrientationChange {
            // sink?.success를 호출하면 dart 코드의 EventChannel로 결과가 전송됩니다.
            sink?.success(0)
        }
    }

    // dart 코드에서 EventChannel을 더이상 사용하지 않을 때 호출됩니다.
    override fun onCancel(args: Any?) {
        stopWatchingOrientationChange()
    }
    
    // 구현은 알아서.. ㅎㅎ
    private fun watchOrientationChange(callback: Callback) { ... }
    
    private fun stopWatchingOrientationChange() { ... }
    
}
```
##### iOS

아래 예제는 Swift로 작성되었으며, 마찬가지로 플러그인의 iOS 파일을 `OrientationPlugin.swift`라고 가정합니다.  `lib/orientation.dart`에 추가해주었던 이벤트 채널 이름을  `OrientationPlugin.swift`에도 정의해줍니다.

```swift
public class OrientationPlugin: NSObject, FlutterPlugin {

    public static func register(with registrar: FlutterPluginRegistrar) {
        
      	// dart코드와 동일한 채널명
      	let ChannelName = "your.package.name.orientation"
 
      	// EventChannel 생성
        let orientationInstance = OrientationStreamHandler()
        let orientationChannel = FlutterEventChannel(name: ChannelName, binaryMessenger: registrar.messenger())
        orientationChannel.setStreamHandler(orientationInstance)
    }
  ...
}
```

Android와 마찬가지로 EventChannel에 StreamHandler를 달아주어야 합니다. `OrientationStreamHandler.swift` 라는 새로운 파일을 생성해서 StreamHandler를 구현해봅시다.

먼저, OrientationStreamHandler 클래스를 만들고, FlutterStreamHandler를 상속해줍니다. 여기에 필수 구현 함수인 onListen, onCancel을 추가해줍니다.

* onListen함수는 EventChannel에 처음 접근했을 때 호출됩니다.

```swift
private var eventSink: FlutterEventSink?

public func onListen(withArguments arguments: Any?, eventSink events: @escaping FlutterEventSink) -> FlutterError? {
    self.eventSink = events
    ...
    eventsink?(0)
    ...
    return nil
}
```

* onCancel함수는 EventChannel을 더이상 사용하지 않을 때 호출됩니다.

```swift
public func onCancel(withArguments arguments: Any?) -> FlutterError? {
     // 더 이상 사용하지 않을 eventSink를 nil로 만들어줍니다.
    self.eventSink = nil
    ...
    return nil
}
```

`OrientationStreamHandler.swift`의 전체 코드는 아래와 같습니다.

```swift
import Foundation

public class OrientationStreamHandler: NSObject, FlutterStreamHandler {
    
    private var eventSink: FlutterEventSink?
  
    // dart 코드에서 이 StreamHandler가 달린 EventChannel에 처음 접근했을 때 호출됩니다.
    public func onListen(withArguments arguments: Any?, eventSink events: @escaping FlutterEventSink) -> FlutterError? {
        self.eventSink = events
      	registerOrientationObserver()
        return nil
    }
    
    // dart 코드에서 EventChannel을 더이상 사용하지 않을 때 호출됩니다.
    public func onCancel(withArguments arguments: Any?) -> FlutterError? {
        //더 이상 사용하지 않을 eventSink를 nil로 만들어줍니다.
        self.eventSink = nil
      	removeOrientationObserver()
        return nil
    }
    
    // Observer를 등록하는 함수
    private func registerOrientationObserver() {
      ...
      // eventSink?(0)코드를 작성해 dart 코드의 EventChannel로 결과를 전송합니다.
      eventSink?(0)
      ...
    }
  
    // Observer를 해제시켜주는 함수
    private func registerOrientationObserver() {
        ...
    }
}
```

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