Flutter에 기여하기 위해서는 우선 **Flutter 코드를 작성할 때 쓰이는 언어**를 알고, **이슈를 재현하기 위한 작은 Flutter 앱**을 만들 줄 알아야 합니다. 이 페이지는 Flutter 입문부터 기본적인 동작 원리의 이해까지 다룹니다.

## Dart

Flutter 앱을 작성할 때는 Dart라는 언어를 사용합니다. 평소에 접하기 힘든 언어라 대부분 생소하실텐데, 제가 받은 느낌은.. Java와 JS의 짬뽕이랄까..

언어는 하면서 찾아보면 되기 때문에, 시작은 [여기](https://dart.dev/guides/language/language-tour)에 나와있는 내용 정도로 알아두시면 됩니다. 길지만.. 다른 언어들과 유사합니다!

## Flutter 입문

Flutter를 처음 배우실 때 가장 좋은 자료는 **Flutter 공식 문서**입니다. Flutter를 이론적으로 먼저 다 이해하고 하려기 보다는, 쉬운 예제들을 먼저 따라가보고 큰 틀이 이해가 되었을 때 더 깊게 파보는 방식이 좋습니다. 그래서, 처음이시라면 아래 [Flutter 이해하기]()를 보기 전에 공식 문서의 아래 문서를 먼저 읽고 따라해보시기를 추천합니다:

1. [Get started](https://flutter.dev/docs/get-started/install)
2. [Introduction to widgets](https://flutter.dev/docs/development/ui/widgets-intro)
3. [Layouts in Flutter](https://flutter.dev/docs/development/ui/layout)
4. [Building layouts tutorial](https://flutter.dev/docs/development/ui/layout/tutorial)

## Flutter 이해하기

Flutter는 Widget이라는 클래스를 다양한 방식으로 조합해가며 화면을 구성합니다. 

예시: Text, Padding

그래서 어떤 Widget이 있는지를 아는게 중요하고 여러 Widget을 간략히 소개하는 [유튜브 플레이리스트](https://www.youtube.com/playlist?list=PLjxrf2q8roU23XGwz3Km7sQZFTdB996iG)도 있습니다. 1분 미만의 비디오들로 뭐가 있나 간단히 둘러보는 용도로 좋고, 실질적으로 모든 Widget들을 다 알고 있을 수는 없으므로 핵심적으로 자주 쓰이는 친구들만 알고 있으면  충분합니다.

가장 자주 사용되는 Widget들은: Text, Image, Container, Row, Column, Stack, (추가)

모든 Widget들의 [카탈로그](https://flutter.dev/docs/development/ui/widgets)도 존재하긴 합니다. 이 페이지의 내용을 일일이 볼 일은 거의 없기 때문에 참고로만!!

## 기타 참고 자료

1. [The Boring Flutter Development Show](https://www.youtube.com/playlist?list=PLjxrf2q8roU3ahJVrSgAnPjzkpGmL9Czl): Flutter 현직 개발자들이 라이브로 앱을 만들어가는 과정을 보여줍니다. Flutter로 앱을 만들 때 어떤 방식으로 생각을 진행하는지 가벼운 마음으로 볼 수 있어서 좋습니다. 영어가 편하신 분들은 심심할 때 앞에 몇개만 봐도 좋을듯!!
2. [It's All Widgets!](https://itsallwidgets.com/): Flutter로 만든 앱들을 일반 유저들이 쇼케이스 하는 장소입니다. 오픈 소스로 코드를 아예 다 공개해둔 앱들이 상당히 많기 때문에, Flutter에 어느정도 익숙해졌고 만들고 싶은 앱이 있을 때 참고할만한 소스를 찾기에 상당히 유용합니다.