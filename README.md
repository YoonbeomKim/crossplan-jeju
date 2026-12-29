# 크로스플랜 제주점 — 1차 홍보 홈페이지

정적 웹페이지(HTML/CSS/JS) 한 벌입니다. 별도 빌드·서버 없이 폴더째 올리면 그대로 동작합니다.
모든 경로는 상대 경로라서 독립 저장소 `crossplan-jeju`의 루트(GitHub Pages `https://yoonbeomkim.github.io/crossplan-jeju/`)에서 그대로 동작합니다.

## 폴더 구성

```
crossplan-jeju/
├─ index.html        페이지 뼈대 (섹션 자리만 잡혀 있음)
├─ styles.css        디자인·반응형 스타일
├─ app.js            site-config.js 값을 화면에 그리는 스크립트
├─ site-config.js    ★ 내용·연락처·단가 문구·포트폴리오 설정 (여기만 고치면 됨)
├─ favicon.svg       탭 아이콘
├─ robots.txt        검색엔진 수집 허용 + 사이트맵 위치
├─ sitemap.xml       검색엔진 사이트맵 (배포 URL 기준)
├─ img/              웹용으로 줄인 대표 사진 8장 + OG 대표 이미지(og-image.jpg)
│   ├─ hero-kangjeong.jpg    (히어로 배경)
│   ├─ case-kangjeong-1~3.jpg (강정 크루즈터미널 시공 사례)
│   ├─ case-clinic-door.jpg   (시공 사례: 피부관리실 유리 슬라이딩 도어)
│   ├─ case-meeting-room.jpg  (시공 사례: 회의실 유리 슬라이딩 도어)
│   ├─ case-ceiling.jpg       (시공 사례: 천정마감형)
│   └─ case-bronze.jpg        (시공 사례: 브론즈 강화유리 파티션)
├─ preview-pc.png          PC 화면(1440px) 전체 미리보기
├─ preview-pc-fold.png     PC 첫 화면(1440×900) 미리보기
├─ preview-mobile.png      모바일 화면(390px) 전체 미리보기
└─ preview-mobile-fold.png 모바일 첫 화면(390×844) 미리보기
```

## 자주 바꾸는 것 (site-config.js)

| 바꾸고 싶은 것 | 위치 |
| --- | --- |
| 상호명·하단 '시공·결제 운영' 표기 | `brand.name`, `brand.operatorNote` |
| 전화번호·문자·카카오톡 링크 | `contact.phone`, `contact.phoneHref`, `contact.smsHref`, `contact.kakaoUrl` |
| 상담 시간·시공 지역 | `contact.hours`, `contact.area` |
| 첫 화면 문구·버튼 | `hero` |
| 강점 4가지 | `strengths.items` |
| 원스톱 공간 구축(철거·전기·바닥·도장·가구 연계) | `onestop` |
| 시공 대상 업종(제주 사무실·상가·학원·병원 파티션 등) | `industries` |
| 자주 묻는 질문(FAQ) | `faq` (답변은 `index.html`의 FAQPage JSON-LD와 같은 문구로 유지) |
| 시공 사례(강정 + 공간별 갤러리) | `portfolio.featured`, `portfolio.gallery` |
| 단가 안내 문구 | `products.priceNotice`, 각 제품의 `price`, `products.specs` |
| 진행 절차(5단계) | `process.steps` |
| 마지막 상담 문구 | `contactSection` |

- 사진을 바꾸려면 `img/`에 파일을 넣고 `site-config.js`의 `image`/`src` 값만 파일명으로 바꾸면 됩니다.
- `portfolio.featured`는 강정 크루즈터미널 대표 시공 사례, `portfolio.gallery`는 공간별 시공 사례입니다. 화면에는 지역·본사 구분 없이 '크로스플랜 시공 사례'로 통일해 표기합니다(2026-12-30 수정).
- 단가 숫자는 각 제품의 `price: "실측 후 맞춤 견적"` 자리에 `"H2000 · W1000 기준 172,000원~"`처럼 넣으면 바로 표시됩니다.
- 카카오톡 주소는 현재 잡부스웍스 채널(`http://pf.kakao.com/_tjuxfX`)로 연결돼 있습니다. 크로스플랜 제주점 전용 채널이 생기면 `contact.kakaoUrl`만 교체하면 됩니다.

## 배포

- 독립 공개 저장소: `https://github.com/YoonbeomKim/crossplan-jeju` (`main` 브랜치 루트, GitHub Pages)
- 라이브 주소: `https://yoonbeomkim.github.io/crossplan-jeju/`
- `index.html`의 canonical·OG·JSON-LD, `robots.txt`, `sitemap.xml` 모두 위 주소 기준입니다. 주소가 바뀌면 세 곳을 같이 고칩니다.

## 검색엔진(SEO) 메모

- 제목·설명·OG·본문 제목/설명·업종·FAQ에 제주 지역 결합 키워드를 반영했습니다: `제주 파티션`, `제주 유리 파티션`, `제주 사무실 파티션`, `제주 상가 파티션`, `제주 알루미늄 파티션`, `제주 인테리어 파티션`, `제주 가벽`, `제주 학원 파티션`, `제주 학원 칸막이`, `제주 병원 파티션`, `제주 슬라이딩 도어`, `서귀포 파티션`, `제주 사무실 칸막이`, `제주 파티션 업체`.
- 구조화 데이터(JSON-LD): `HomeAndConstructionBusiness`(서비스 9개·지역·knowsAbout) + `WebSite` + `FAQPage`(7문항).
- 크로스플랜 키워드 벤치마킹 근거: `deliverables/크로스플랜-키워드-벤치마킹-2026-12-26.md`.
- 사양 표기는 `알루미늄 프레임`, `브론즈 강화유리`, `유리 슬라이딩 도어`만 사용합니다(2026-12-25 정정 원칙: 그 외 수치·재질 표기 금지).
- 육지 지명은 노출하지 않습니다. 시공 사례는 "크로스플랜 시공 사례"로만 표기하고 '본사·제주 지점' 구분 표현은 쓰지 않습니다.

## 미리보기

```bash
cd deliverables/crossplan-jeju
python3 -m http.server 8765
# 브라우저에서 http://localhost:8765/ 열기
```

## 이미지 출처

- 강정 사진 4장: 2026-12-22 강정 크루즈터미널 현장 사진(농림축산검역본부 제주지역본부)에서 선별
- 시공 사례 4장: 크로스플랜 네이버 블로그 시공사례(사용 허락 범위). 파일명 `case-clinic-door.jpg`는 피부관리실 유리 슬라이딩 도어 사례.
