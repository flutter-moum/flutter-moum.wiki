Flutter에 기여하기 위해서는 우선 **Flutter 코드를 작성할 때 쓰이는 언어**를 알고, **이슈를 재현하기 위한 작은 Flutter 앱**을 만들 줄 알아야 합니다. 이 페이지는 Flutter 입문부터 기본적인 동작 원리의 이해까지 다룹니다.

## Dart

Flutter 앱을 작성할 때는 Dart라는 언어를 사용합니다. 평소에 접하기 힘든 언어라 대부분 생소하실텐데, 제가 받은 느낌은.. Java와 JS의 짬뽕이랄까..

언어는 하면서 찾아보면 되기 때문에, 시작은 [여기](https://dart.dev/guides/language/language-tour)에 나와있는 내용 정도로 알아두시면 됩니다. 길지만.. 다른 언어들과 유사합니다!

## Flutter 입문

Flutter를 처음 배우실 때 가장 좋은 자료는 **Flutter 공식 문서**입니다. Flutter를 이론적으로 먼저 다 이해하고 하려기 보다는, 쉬운 예제들을 먼저 따라가보고 큰 틀이 이해가 되었을 때 더 깊게 파보는 방식이 좋습니다. 그래서, 처음이시라면 아래 [Flutter 이해하기](https://itsallwidgets.com/)를 보기 전에 공식 문서의 몇 부분들을 먼저 읽고 따라해보시기를 추천합니다:

1. [Get started](https://flutter.dev/docs/get-started/install)
2. [Introduction to widgets](https://flutter.dev/docs/development/ui/widgets-intro)
3. [Layouts in Flutter](https://flutter.dev/docs/development/ui/layout)
4. [Building layouts tutorial](https://flutter.dev/docs/development/ui/layout/tutorial)

## Flutter 이해하기

Flutter는 최대한 높은 퍼포먼스를 내기 위해 여러 optimization을 적용하는데, 그래서 내부 동작의 이해는 아주 어려울 뿐만 아니라 사실 일반적으로 그다지 필요로 하지도 않습니다 (저도 잘 모르는데..). 하지만 저희의 경우, Flutter 이슈를 해결하기 위해 내부 코드를 읽어야할 일이 많을 것이고, 그러다보면 내부 동작에 핵심 역할을 하는 많은 키워드들을 접하게 됩니다. 높은 이해는 아니더라도, 키워드들에 대해 한번씩 들어보고 대충 무슨 일을 하는 친구인지 알아두는 것 만으로도 내부 코드를 읽는데 큰 도움이 됩니다.

키워드: **Widget**, **Element**, **RenderObject**

### Widget

Flutter는 Widget이라는 클래스를 다양한 방식으로 조합해가며 화면을 구성합니다. 

예제 코드: Text, Padding

그래서 어떤 Widget이 있는지를 아는게 중요하고 여러 Widget을 간략히 소개하는 [유튜브 플레이리스트](https://www.youtube.com/playlist?list=PLjxrf2q8roU23XGwz3Km7sQZFTdB996iG)도 있습니다. 1분 미만의 비디오들로 뭐가 있나 간단히 둘러보는 용도로 좋고, 실질적으로 모든 Widget들을 다 알고 있을 수는 없으므로 핵심적으로 자주 쓰이는 친구들만 알고 있으면 충분합니다.

가장 자주 사용되는 Widget들은: Text, Image, Container, Row, Column, Stack, SizedBox, Spacer, (추가)

모든 Widget들의 [카탈로그](https://flutter.dev/docs/development/ui/widgets)도 존재하긴 합니다. 이 페이지의 내용을 일일이 볼 일은 거의 없기 때문에 참고로만!!

Flutter 예제들을 만들어 보셨다면 StatelessWidget 또는 StatefulWidget의 build() 함수를 구현하셨을 겁니다.

예제 코드: StatelessWidget, StatefulWidget

어떻게 보면 StatefulWidget는 단순히 build()함수를 State라는 객체에 떠넘기기만 하는걸로도 보이는데, 두 개를 나눈 이유는 퍼포먼스를 최대한 끌어올리기 위해서입니다.

앱 개발자 입장에서 보통 신경쓸건 Widget 뿐이지만, Flutter 내부 동작의 핵심은 Widget, Element, RenderObject 3가지 객체간의 interaction으로 이루어집니다. 가장 밑바탕이 되는 RenderObject부터 알아보겠습니다. TBD

### RenderObject와 Render Tree

TBD

### Element와 Element Tree

TBD

### 다시 Widget

TBD

내부 코드를 읽다보면 가장 자주 마주치는 키워드들이 위 3개에서 파생되는 친구들입니다. 각자의 역할이 대충 무엇인지만 큰 그림에서 이해해두면 코드 읽기에 훨씬 수월할 것입니다.

### (참고) 어떻게 하나의 코드가 여러 플랫폼에서 동작하는거지?

TBD

## 기타 자료

1. [The Boring Flutter Development Show](https://www.youtube.com/playlist?list=PLjxrf2q8roU3ahJVrSgAnPjzkpGmL9Czl): Flutter 현직 개발자들이 라이브로 앱을 만들어가는 과정을 보여줍니다. Flutter로 앱을 만들 때 어떤 방식으로 생각을 진행하는지 가벼운 마음으로 볼 수 있어서 좋습니다. 영어가 편하신 분들은 심심할 때 앞에 몇개만 봐도 좋을듯!!
2. [It's All Widgets!](https://itsallwidgets.com/): Flutter로 만든 앱들을 일반 유저들이 쇼케이스 하는 장소입니다. 오픈 소스로 코드를 아예 다 공개해둔 앱들이 상당히 많기 때문에, Flutter에 어느정도 익숙해졌고 만들고 싶은 앱이 있을 때 참고할만한 소스를 찾기에 상당히 유용합니다.