<img src="https://github.com/MeetUpEat/Zipbab/assets/52482206/5eae492f-0560-44bb-b3c3-db7bb403947e" width=200> <br>

위와 같이 Marker를 생성하여 Map에 지정해준 모습이다.

이제부터 해야할 부분은 Marker 클릭 시, WindowInfo가 활성화 되고 모임 정보를 볼 수 있는 페이지로 Action을 추가해야한다.

Marker에 Tag로 MeetingDocumentID 값은 지정해줬지만, setOnLabelClickListener를 사용하는 부분에서 label data 만으로는
해당 Marker의 WindowInfo를 가져올 수 없어서 Tag를 통해 정보를 다시 Load 해야한다는 문제점이 있었다.

이외에도 다양한 불편함이 있었는데
- 공식문서에 다양한 예시가 없으며, 설명이 불친절하다.. 
- 현재 사용중인 코드는 V1에서 가져온 코드도 있기에 6/20일(v1 지원 중단일) 이후로 사용 불가능한 메서드도 존재할 수 있다.
- KeyHash 값 지정의 번거로움 (개발환경 4개 + 출시 시 release key로 또 추가해야함)
- 일반적인 Emulator에서 동작하지 않는다는 점 (현재 kakaoMap은 ‘armeabi-v7a’,‘arm64-v8a’ Android SDK만 지원함)
- 어제 잘 돌아가던 코드가 갑자기 오류가 발생함 (Label Image로 Bitmap을 넣었을 때)

여러 불편함과 미래에 대한 불확실성이 충분히 있기에 NaverMap으로 변경을 결정했다.

- NaverMap은 동일하게 Demo Project를 지원하는데 조금의 오류만 수정하니 Local에서도 잘 돌아갔고, 
프로젝트 코드의 가독성이 매우 좋아 공식문서를 보지 않아도 개발이 가능할 정도였다. 
(기본 세팅, 마커, 클러스터링 등) 물론 봐야 겠지만,,, ㅎㅎㅎ

- 공식문서 학습과 데모 앱 리팩토링을 한 뒤, KakaoMap을 NaverMap으로 변경하는데는 단 2일 밖에 소요되지 않았다. 진작 NaverMap으로 시작할 껄...

인사이트 
- 공식문서나 여러 후기, 트래픽 조건 등만 보고 결정할 게 아니라 시간이 조금 걸리더라도 둘 다 직접 해보고 선택했으면 오히려 더 시간을 아낄 수 있었다는 점을 배울 수 있었다.