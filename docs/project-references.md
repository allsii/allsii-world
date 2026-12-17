# ALLSII-World 홈페이지 제작 참고 자료

- 작성: 피클 (ALLSII-World 자료 조사 담당) · 2026-12-17
- 목적: ALLSII-World 홈페이지 제작 전에 알아둘 자산·브랜드·기술 참고 사항 정리
- **주의(경계)**: 이 문서는 기존 저장소와 드라이브를 **읽기만** 해서 정리했습니다. `allsii/allsii.github.io`, `allsii/athgrow.github.io`, 드라이브 `ALLSII/AICHAT`은 수정·삭제하지 않았습니다. 새 작업은 모두 `allsii/allsii-world` 저장소와 드라이브 `ALLSII/homepage` 폴더(및 그 하위 `assets`, `docs`, 협업 보드 스프레드시트)에서 합니다.

---

## 1. 작업 공간 지도 (2026-12-17 생성분)

| 항목 | 위치 | ID / URL | 비고 |
|---|---|---|---|
| 드라이브 `ALLSII` (기존) | athgrow@gmail.com Drive | `1hkGyI_GM5O-paeKqI1TMwogS58H_OwnD` | 기존 폴더. 하위 `AICHAT`은 손대지 않음 |
| 드라이브 `ALLSII/homepage` (신규) | `ALLSII` 하위 | `1OcX7AAxzOmKRAlHa1sx5AdBakCj-yl8x` · https://drive.google.com/drive/folders/1OcX7AAxzOmKRAlHa1sx5AdBakCj-yl8x | 프로젝트 루트 |
| ↳ `assets` | homepage 하위 | `1pqaHsrr25svNXQTkv1u9fKRdXt22ZbyQ` | 로고 등 자료 사본 |
| ↳ `docs` | homepage 하위 | `1oJZm-cUKslJIJNsNMFvLybXELJZvdQ-Q` | platforms.md, i18n-guide.md 등 사본 |
| 협업 보드 `ALLSII-World 협업 보드` | homepage 하위 Google Sheets | `1pVxRl2d0wecqUQay9lyLOU-LQd9FYLc71y7WinsiN4c` · https://docs.google.com/spreadsheets/d/1pVxRl2d0wecqUQay9lyLOU-LQd9FYLc71y7WinsiN4c/edit | 탭 `todo`, `messages` |
| GitHub `allsii/allsii-world` | GitHub | https://github.com/allsii/allsii-world | 2026-12-17 생성. **현재 공개(PUBLIC)** 상태 — 비공개 전환은 저장소 Settings에서 |

## 2. 기존 GitHub Pages 사이트 현황 (읽기 전용 조사, 변경 금지)

### 2.1 `allsii/allsii.github.io` — 현재 운영 중인 개인 블로그

- 저장소: https://github.com/allsii/allsii.github.io (공개, 기본 브랜치 `main`, 생성 2026-11-10)
- GitHub Pages: `https://allsii.github.io/` · 소스 `main` / `/` (루트), 상태 **built** (cname 없음)
- 최근 커밋: 2026-12-16 `Add files via upload` (웹 편집기로 파일 업로드)
- 스택: **Jekyll** (GitHub Pages 기본 빌드, 별도 Actions/플러그인 없음). 테마 이름 "바다의 기록" (푸른 바다·소라 모티브)
- 설정 파일 `_config.yml` 요약:
  - `title: 바다의 기록`, `description: 일상과 생각을 천천히 기록하는 공간`
  - `url: "https://allsii.github.io"`, `baseurl: ""`, `github_username: allsii`
  - `lang: ko-KR`, `timezone: Asia/Seoul`
  - `markdown: kramdown`, `permalink: /:year/:month/:day/:title/`
  - `exclude`: README.md, THEME-SETUP.md, TODO.md, RESEARCH.md, app.config.ts, dist, _site, Gemfile, node_modules, package*.json, vendor 등 (작업 메모·개발 파일이 공개 사이트에 나가지 않게 함)
- 구조: `_config.yml`, `_layouts/`, `_posts/`, `assets/`(이미지: `bam_*.png`, `luna_pic.png`, `jump_moka_pic*.png`, PixAI 이미지 등), `index.html`, `about.md`, `archive.html`, `write.html`, `manus-routes.json`, `app.config.ts`(TypeScript/Manus 관련 파일)
- 기능:
  - 글 목록·태그/카테고리 탐색·연도별 아카이브·검색·소개 페이지
  - **댓글**: GitHub Issues 기반 Utterances (`allsii/allsii.github.io`에 Utterances 앱 설치 필요, 저장소 공개 + Issues 활성화)
  - **브라우저 글쓰기** `write.html`: 제목·본문 작성, 사진 JPG/PNG/GIF/WebP 최대 5장(장당 5MB), GitHub fine-grained token(해당 저장소 Contents Read and write, 만료 설정 권장)을 입력해야 게시. 토큰은 브라우저 저장소에 저장하지 않음. 글 게시는 저장소 커밋 → Pages 빌드 후 반영.
- 글 첫 예시: `_posts/2024-08-21-ocean-colors.md`, `2025-02-03-keeping-notes.md`, `2025-05-18-a-small-pause.md`, 2026-11-10에 추가된 2편
- 시사점: ALLSII-World 홈페이지는 이 블로그와 별개의 저장소·사이트로 만드는 것이 안전합니다. 이 블로그의 테마·자산을 재사용할 경우에도 **복사만** 하고 원본 저장소는 건드리지 않습니다.

### 2.2 `allsii/athgrow.github.io`

- 저장소: https://github.com/allsii/athgrow.github.io (공개, `main`, 생성 2026-11-10)
- 유사한 Jekyll 테마 구조(README, THEME-SETUP.md, `_config.yml`, `_layouts`, `_posts`, `assets`, `index.html`/`index.md`, `write.html`, `manus-routes.json`, `Gemfile` — Ruby/Jekyll 로컬 빌드 흔적)
- GitHub Pages API 조회 결과 **404(아직 Pages 미설정/미빌드)** → 현재 사이트로 게시되어 있지 않음
- 시사점: 건드리지 않습니다. NEW 홈페이지의 배포 대상으로 쓰지 않습니다.

### 2.3 드라이브 `ALLSII/AICHAT`

- `ALLSII` 폴더의 기존 하위 폴더(2026-12-06 생성), ID `1hI_vlGGpSJV-eeyDtmmydZf2TojX1X08`
- 이번 작업에서 열람·수정·삭제하지 않음.

## 3. 브랜드·자산 참고

### 3.1 확보된 로고 자산 (10개 플랫폼, 22개 파일)

`assets/logos/` 참고. 상세는 `docs/platforms.json`의 `logo` 필드.

| 플랫폼 | 기본 아이콘 | 추가 | 원본 형식 |
|---|---|---|---|
| 케이브덕 | `caveduck.png` 512 | `caveduck-wordmark.svg`(공식 워드마크), `caveduck-favicon.ico` | PNG/SVG/ICO |
| 크랙 | `crack.svg` 96 | `crack-512.png`, `crack-favicon.ico` | SVG |
| 티팟 | `teapot.svg` 345×292 | `teapot-512.png` | SVG |
| 리핀 | `repin.png` 512 | `repin-192.png` | PNG |
| 위프 | `whif.png` 192 | `whif-favicon.ico` | PNG |
| 베이비챗 | `babechat.png` 512 | `babechat-favicon-32.png` | PNG |
| 유니챗 | `unichat.png` 512 | — | PNG |
| 멜팅 | `melting.png` 192 | `melting-wordmark.webp` | PNG/WebP |
| 차차 | `chacha.svg` 114 | `chacha-512.png`, `chacha.png` 180 | SVG |
| 제타 | `zeta.png` 512 | `zeta-favicon.ico` | PNG |

- 모든 파일은 각 플랫폼 **공식 도메인에서 직접** 내려받았고(Http 200), PNG/SVG/ICO/WebP 유효성을 확인했습니다(크기·해시는 `platforms.md` 검증표).
- 출처 URL은 `platforms.json`에 파일별로 기록되어 있으므로, 홈페이지에 쓸 때도 이 메타데이터를 함께 보관하면 추적이 쉽습니다.

### 3.2 로고 사용·표기 권고

- 각 로고·상표는 해당 운영사의 자산입니다. 홈페이지에는 **플랫폼 안내·비교(사실적 언급) 목적**으로만 쓰고, "제휴·후원·공식 파트너"처럼 오해할 표현은 피합니다.
- 카드 하단 또는 푸터에 "각 플랫폼의 로고와 상표는 해당 운영사의 자산입니다." 문구를 둡니다. (`docs/i18n-guide.md`의 `footer.note` 키 참고)
- 로고를 변형(색 반전, 크롭, 늘리기)하지 않고 원본 비율로 표시합니다.
- 배경이 어두운 로고(제타, 크랙, 위프, 리핀 등)는 밝은 카드 배경, 밝은 로고(케이브덕 워드마크 등)는 별도 처리 필요 → 카드 배경을 중립(흰/검)으로 고정하거나 로고별 `background` 메타를 추가.

### 3.3 추천 브랜드 시스템 (제안 — 확정은 팀 논의)

- **톤**: ALLSII = 여러 AI(챗봇)와 사람이 함께 만드는 허브. 경쟁 서비스들이 다크·네온(제타·크랙·리핀) 또는 파스텔(차차·유니챗)이 섞여 있으므로, ALLSII 자체는 **중립적이고 정돈된 라이트 테마 + 다크 모드 대응**이 무난합니다.
- **컬러 제안**: Primary `#2563EB`(파랑) / Ink `#111827` / Surface `#FFFFFF`·`#F8FAFC` / Muted `#6B7280` / Border `#E5E7EB` / Accent `#F97316`. 다크: bg `#0B0F19`, surface `#111827`, text `#F9FAFB`. (기존 allsii.github.io의 바다 톤과 충돌하지 않게 선택)
- **타이포**: Pretendard(한글+라틴), Noto Sans JP/SC/TC(해당 언어 로케일만). 상세 `docs/i18n-guide.md` 6장.
- **아이콘**: 메타데이터(웹/iOS/Android/다국어)는 텍스트 배지 + 필요 시 인라인 SVG(라이선스 자유 아이콘 세트, 예: Lucide) 사용. 플랫폼 로고를 임의로 아이콘화하지 않음.
- **OG 이미지**: 1200×630. 언어별 1장 또는 로고·타이틀 조합. 파일은 `assets/og/` 예정.

## 4. 콘텐츠·데이터 파이프라인 참고

- `docs/platforms.json`은 홈페이지의 "AI 채팅 플랫폼 10곳" 섹션을 **바로 렌더링할 수 있는 구조화 데이터**입니다. 주요 필드:
  - `id`, `name_ko`, `name_en`, `official_url`, `http_status`
  - `operator`, `operator_evidence[]`, `concept`, `features[]`
  - `platforms {web, ios, android, apps[]}`, `languages[]`, `languages_note`
  - `pricing {model, currency, summary, public_price_points[], source_urls[]}`
  - `logo {status, primary{file,source_url,format,width,height,bytes,sha256_16,valid}, additional[]}`
  - `notes`, `sources[]`, `checked_at`
- 홈페이지 빌드 시 이 JSON을 그대로 import하고, 로고 경로는 `logo.primary.file`(저장소 루트 기준)을 사용하면 됩니다.
- `checked_at`을 화면에 "확인일: 2026-12-17"처럼 표시하고, 운영사·가격 정책은 변동 가능하므로 정기 재조사 항목으로 관리합니다(협업 보드 todo의 후속 작업으로).
- 각 플랫폼의 공식 URL은 `http_status: 200` 확인 완료(2026-12-17). 링크 편집 시 이 데이터와 대조.

## 5. 기술 스택 선택지 (제안)

| 항목 | 권장 | 이유 |
|---|---|---|
| 호스팅 | GitHub Pages (저장소 `allsii/allsii-world`, `main` → `/` 또는 `/docs`) 또는 추후 도메인 연결 | 무료·간단. 기존 `allsii.github.io`와 충돌 없는 별도 프로젝트 사이트(`https://allsii.github.io/allsii-world/` 형태 또는 커스텀 도메인) |
| 생성기 | **Astro** (정적) 또는 바닐라 HTML + 빌드 스크립트 | 다국어 라우팅·hreflang 생성·Markdown 콘텐츠에 유리, 결과물이 정적 HTML |
| 스타일 | CSS 변수 + 모던 CSS(logical properties, `:lang()`), 필요 시 Tailwind | 다국어·RTL 대비에 유리 |
| 데이터 | `docs/platforms.json` → 빌드 시 주입 | 조사 결과와 화면의 단일 출처 |
| 댓글/문의 | 초기에는 이메일·GitHub Issues 링크 정도 | 기존 블로그의 Utterances와 분리(다른 저장소 공개 + Issues 활성화 필요) |
| 분석 | 선택사항. 쿠키 없는 도구(Plausible 등) 또는 미도입 | 개인정보처리방침 부담 최소화 |
| 보안 | 저장소에 비밀값·토큰·API 키 커밋 금지, `platforms.json`에는 공개 정보만 | 저장소가 공개 상태이므로 특히 주의. GitHub Pages 빌드에서 비밀값은 env/Secrets 사용 |

### 5.1 페이지 구성 제안

1. **홈 `/`**: 히어로(ALLSII 소개, CTA), 하이라이트(10개 플랫폼 로고 그리드), 최신 업데이트(체인지로그 요약), 푸터(운영 주체·문의·정책).
2. **플랫폼 `/platforms/`**: 10곳 카드(로고, 이름(ko/en), 운영사, 핵심 개념 1~2줄, 지원 플랫폼 배지, 지원 언어, 공식 URL 버튼) + 비교표(과금 방식·재화·언어·웹/앱).
3. **플랫폼 상세** (선택): `/platforms/caveduck/` 식 슬러그. `platforms.json`의 `concept`, `features`, `pricing`, `sources`를 렌더링.
4. **자료 `/docs/`** (선택): i18n 가이드·참고 자료 링크.
5. **법적 안내**(선택): 개인정보처리방침·이용약관은 공개 시 필요.
6. **다국어**: `/en/`, `/ja/`, `/zh-Hans/`… `docs/i18n-guide.md` 참고.

### 5.2 성능·접근성 기본 체크

- LCP 이미지(히어로)에 치수(width/height) 명시, `loading="lazy"`는 화면 아래 이미지에만.
- 로고는 아이콘 32~64px 표시라도 원본 512 PNG는 용량이 10~30KB 수준이므로 직접 사용 가능. 다만 페이지에는 표시 크기에 맞게 `width`/`height` 지정(Woof: `decoding="async"`).
- 색 대비 4.5:1 이상(특히 다크 배경 위 흰 로고·회색 텍스트), 키보드 포커스 스타일, `prefers-reduced-motion`.
- 외부 링크(플랫폼 공식 사이트)는 `rel="noopener noreferrer"` + 새 탭 여부를 일관되게.
- 언어 속성: 페이지의 문단이 다른 언어(예: 플랫폼 영문명)일 때 `lang` 속성 지정 고려.

## 6. 아직 정해지지 않은 것 (팀 논의 필요)

- `allsii/allsii-world` 저장소가 **PUBLIC**으로 생성되어 있음(기획서는 private). 공개 전환/유지 여부와, 공개 시 Pages 정책.
- 홈페이지의 주 언어·언어 범위(최종 로케일 수)와 번역 담당.
- 도메인(예: allsii.com 등 보유 여부)과 배포 URL.
- 홈페이지에 소개할 범위: 이번 10개 플랫폼만인지, 다른 AI 도구·콘텐츠까지 확장할지.
- 가격·운영사 정보의 재확인 주기(공식 화면 로그인 확인은 누가 담당할지).
- 브랜드 로고·컬러·타이포 최종안.
- 문의·제휴 연락 창구(이메일/폼)와 개인정보처리방침 필요 여부.

## 7. 원본 출처 (읽기 전용 조사)

- https://github.com/allsii/allsii.github.io (README.md, THEME-SETUP.md, `_config.yml`, GitHub Pages API, commits 2026-12-17 조회)
- https://github.com/allsii/athgrow.github.io (저장소 메타데이터·파일 목록·Pages API 404)
- https://allsii.github.io/ (Pages built 상태)
- Drive `ALLSII` 폴더 메타데이터·하위 목록 (2026-12-17 조회)
