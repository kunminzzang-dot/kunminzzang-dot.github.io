# HISTORY.md — 작업 기록

Claude와의 대화(2026-10-25 ~ )에서 내린 결정을 날짜순으로 정리. 원문 대화 로그는 남아 있지 않아, 결정과 이유 위주로 재구성했다. 개인정보(연락처·주소 등)는 의도적으로 뺐다.

## 2026-10-25 · 출발
- 기존 minzzang.com(Cargo)과 별개인 새 포트폴리오를 만들기로 함. minzzang.com 자료(카피, 링크, Behance 9개 프로젝트) 수집.
- Cargo API로 54개 프로젝트 이미지 226장 + 썸네일 54장을 사용자 Mac으로 내려받음 (`download.command`, `thumbnails.command`). 폴더명 `NNN_제목_연도_카테고리`가 원래 사이트 순서.

## 2026-10-25~26 · 히어로·디자인 방향
- 히어로 3D 파티클: 한글 자모·“근민” 글자 시도 → 폐기. IKEA 조명 파티클, Phi 포스터 레퍼런스로 Orbit / Infinity / Cube 등 형태 모핑. 글로우, 지구본, 일부 형태는 과하다는 피드백으로 제거.
- 레이아웃은 Justin 템플릿 구조(흰 배경/검정), 큰 타이틀 Instrument Serif, 메뉴·제목 Newsreader, 본문 시스템 폰트. 타이틀 “Form follows function”(마침표 없음).
- 파티클 색: 올리브/핑크 → 그라데이션 → **전부 핑크(#FF5CB0)**.
- 인트로: “Who are you?” 게이트 등 여러 시도 → 검은 화면 타자기 “Who made this? / Damn, it’s me.” 핑크 그라데이션으로 확정.
- 섹션: Fuel 스타일 사선 스크롤 시트, 마퀴(9개 카테고리), Archive 삭제, Featured는 teamfoliopro 스타일 펼침 카드, Work는 paul-michel 구조.
- 한글 폰트 Wanted Sans, 자간 -10.

## 2026-10-26 · 내용
- CV·포트폴리오 PDF 기반으로 소개 문구, 경력, 프로젝트 설명 반영. 전화·주소·생년월일은 사이트에 넣지 않기로 함 (이메일만).
- Featured 순서 지정, 프로젝트 목록 엑셀 정리.

## 2026-10-27 · 다듬기 + 배포
- 소개 문구 ↔ Featured 여백 2배, 카드 번호 삭제, 한글 제목 1pt 작게, Information/Strengths 제목 크기 통일.
- 경력: Freelance → **알파브라더스 : ABBG / 그래픽디자이너 / 2025.04 – Now**, 영문 회사명 삭제, 산돌 직무 “브랜드디자이너”. 열 정렬을 Capabilities 열에 맞춤.
- Featured 썸네일 교체(사이시옷, 지마켓, 산돌구름), 흰 배경 썸네일 테두리, 설명 칸 미색(프로젝트별, 채도↑ 밝기↑), 회색 띠 제거.
- Featured에 Dingbat Font(2번, 링크: dingbatfont.netlify.app / 눈누), Rest in Nature(1번), 퓨어스(3번) 추가. 9장 → “6장 + 1/4” 레이아웃.
- Education 삭제 → **Projects** 섹션(CV 3건 + 디자인 구독제 + 딩벳폰트 제작), 드롭다운 상세, 최신순.
- 소개 문구에 Framer 레퍼런스 2번 “word reveal” 적용.
- Work: minzzang.com과 같은 순서·같은 54개(+2) 프로젝트, 원본에서 화질 재추출(최대 2000px, 4:4:4), 3열 그리드, 바텀 시트, 우상단 구 파티클.
- 폰트 상세 콘텐츠 작업 6개 제목에 “Contents” 추가 (폰트를 만든 것으로 오해 방지). URL slug는 유지.
- 히어로 파티클을 그래픽 디자인 에셋 모양으로 교체: 미리보기 A(입체 핑크) → **A 먹색 + 4개 추가** → Modular Grid·Color Swatch 제외, Artboard & Crop을 1번으로. 라벨은 카테고리명. 타이틀 겹침 부분 핑크.
- 인트로 세션당 1회, 파티클 첫 프레임 끊김 개선.
- Work 로딩 최적화(WebP 썸네일, 영상 지연 재생, three.js 지연 로딩).
- 저장소를 content 기반 구조 + `build.py` + GitHub Actions로 재구성 → GitHub Pages 배포.
- 도메인 kunminzzang.com 구매(Cloudflare, $10.46/년) 및 연결, HTTPS 적용.

## 2026-11-04
- Information에서 **Experience 삭제**.
- 파비콘: 핑크 배경 + 사용자 마크.
- 소개 문구와 Featured 사이에 작업 미리보기 섹션: 3D 캐러셀(오해) → **Flip Grid**(16장) → **Arc Row** 구도 + 플립 유지. 투시는 “더 과하게”, 가장자리 점점 흐리게.

## 2026-11-26
- 이 문서들(CLAUDE.md, docs/) 작성 — 대화 기록을 저장소로 옮김.
- 공유 미리보기: 홈·Work는 `src/static/og.jpg`(1200×630, 흰 바탕 + 파비콘 마크 + “Form follows function”), 상세는 커버를 1200×630 가운데 크롭한 `og/<code>.jpg`. 설명은 본문 첫 문단(140자).
- `build.py`가 `sitemap.xml`(홈+Work+상세), `robots.txt`를 생성.
