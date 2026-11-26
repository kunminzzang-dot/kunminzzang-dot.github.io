# DESIGN.md — 디자인 규칙

현재(2026-11) 사이트에 적용된 값. 수정 지시는 대부분 이 값을 기준으로 들어온다.

## 기본 토큰

| 토큰 | 값 | 용도 |
|---|---|---|
| `--paper` | `#ffffff` | 배경 |
| `--ink` | `#0d0d0e` | 본문, 먹색 |
| `--mute` | `#7a7b7e` | 보조 텍스트 |
| `--line` | `#e3e3e5` | 구분선 |
| `--tile` | `#f1f1f2` | 이미지 자리 배경 |
| 핑크 | `#FF5CB0` | 포인트 컬러 (인트로 커서·그라데이션, 파티클이 타이틀과 겹치는 부분, 파비콘 배경) |
| 먹색(아이콘) | `#171717` | 파비콘 마크 |

- 좌우 여백 `--gut`/`--gutR`: 20px (노치 safe-area 대응).
- 라이트 모드 고정 (`color-scheme: light`).

## 폰트

| 변수 | 스택 | 용도 |
|---|---|---|
| `--display` | Instrument Serif | 큰 타이틀 (“Form follows function”, “Selected Work”, 푸터 Kunminzzang) |
| `--serif` | Newsreader 500 | 메뉴, 섹션 제목, 소개 문구(statement), 카드 제목 |
| `--sans` | Apple 시스템(SF) | 본문 |
| 한글 | Wanted Sans Variable (`fonts/WantedSansVariable.woff2`, unicode-range로 한글만) | 모든 한글. JS가 한글 구간을 `span.ko`로 감싸 자간 **-0.01em(-10)** |

- 한글 제목은 같은 자리 영문 제목보다 **1pt 작게** (예: Featured 카드 h3 17px → `.ko` 16px).
- Google Fonts: Newsreader(opsz 6..72, 400/500/600), Instrument Serif.

## 홈 섹션 순서와 사양

1. **인트로 로더** — 검은 화면에 타자기 효과 “Who made this?” → “Damn, it’s me.” (핑크 그라데이션, 커서 폭 0.24em). 클릭 또는 자동으로 위로 슬라이드. **세션당 1회만** (`sessionStorage['kz-intro']`).
2. **히어로** — sticky. 상단 좌측 소개 + “Let’s work together” 필, 우상단 카테고리 라벨, 하단 대형 타이틀 “Form follows function”(마침표 없음). 스크롤하면 사선 clip-path 시트가 덮음.
   - **파티클(three.js r128)**: 먹색 입체 파티클. 데스크톱 70,000 / 모바일 26,000개. 시작은 흩어진 먼지 → 1번 모양으로 모임. 6.5초마다 다음 모양, 모핑 2.1초.
   - 모양 순서(라벨): Artboard & Crop(**Graphic Design**) → Pen Tool(**Brand Identity**) → Registration Mark(**Packaging**) → Golden Ratio(**Editorial**) → Aa Specimen(**Typography**) → CMY Overlap(**Contents Design**) → Set Square(**Lettering**).
   - 전체 스케일 1.2(모바일 1.1). Artboard·Pen·Set Square는 추가로 0.95배. Aa 글리프는 폭 7.4, 두께 0.6.
   - 점마다 법선(normal)이 있어 조명: 밝은 면 회색 `vec3(.52)`, 기본 `.17`, 어두운 면 `.03`. 타이틀 글자와 겹치는 점은 **핑크**로 칠함(타이틀을 캔버스 텍스처로 그려 마스크).
   - 드래그로 회전. 로더가 떠 있는 동안 셰이더를 미리 컴파일(끊김 방지), 프레임 간격은 부드럽게 보간.
3. **소개 문구(statement)** — `clamp(26px,3.3vw,48px)`, 행간 1.3, 첫 줄 들여쓰기 16%. **단어 리빌**: 줄마다 마스크, 단어가 아래(110%)에서 올라옴, 단어당 1s `cubic-bezier(.22,1,.36,1)`, 55ms 간격, 화면에 들어올 때 1회.
4. **Arc Row (작업 미리보기)** — 소개 문구 아래 **200px**(모바일 120px) 띄움.
   - 카드 16장(3:4, 폭 `clamp(150px,13vw,230px)`)이 **오목한 원통 안쪽**에 한 줄로. 원통 반지름 `max(뷰폭×0.42, 카드폭×2.5)`, perspective 750px(모바일 600px) — **강한 투시**가 의도.
   - 줄 전체가 옆으로 천천히 흐름(무한 루프). 스크롤 시 가속, 드래그로 밀기, 클릭 시 상세 이동.
   - 가장자리 **흐림**: 마스크 `transparent → #000 26% … 74% → transparent` + 각도에 따른 opacity.
   - 가운데 근처 카드가 0.9~1.6초마다 한 장씩 **뒤집혀(Flip)** 다른 프로젝트로 교체 (화면에 이미 있는 것과 중복 없음). 풀 = 움직이는 썸네일 제외 Work 프로젝트.
   - 레퍼런스: wannathis.one Motion Grid의 “Flip Grid” → “Arc Row”.
5. **Featured work** — 위 여백 240px(모바일 176px). 데스크톱에서 **카드 6장 + 다음 카드 1/4** 보이게: `--cw = (100vw − 거터 − 96px) / 6.25`, 비율 1:1.1, 간격 16px. 1100px 이하 3.25장, 모바일 78vw 1장.
   - 카드 번호 표기 없음. + 버튼으로 펼치면 **이미지 1 + 설명 2칸**(카드 3장 폭). 설명 칸 배경은 프로젝트별 미색(`featured.color`, 밝기 97~98%), 글자 14px.
   - 순서: Rest in Nature → Sandoll Sai-Siot → 퓨어스 → Dingbat Font → Gmarket Sans Contents → 타입브랜딩이 뭔데요? → Hangul Day Exhibit → SandollCloud → Mauritius.
6. **Information(About)** — 라벨 1칸 : 내용 2칸 그리드.
   - (Information) 제목 “형태는 기능을 따른다” + 3줄(지정 줄바꿈, 1280px 이상에서만 nowrap).
   - (Strengths) 2칸. 제목 크기 18px로 Information 제목과 통일.
   - (Capabilities) 3칸: Branding / Graphic & Type / Digital & Motion.
   - ~~(Experience)~~ — 2026-11-04 삭제.
   - (Projects) 3칸 그리드(이름 / 직무 / 기간 — 열이 Capabilities 열과 왼끝 정렬). 행 끝 + 버튼으로 드롭다운: 위 구분선(직무 칸부터, 가운데 위치), 카테고리(이슈·역할·디자인·성과)는 직무 열, 내용은 날짜 열에 정렬. 최신순.
7. **마퀴** — 9개 카테고리 + 작은 이미지, 양끝 마스크.
8. **푸터** — Let’s work together + 이메일 복사, Sitemap, Socials(Instagram, Behance, YouTube, Blog, Dingbat Font, Noonnu), 대형 “Kunminzzang”(g 꼬리 안 잘리게 padding-bottom 0.24em).

## Work 페이지

- 상단 “Selected Work” + 우측 “A curated collection …”. 우상단에 **먹색 구 파티클**(1,600점, 위끝=Selected 윗선, 오른끝=문단 오른끝, 지름 ~130px). three.js는 페이지 로드 후 지연 로딩.
- 그리드 **3열**(1100px 이하 2열, 모바일 1열), 정사각 카드, 상단 제목 + 하단 연도·태그 필.
- 카드 클릭 → 페이지 이동 대신 **바텀 시트**: 좌우 200px 여백(1100px 이하 40px, 모바일 0), 뒤 페이지 축소 + 블러(10px) + 어둡게. 시트 상단 바에 “03 / 56 제목”, ←/→/× 버튼, 방향키·Esc·뒤로가기·아래로 끌어 닫기. URL 해시 `#p-<slug>`로 공유 가능. 시트 안에서는 큰 타이틀 행 숨김(상세페이지 단독으로 열면 타이틀+연도·태그 표시).
- Work 페이지 진입/메뉴 클릭 시 항상 맨 위.

## 상세 페이지

- 타이틀(왼쪽) + 연도·카테고리 필(오른쪽, 연도만 검정 채움).
- 대표 이미지 → Overview(라벨 1 : 내용 2, 메타 표 Client/Role/Team/Services/Period) → 나머지 이미지 → More projects(다음 2개).

## 파비콘

`src/static/favicon.svg` — 핑크 #FF5CB0 라운드 사각(rx 14/64) + 먹색 #171717 마크(사용자 제공 SVG). `favicon-32.png`, `apple-touch-icon.png`(180, 모서리 각짐), `icon-512.png`.
