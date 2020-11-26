Week2 Day4
===
## 스크럼
- 이준희
    - mapbox 최적화 관련 doc 보았습니다
    - mapbox '표현' 문서 보았습니다
        - https://docs.mapbox.com/mapbox-gl-js/style-spec/expressions/
    - 튜토리얼들 보았습니다
        - 안타깝게도 일부는 이전 버전인 mapbox(mapbox gl 아님)를 다루더라고요
        - 이제 보니 드래그 가능한 점 튜토리얼이 괜찮더라고요 https://docs.mapbox.com/mapbox-gl-js/example/drag-a-point/
- 이연정
    - mapbox 최적화 관련 글 공부
    - mapbox filter, expression, set~Property 받은 데이터에 적용해보기 
    - react 최적화 관련해서는 공부가 더 필요

- 위정훈
    - fps? 좀더 조사/공부 필요.. 크롬 개발자 도구로도 가능한 것인지 별도의 라이브러리나 툴이 필요한 것인지
    - mapbox 공식문서 
        - 사용하지 않는 소스나 레이어, feature 제거; 필요한 것만 사용할 수 있도록
        - vertex?
        - 샘플 데이터 레이어와 mapbox 레이어 중 중복되는 부분은 최대한 제거해야
            - 지도 일부분만 수정할 수 있나?
        - 최대한 필요한 것 제거 후 optimize option 사용

- 박은식
    - 다른 여러 라벨들 번역 API적용해서 한국어로 바꿔봄
    - 정훈님이 올려주신 mapbox성능개선 문서 참고
    - filter로 기존 것을 거르는 기능 해봄

-  이은솔 
    - 리액트 랜더링 및 최적화 관련 공부
    - Mapbox 최적화 관련 공식 사이트 확인
    - Map 필터링 Expression 이해하고 간단한 테스트

---
## 회의록
### 계획
- Mapbox 데이터 POI 필터링 -> 학습위주 진행 (week3에 집중)
- 지도 스타일에 대한 상태관리
- 배포

## 아직 Code Freezing 못한.. 미션.... 주말까지 끝내보자!!!
- 스타일 탭 store의 useSelector로 보여줘야 함.
- dispatch 이용해서 reducer의 값 바꿔야함.

## 내일 멘토링 전 할일!
- readme 작성 마치기
- 멘토님께 전달할 질문 및 체크 리스트 작성 