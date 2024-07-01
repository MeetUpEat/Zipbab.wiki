<aside>
**코딩 컨벤션**
충돌이 있을 경우, Kotlin Convention 가이드 준수

[[Coding conventions | Kotlin](https://kotlinlang.org/docs/coding-conventions.html)](https://kotlinlang.org/docs/coding-conventions.html)

- 액티비티 이름 : 이름Activity
- 클래스 이름 : TestCase
- 함수 이름 : camelCase
- 변수 이름 : camelCase
- 문자열 리소스 이름 : snake_case
- 문자열 이름 : (페이지)_용도 ⇒Ex) Strings.xml : fragment_title
- 레이아웃 이름 : 속성_페이지 ⇒ Ex) Layout 패키지 안의 xml파일 : fragment_detail_list
- 뷰 이름 : 속성_용도(사용방법) ⇒ Ex) <TextView> id 값 : tv_title
    - xml id 이름 통일 : TextView로 name 출력 → tv_name 등 /
        
        ref: https://stackoverflow.com/questions/12870537/android-naming-convention
        
        - 예시
            
            **프레임 레이아웃:** fl
            
            **선형 레이아웃:** ll
            
            **테이블 레이아웃:** tl
            
            **테이블 행:** tr
            
            **그리드 레이아웃:** gl
            
            **상대 레이아웃:** rl
            
            **텍스트 보기:** tv
            
            **버튼:** bt
            
            **확인란:** cb
            
            **스위치:** sw
            
            **토글 버튼:** tb
            
            **이미지 버튼:** ib
            
            **이미지 보기:** iv
            
            **진행 표시줄:** pb
            
            **탐색 표시줄:** sb
            
            **등급 표시줄:** rb
            
            **Spinner:** sp
            
            **WebView:** wv
            
            **텍스트 편집:** et
            
            **라디오 그룹:** rg
            
            **목록 보기:** lv
            
            **그리드 보기:** gv
            
            **확장 가능한 목록 보기:** el
            
            **스크롤 보기:** sv
            
            **가로 스크롤 보기:** hs
            
            **검색 보기:*** se
            
            **탭 호스트:** th
            
            **비디오 보기:** vv
            
            **다이얼러 필터:** df
            
            **포함:** ic
            
            **조각:** fr
            
            **사용자 정의 보기(기타):** cv
            
    - strings.xml 이름 통일 name = “컴포넌트 약어_본인 페이지_값”
        - 예시
            
            <!--     login     -->
            <string name="tv_ps">Forgot password?</string>
            <string name="et_id">ID</string>
            <string name="btn_login">Log in</string>
            <string name="tv_or">Or</string>
            
    - 리소스 파일명 : img_like.png / ic_like.png etc..
</aside>

<aside>
**커밋 컨벤션**

- `add` : 새로운 파일 및 폴더 추가
- `feat` : 새로운 기능 추가
- `fix` : 버그 수정
- `docs` : 문서 수정
- `refactor` : 코드 리펙토링
- `comment` : 필요한 주석 추가 및 변경
- `remove` : 파일을 삭제하는 작업만 수행한 경우
</aside>

<aside>
**깃허브 룰**

- 3명 전원이 approve 해야지만 merge 가능
    - 코드 리뷰는 PR이 올라온 후 24시간 이내에 request Change 또는 이유 있는 승인 코멘트를 남기기
- 코드 리뷰 코멘트 남길 때, 필수/선택으로 나눠서 작성하기
    - 브랜치 네이밍 컨벤션 : `feat/#3-xxx-xxx-xxx`
    - PR Title 컨벤션 : 내용 (태그 대신 Label 달기)
    - 이슈 Title 컨벤션 : 내용 (태그 대신 Label 달기)
</aside>