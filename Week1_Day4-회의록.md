# 스크럼

- 박은식
    - mapbox와 관련된 data 및 layer학습
    - favicon 만듦
- 이연정
    - typescript interface 학습
    - CRA 환경에서의 absolute path 설정 학습
- 이준희
    - mapbox new Control을 통해서 생성되는 버튼에 대한 학습(원래는 현재 위치 기능을 하려고 했는데 안돼서 전체화면으로 시도하는 중)
    - ~~왜 안되는지 도당체 1도 모르겠습니다...ㅠ~~
        - CSS가 없어서 그랬습니다. import 'mapbox-gl/dist/mapbox-gl.css'를 mapbox가 들어있는 폴더에 import했어야 했습니다
- 위정훈
    - `React.Element`, `React.ReactElement`, `React.FC`, `React.Component`, `ReactNode`, `JSX.Element`... ??
    - 일단 React.FC는 사용 안하는 것이 좋다고 들어서 기존 제 코드를 좀 고쳐야겠습니다..
    - 찾아봤던 자료들 구글 시트에 정리
    - 전일 계획사항 중 못한 부분 완성

- 이은솔
    - Typescript 학습 + React에서 Typescript 사용 관련해서 찾아봤습니다.
    - 어제 작성한 코드를 다시 한번 보면서 이해하는 시간을 가졌습니다.

---

# 회의록
- 오늘 할 일 
    - craco
    - layout 최대한 완성하기
        - [ ] 왼쪽 사이드바
            - [ ] fewer options
            - [ ] more options
        - [x] mapbox 이용 map 렌더링
        - [ ] 우측 버튼들 + 검색 input
            - [ ] 간단한 이벤트 등록?
- 협업 관련 논의
    - 다른 사람 PR은 당일 작업 이후라도 확인 후 커멘트 작성하기
    - branch 기준
        - 큰 feature branch 따라가기(세부 feature branch 지양)
        - merge 혹은 개인 commit 쌓기 전에 pull을 안하지 않았는지 확인 필수

- 후에 조정해야할 부분
    - slider 색상 변경
    - height overflow -> flex없애니까 해결, 왜..?