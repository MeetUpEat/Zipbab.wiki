디코, 카톡, 피그마 협의사항 옮기기

5/30 20시 이종성, 김태영
Q. 닉네임 최대 몇 글자인가요?
A. 10글자로 제한하겠습니다.

5/30 21시 이종성
- Fake 데이터는 Commit에 포함하지 않도록 하고, 개발 시에만 사용합니다 (Fake 관련 import 구문도 포함되지 않도록 해주세요.)
- Commit 시에는 Fake가 아닌 사용하는 Repository 인터페이스 이름 뒤에 Impl이 붙은 빈 껍데기 구현체로 변경해서 올려주시면 됩니다.

- 이렇게 할 경우, Repository가 구현되었을 때, UI 레이어에서 별도로 추가 작업을 하지 않아도 됩니다.
- 또한, 다른 사람이 코드 리뷰시 코드를 실행해 볼 수 있도록 PR 본문에 사용하신 Fake 구현체 코드를 함께 첨부해주세요.

5/31 12시 최윤찬
Ui를 짜다 보니 categoryUiSate data class의 추가 되지 않는 파라미터 값이랑 변경 해야할 파라미터 값이 있어서 변경하겠습니다.
해당 data class를 쓰는 사람이 저밖에 없어서 저 pr 올릴때 적용하면 될것 같습니다. 그래서 제 브랜치에서 변경해서 한번에 올릴게용~~

[변경사항]
val name: Int -> val name: String
val icon: String 추가
![image](https://github.com/MeetUpEat/Zipbab/assets/52482206/455b37cb-cee5-49d4-9e08-622c0485ccf3)

#### 6/1 15시 이종성
이미지를 단순히 String이 아닌 Image 클래스로 관리하도록 수정했습니다.
![image](https://github.com/MeetUpEat/Zipbab/assets/52482206/6fdb0aba-42b0-4949-806b-ef011018536d)


