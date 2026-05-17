# 🍳 오늘의 식단표 (YUMMY MEAL SCHOOL)

> 나이스(NEIS) Open API의 실시간 XML 데이터를 브라우저 환경에서 DOM Parser로 정밀 가공하여, 사랑스러운 파스텔 핑크 도트 격자판 디자인으로 시각화한 모바일 반응형 학교 급식 정보 웹 애플리케이션입니다. 

<br>

## 🎨 주요 시각 디자인 및 기능 특징

* **아동 친화형 파스텔 디자인 (Playful Neobrutalism)**: 두꺼운 차콜 브라운 테두리선(`3px solid #2B2A27`)과 입체적인 그림자 효과, 둥글둥글한 알약 형태의 식재료 캡슐 카드가 결합된 귀엽고 트렌디한 일러스트 테마입니다.
* **수작업 CSS 마스코트 캐릭터**: 이미지 로드 없이 순수 HTML/CSS 드로잉 기법만으로 그려진 사랑스러운 계란 노른자 얼굴 캐릭터가 헤더 좌측에서 웃으며 맞아줍니다.
* **달력 연동 및 '오늘로 슝!' 퀵 이동**: 네이티브 달력 위젯 바인딩과 더불어, 날짜를 헷갈렸을 때 단 한 번의 클릭으로 실시간 오늘 날짜의 급식으로 화면을 귀엽게 전환해 주는 `오늘 먹는 날로 슝!` 입체 버튼이 탑재되었습니다.
* **알레르기 유발 번호 자동 뱃지화**: 요리명 텍스트 뒤에 무작위로 포함되어 오는 알레르기 번호(예: `들깨수제비국 (5.6)`)를 정규표현식을 통해 식별 및 텍스트 클렌징을 처리하고, **원형 아웃라인 번호 단추 배지**로 자동 렌더링합니다. (호버 시 해당 식품의 한글 툴팁 가이드 자동 표시)
* **칼로리 옆 귀여운 동물 이모지**: 식사 구분(조식, 중식, 석식)에 알맞은 다람쥐(`🐿️`), 토끼(`🐰`), 햄스터(`🐹`) 등의 동물 이모지가 칼로리 뱃지 옆에 다이내믹하게 매핑됩니다.
* **쉼표형 상세 영양 정보**: 점선 절취선 아래에 탄수화물, 단백질, 지방, 비타민 등 핵심 영양 정보를 한눈에 볼 수 있도록 구성되어 있습니다.
* **주말 및 휴일 감성 예외 처리**: 급식이 없는 날(주말/방학/공휴일) 접속 시 빈 화면 대신 친절한 미소 가이드와 함께 **`다음 평일 급식 보기`** 버튼이 나타나 즉시 돌아오는 월요일 식단표로 똑똑하게 연결해 줍니다.

<br>

## 🛠️ 사용 기술 스택 (Tech Stack)

* **Structure**: HTML5 (Semantic Markup)
* **Styling**: CSS3 (Custom Variables, Neobrutalist Theme, Responsive Media Queries)
* **Scripting**: Vanilla JavaScript (ES6+, DOMParser XML Parsing, RegExp Data Cleansing)
* **Typography**: Google Fonts (Outfit, Noto Sans KR)
* **Icons**: FontAwesome Icons Free CDN

<br>

## ⚙️ NEIS XML Open API 파싱 기술 핵심 요약

본 애플리케이션은 나이스 Open API 서버가 반환하는 표준화된 XML 응답을 아래와 같이 프론트엔드 JavaScript 단에서 실시간으로 정밀 해독(Parsing)합니다.

```javascript
// 1. fetch()로 수신된 raw XML text를 DOMParser 객체를 통해 가공 가능한 XML DOM 객체로 로드합니다.
const parser = new DOMParser();
const xmlDoc = parser.parseFromString(xmlText, "text/xml");

// 2. <mealServiceDietInfo> 내부의 개별 식사 노드인 <row> 태그를 루프합니다.
const rows = xmlDoc.querySelectorAll("row");
rows.forEach(row => {
  const mealName = row.querySelector("MMEAL_SC_NM").textContent;  // 조식, 중식, 석식 구분
  const rawDish = row.querySelector("DDISH_NM").textContent;      // 메뉴 목록 (br 태그 구분)
  const calorie = row.querySelector("CAL_INFO").textContent;      // 칼로리 정보
  const rawNutrient = row.querySelector("NTR_INFO").textContent;  // 상세 영양소 규격 정보
});
```

<br>

## 💻 실행 및 구동 방법

이 프로젝트는 별도의 서버 구축이나 데이터베이스 연동이 필요 없는 독립형 프론트엔드 웹페이지입니다.

1. 이 레포지토리를 클론(Clone)하거나 폴더를 다운로드합니다.
2. VS Code에서 폴더를 연 뒤, 플러그인 마켓플레이스에서 **`Live Server`**를 설치합니다.
3. `index.html` 파일 코드 창에서 마우스 우클릭 -> **`Open with Live Server`**를 선택해 구동합니다.
4. (또는 폴더 내의 `index.html`을 웹 브라우저로 마우스 더블 클릭하여 바로 열어볼 수 있습니다.)
