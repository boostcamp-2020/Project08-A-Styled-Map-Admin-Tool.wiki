Week4 Day1
===
## 스크럼

- 박은식
    - url <> json파싱 구현
    - color picker 만드는 중
    - 청사진 테마 json으로 만듦
    
- 이은솔
    - 전체 상태 업데이트 관련해서 input Validation과 맵 스타일링 실행 구현
        - 변경 상태도 같이 업데이트 되도록 수정
    - custom hook 관련 규칙 찾아보기
    - 상태 업데이트 관련 공부... 어렵네요.... 

- 이연정
    - 도로 관련 텍스트(채우기, 테두리) 가시성 버그 수정
    - 히스토리 로그 구현
        - 급하게 해서 수정해야할 것들이 많네요... 오늘 안에 수정하도록 하겠습니다...!
    - 졸논발표 준비

- 이준희
    - 상태 export 구현
        - 중간에 엉뚱한 값을 넣어주고 있어서 엄청 헤맸습니다 엉엉

- 위정훈 :poop: :baby_chick: 
    - 토욜 집청소하다가 허리 나가서 주말 내내 쉬고 어젯밤에 달렸습니다
    - 젤 쉬운 거 하는거 같았는데 왜이렇게 안되죠?

## 주간계획
- 월
    - 주말 구현 사항 Merge
        - 수정 필요: 연정, 정훈
        - 나머지 셋이 Import/Export 부분이니깐 먼저 합치고 있을까요?!
      
    - weight 
        - 모든 도로에 대한 동일한 굵기는 zoom 단계에 따라서 부자연스럽게 보임. 해당 사항 수정 필요.
    - history
      - localstorage -> 전체와 차이 모두 저장  
    - compare
- 화
    - 부족한 부분 보완
    - undo, redo 포함
- 수
    - 마커
    - 표기단계 조절
    - 테마
    - 기능 구현 마무리 후 리팩토링
    - 검색
    - 성능측정 및 개선
- 목
    - 리팩토링 (이슈에 있는 것들)
- 금
    - 배포

---
## 논의사항
- 랜더링 데이터 정리해보면 좋을 것 같아요~

## 할 일
- 채도 / 명도 계산에 오류가 있는 듯 
- 초기에 채도 / 명도 계산해서 넣어주어야 할 듯 (1) 준희! useStyleType properties에 초기화할 때 값 넣기

- 히스토리 전체 상태 localStorage 저장 추가 (1) 은식

- compare 띄우는 것까지만? useComparisonButton (1) 은솔!

- export 함수 (all export 처리 추가)(연정)
    - export 시 구체적인 카테고리는 처리가능. all을 처리가능하도록. useExportStyle
    
- export 와 url파싱함수 결합 후 새로운 routing으로 보내줘서 지도만 띄움 (정훈)
    - url파싱하는 것을 url localhost:3000/map   localhost:3000/show/?=dfajsdfk

추후에
- useComparisonButton에서 비교하는 기능 완성 (3모여서 ?)
- weight 절대값 -> 상대적으로 수정 (초기값 추가.. 필요)

