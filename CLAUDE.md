# CLAUDE.md — kunminzzang.com

이근민(Kunminzzang) 개인 포트폴리오 사이트. AI 어시스턴트(Claude 등)가 이 저장소에서 작업을 이어받을 때 가장 먼저 읽는 파일입니다.
세부 기록은 `docs/` 에 있습니다.

| 파일 | 내용 |
|---|---|
| `docs/HISTORY.md` | 2026-10-25부터의 작업·결정 기록 (대화 기반, 날짜순) |
| `docs/DESIGN.md` | 디자인 규칙 — 색, 폰트, 여백, 섹션별 사양, 모션 수치 |
| `docs/TODO.md` | 남은 일, 확인이 필요한 사실 |

## 사이트 한눈에

- 주소: https://kunminzzang.com (GitHub Pages, 저장소 `kunminzzang-dot/kunminzzang-dot.github.io`)
- 도메인: Cloudflare Registrar에서 구매 (2026-10-27, 자동 연장, 만료 2027-10-27). DNS는 A 4줄 + `www` CNAME, 전부 **DNS only(회색 구름)**. 주황 구름(Proxied)으로 바꾸면 HTTPS 인증서가 깨진다.
- 배포: `main`에 push → `.github/workflows/deploy.yml`이 `python build.py` 실행 → `dist/`를 Pages에 배포 (1~2분).
- Pages 설정 Source는 **GitHub Actions** (Deploy from a branch 아님). Custom domain = `kunminzzang.com`, Enforce HTTPS 켜짐.

## 구조

```
content/projects/<code>-<slug>/   프로젝트 1개 = 폴더 1개
    project.md                    YAML front matter + 본문(빈 줄로 문단)
    cover.jpg (+cover.mp4/gif)    썸네일. Work에선 정사각, Featured에선 1:1.1로 크롭
    01.jpg 02.gif 03.png …        상세 이미지, 파일명 순서대로 노출. NN.jpg + NN.mp4 = 포스터+영상
src/index.html                    홈 템플릿 (손으로 편집). 아래 자리표시자를 build.py가 채움
    <!--FEATURED--> {{FEATURED_COUNT}} {{FEATURED_BAR}} <!--FLIPGRID-->
src/static/                       그대로 복사 (fonts/, img/ 마퀴 이미지, favicon.*)
build.py                          content → dist/ (work.html, p-<slug>.html, 이미지 변환)
```

- `code`가 클수록 Work 목록 위쪽. 새 프로젝트는 현재 최대값 다음 번호(076 다음 → 077).
- 폴더명 `<code>-<slug>`의 slug가 상세 URL(`p-<slug>.html`)이 된다. 공유된 링크가 깨지니 기존 slug는 바꾸지 않는다.
- `work: false` → Work 목록에서 빠지고 Featured에만 노출 (예: `900-dingbat-font`, `links:`로 외부 링크).
- `featured:` 블록(order, title, meta, text, color)이 있으면 홈 Featured work 카드가 된다. order 순 정렬.

### project.md 필드

```yaml
title: Rest in Nature
year: 2026
tags: [Contents, Package, Motion]
client: 레스트인네이처        # 선택
role: 콘텐츠, 패키지 디자인    # 선택
team: ABBG                   # 선택
period: 2026.01 – 2026.03    # 선택, 없으면 year
results: [성과 1, 성과 2]      # 선택, 상세 Overview에 불릿
work: true                   # false면 Work에서 숨김
featured:
  order: 1
  title: Rest in Nature      # 카드 제목 (없으면 title)
  meta: 2026 · Contents · Package · Motion
  text: + 버튼을 눌렀을 때 나오는 1~2문장
  color: hsl(30 45% 97.4%)   # 설명 칸 미색 배경 (밝기 97~98%)
links:                       # work:false일 때 외부 링크
  - {label: 사이트 보기 ↗, url: https://…}
```

## 이미지 파이프라인 (build.py)

- 상세 이미지: 가로 2000px 초과 또는 PNG → JPEG q86, 4:4:4 서브샘플링(글자 많은 작업이라 색번짐 방지). 이미 2000px 이하 JPG는 **재압축하지 않고 그대로 복사**. 같은 이름의 WebP(q84)도 만들고 `<picture>`로 제공.
- GIF(애니메이션) → MP4 (H.264, crf 23, 최대 1400px) + 첫 프레임 JPG 포스터.
- 카드 썸네일: `tw/<code>-1000.webp` 정사각 크롭(가운데). Featured용 원본 비율은 `c/<code>.jpg`.
- 움직이는 썸네일은 `data-src` 지연 재생(화면 근처에서만 로드·재생).
- 원본 고해상도 파일은 사용자 Mac `~/Desktop/이전 클라/이근민/minzzang-archive/.../projects/` 에 있음 (저장소엔 웹용만).

## 로컬 빌드

```
pip install pillow pyyaml     # ffmpeg도 필요
python3 build.py              # 처음엔 1~2분, 이후엔 바뀐 파일만
cd dist && python3 -m http.server
```

## 작업 규칙 (사용자 선호)

- 사용자와는 **한국어 반말, 짧고 바로 실행 가능한 답**. 설명 장황하게 하지 않기.
- 디자인 수정은 숫자로 지시하는 경우가 많다(“여백 2배”, “1pt 줄여”, “5% 줄여”). 정확히 그 값으로 반영.
- 애매한 지시는 반대로 해석하기 쉽다 — 예: “투시 조금 과하게 되나?” = **더 과하게 해달라**는 뜻이었다. 방향이 헷갈리면 짧게 확인.
- 레퍼런스 링크를 주면 해당 템플릿/섹션 **이름을 정확히** 찾아서 따라 한다 (예: wannathis Motion Grid의 “Flip Grid”, “Arc Row”).
- 과한 장식은 싫어함(글로우, 지구본 등 제거 이력). 부드럽고 은은한 모션 선호.
- 사실(연도, 클라이언트 설명, 성과 수치)을 지어내지 않는다. 지어낸 문구가 있으면 반드시 표시하고 확인 요청.
- 변경 후엔 실제 화면(데스크톱+모바일)을 캡처해 확인하고, 확인 못 한 부분은 그렇다고 말한다.

## 공개 저장소 주의

이 저장소는 **Public**이다. 전화번호, 집 주소, 생년월일, 카드 정보, CV 원본 PDF 같은 개인정보는 절대 커밋하지 않는다. 사이트에 공개하는 연락처는 이메일(kunminzzang@gmail.com)뿐.

## 커밋

커밋 메시지 끝에 작성 도구 표기를 붙인다 (예: `Co-Authored-By: Claude …`). push 전 `git pull --rebase origin main`.
