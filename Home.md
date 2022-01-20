Welcome to the AMT_PRE_OB_FE wiki!

Memo problems that occurred While working on this project!


# 원티드 프리온보딩 코스 사전 과제
## 기술스텍
create-react-app, typescript, styled-component
## 요구사항
- [x] 상단 GNB(Global Navigation Bar)
    - 마크업 작업(HTML, CSS)
- [x] 슬라이드(캐러샐)
    - 좌/우 버튼 클릭시 슬라이드
    - 스와이프 시 슬라이드
- [x] 반응형으로 구현
    - GNB, 슬라이드 모두 반응형으로 구현

## 요구사항 분석
### 1. GNB
1200, 1100, 991, 767 기준으로 4단계로 나누어 미디어 쿼리가 적용 됩니다.
기준이 너무 많기 때문에 세부 사항은 원티드 홈페이지를 참고해 주세요.

### 2. 슬라이드 
#### 2.1 슬라이드 기본 (min 1200) - 데스크탑
![image](https://user-images.githubusercontent.com/39623897/150262624-614457f9-051c-40a8-8291-0181008c0329.png)
> 좌 / 우 버튼: 유
> ||| 현재,이전, 다음 총 3개의 슬라이드 가시

![슬라이드 중앙](https://user-images.githubusercontent.com/39623897/150262952-b6c70d51-0ca3-4c60-bb41-7b742e0c1e10.gif)
> 이미지 크기 고정 및 화면 크기에 따라 가운데 슬라이드 중앙으로 이동 

![밝기](https://user-images.githubusercontent.com/39623897/150264268-7dec632c-52e6-478c-b8a4-3849c6b59713.gif)
> 가운데 이미지만 밝기 100% 나머지는 50%

![카드](https://user-images.githubusercontent.com/39623897/150264651-5d8358be-2aba-4dac-9d3c-15a5cecdda39.gif)
> 카드는 이미지가 가운데로 이동하면 서서히 보이기 시작하며, 서서히 사라집니다.

![스와이프](https://user-images.githubusercontent.com/39623897/150270302-d66074d4-223c-4df3-973b-668f93d7da80.gif)
> 스와이프는 일정 임계값 만큼 드래그해야 다음 슬라이드로 넘어감

#### 2.2 슬라이드 기본 (max 1199) - 태블릿, 모바일
<img width="1147" alt="스크린샷 2022-01-20 오후 12 49 32" src="https://user-images.githubusercontent.com/39623897/150269976-fc0850ad-a582-4feb-bbc7-2e71ff8d3a8e.png">   

> 좌 / 우 버튼: 무 ||| 현재,이전, 다음 총 3개의 슬라이드 가시 ||| height: 183 으로 고정 desktop에 비해 줄어듬 ||| 카드 하단으로 이동

![모바일화면크기](https://user-images.githubusercontent.com/39623897/150270996-2ca71014-240b-4846-a7c7-22540e7d52a2.gif)
> 데스크탑과 달리 이미지 크기가 줄어들며 가운데에 고정됨, 이전(다음) 슬라이드를 보면 화면 차지 비율 고정



## 구현 중 발결된 문제점
[문제점 기록 링크](https://github.com/yeongjong310/wanted_pre_onboarding/wiki/%EB%AC%B8%EC%A0%9C%EC%A0%90-%EA%B8%B0%EB%A1%9D)
