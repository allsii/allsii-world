# ALLSII 홈페이지 다국어(i18n) 지원 자료

- 작성: 피클 (ALLSII-World 자료 조사 담당) · 2026-12-17
- 대상: ALLSII-World 홈페이지(정적 사이트를 우선 가정, GitHub Pages 등 정적 호스팅 가능)
- 요약: **ko 기본 + en / ja / zh(간체·번체) 서브패스 라우팅**, 파일 기반 번역 사전(JSON), 자기 참조 hreflang + x-default, CJK·라틴 폰트 서브셋 분리 로딩, `Intl` API 기반 날짜·숫자·통화 서식, RTL은 나중에 붙여도 구조가 무너지지 않게 처음부터 구조적 CSS 속성을 쓰는 것을 권장합니다.

---

## 1. 언어 범위와 우선순위

| 우선순위 | 로케일 코드 | 경로 예 | 비고 |
|---|---|---|---|
| 0 (기본) | `ko` / `ko-KR` | `/` | 원문 언어. 루트 그대로 서비스 |
| 1 | `en` / `en-US` | `/en/` | 글로벌 기본 |
| 1 | `ja` / `ja-JP` | `/ja/` | AI 캐릭터 플랫폼(제타·케이브덕·차차·위프·멜팅 등)의 주요 시장 |
| 2 | `zh-Hans` (`zh-CN`) | `/zh-Hans/` 또는 `/zh-CN/` | 간체. 초기에는 하나의 `zh`로 합쳐도 됨 |
| 2 | `zh-Hant` (`zh-TW` / `zh-HK`) | `/zh-Hant/` 또는 `/zh-TW/` | 번체. 간체와 별개 번역·용어 |

- **처음부터 5개 로케일을 무리하게 늘리기보다 ko → en → ja → zh 순으로 번역을 채우고, 비어 있는 로케일은 hreflang에 넣지 않는 것이 안전합니다.** 번역이 없는 페이지를 hreflang으로 가리키면 검색엔진이 오류로 처리합니다.
- 로케일은 BCP 47 태그를 씁니다(`ko-KR`, `en-US`, `ja-JP`, `zh-Hans-CN`, `zh-TW`). 중국어는 `zh-Hans`/`zh-Hant`처럼 문자 체계를 명시합니다.
- 경쟁 서비스 참고: 케이브덕 11개, 위프 14개, 멜팅 10개, 제타 3개(ko/ja/en), 차차 2개(ja/en) 로케일을 운영합니다(2026-12-17 확인, `docs/platforms.md`).

## 2. URL 라우팅 전략

### 권장안 A — 기본 언어는 루트, 나머지는 서브패스 (추천)

```
/                → ko (기본, x-default)
/en/             → English
/ja/             → 日本語
/zh-Hans/        → 简体中文
/zh-Hant/        → 繁體中文
/platforms/      → ko 페이지
/en/platforms/   → en 페이지
```

- 장점: 기존 `allsii.github.io`(Jekyll, 루트 서비스)와 습관이 같고, 정적 호스팅(GitHub Pages)에서 디렉터리 복사만으로 동작.
- `x-default`는 루트(`/`)를 가리킵니다.
- 기본 언어(ko)에는 `/ko/` 경로를 만들지 않습니다. 굳이 만들면 `/ko/`→`/` 중복이 생깁니다.

### 대안 B — 모든 언어를 서브패스로

```
/ → /ko/ 로 302 리다이렉트 (또는 언어 선택 페이지)
/ko/  /en/  /ja/  /zh-Hans/
```

- 언어별로 완전히 대칭인 구조가 필요할 때(예: 언어별 루트 디자인이 다를 때) 유리.
- 단, 루트가 리다이렉트가 되면 x-default를 `/ko/`로 두고 `/`는 hreflang에 넣지 않습니다.

### 피할 것

- 쿠키/브라우저 언어만 보고 자동 리다이렉트하고 돌아올 경로가 없는 것(검색 크롤러·번역 인덱싱에 불리). 자동 선택을 하더라도 상단에 명시적 언어 전환 링크와 `?lang=`/경로 기반 URL이 있어야 합니다.
- 한 페이지 안에서 언어를 바꾸는 `?locale=en` 쿼리만 쓰는 것(별도 URL로 인식되지 않아 인덱싱이 약함). 서브패스 + hreflang을 기본으로 합니다.
- 언어별 도메인(`allsii.com`/`allsii.jp`)은 .kr 도메인을 이미 보유한 게 아니라면 비용·인증서·운영 부담이 커서 지금은 불필요합니다.

### 정적 사이트 디렉터리 예시

```
site/
  index.html            # ko
  en/index.html
  ja/index.html
  zh-Hans/index.html
  shared/
    i18n/
      ko.json
      en.json
      ja.json
      zh-Hans.json
    fonts/
      PretendardVariable.subset.woff2
      NotoSansJP.subset.woff2
      NotoSansSC.subset.woff2
```

## 3. SEO — hreflang·canonical·sitemap

### 올바른 hreflang 규칙

1. **자기 참조(self-referencing)** — 각 페이지의 hreflang 목록에 자기 자신의 언어·URL도 포함합니다.
2. **상호 링크(return links)** — A → B가 있으면 B → A도 있어야 합니다. hreflang은 항상 `<head>`에 넣습니다.
3. **절대 URL**을 씁니다(상대경로 금지).
4. **x-default** — `ko`, `en`, `ja`로 지정된 x-default는 `https://allsii.example/`(한국어 루트) 또는 언어 선택 페이지.
5. **리다이렉트되는 URL을 hreflang 대상으로 쓰지 않습니다.**
6. `canonical`은 각 언어 페이지 **자기 자신**을 가리킵니다. 서로 다른 언어 페이지를 canonical로 묶지 않습니다.
7. hreflang만 걸고 `noindex`가 걸려 있으면 무시됩니다.

```html
<!-- /en/platforms/ 의 <head> -->
<link rel="canonical" href="https://allsii.example/en/platforms/">
<link rel="alternate" hreflang="ko" href="https://allsii.example/platforms/">
<link rel="alternate" hreflang="en" href="https://allsii.example/en/platforms/">
<link rel="alternate" hreflang="ja" href="https://allsii.example/ja/platforms/">
<link rel="alternate" hreflang="zh-Hans" href="https://allsii.example/zh-Hans/platforms/">
<link rel="alternate" hreflang="x-default" href="https://allsii.example/platforms/">
```

### sitemap

- 각 언어별 URL을 모두 나열하고, 페이지마다 `xhtml:link` alternate 세트를 붙입니다.
  ```xml
  <url>
    <loc>https://allsii.example/en/platforms/</loc>
    <xhtml:link rel="alternate" hreflang="ko" href="https://allsii.example/platforms/"/>
    <xhtml:link rel="alternate" hreflang="en" href="https://allsii.example/en/platforms/"/>
    <xhtml:link rel="alternate" hreflang="x-default" href="https://allsii.example/platforms/"/>
  </url>
  ```
- 정적 사이트라면 빌드 스크립트에서 라우트 목록으로 `sitemap.xml`을 생성합니다. 언어가 비는 URL은 sitemap에서도 뺍니다.
- `robots.txt`에 sitemap 위치를 적고, `public/robots.txt`로 제공합니다.

### 메타데이터 다국어화

- `<html lang="en">`, `<title>`, `<meta name="description">`, Open Graph(`og:title`, `og:description`, `og:locale`, `og:locale:alternate`), `twitter:*`를 로케일별로 생성합니다.
- OG 이미지에 글자가 들어간다면 로케일별 이미지(예: `og-en.png`)를 만들거나 글자를 빼고 로고만 둡니다.
- 번역 키의 `meta.title`, `meta.description`을 다른 키와 같은 사전에 두면 빠뜨림을 줄일 수 있습니다.

## 4. 번역 키 JSON 구조

### 기본 원칙

- **UI에 보이는 한국어 문자열을 코드에 직접 쓰지 않고**, 의미 기반 키(`hero.title`, `nav.platforms`)로 참조합니다.
- 키 이름은 **내용이 아니라 역할** 기준으로 영구히 유지합니다. 문구가 바뀌어도 키는 바뀌지 않게 합니다.
- **중첩(namespace) 구조**로 화면·섹션별로 나눕니다.
- HTML 태그를 문자열 안에 넣지 않습니다. 링크·굵게 등은 컴포넌트에서 키를 나누거나 `<Trans>` 같은 줄바꿈 슬롯으로 처리합니다.
- 변수는 `{name}` 형태, 복수형·선택지는 ICU MessageFormat 문법을 권장합니다(`{count, plural, one {#개} other {#개}}`).
- 번역 품질을 위해 `_meta.locale`, `_meta.version`, 용어집(glossary)을 함께 둡니다.
- 빠진 키는 빌드 시점에 스크립트로 검사합니다(경고 → CI 실패). 기본 언어 ko 키 집합을 기준으로 다른 로케일이 누락된 키를 리포트합니다.

### 예시: `shared/i18n/ko.json`

```json
{
  "_meta": { "locale": "ko", "version": 1, "fallback": "ko" },
  "common": {
    "brand": "ALLSII",
    "languageName": "한국어",
    "nav": { "home": "홈", "platforms": "플랫폼", "about": "소개", "contact": "문의" },
    "actions": { "learnMore": "더 보기", "viewOnSite": "공식 사이트에서 보기", "copyLink": "링크 복사", "copied": "복사됨" }
  },
  "meta": {
    "home": { "title": "ALLSII — AI 콘텐츠 허브", "description": "AI 채팅 플랫폼과 도구를 한 곳에서 안내하는 ALLSII 홈페이지." }
  },
  "hero": {
    "title": "AI와 함께 만드는 세상",
    "subtitle": "10개 AI 채팅 플랫폼을 한눈에 비교하고 공식 정보로 이동하세요.",
    "cta": "플랫폼 둘러보기"
  },
  "platforms": {
    "heading": "AI 채팅 플랫폼",
    "count": "총 {count, plural, other {#곳}}",
    "badge": { "web": "웹", "ios": "iOS", "android": "Android", "multilingual": "다국어 지원" },
    "operatorLabel": "운영사",
    "languagesLabel": "지원 언어",
    "checkedAt": "확인일: {date}"
  },
  "footer": {
    "rights": "© {year} ALLSII. 모든 권리 보유.",
    "note": "각 플랫폼 로고와 상표는 해당 운영사의 자산입니다."
  }
}
```

### 예시: `shared/i18n/en.json`

```json
{
  "_meta": { "locale": "en", "version": 1, "fallback": "ko" },
  "common": {
    "brand": "ALLSII",
    "languageName": "English",
    "nav": { "home": "Home", "platforms": "Platforms", "about": "About", "contact": "Contact" },
    "actions": { "learnMore": "Learn more", "viewOnSite": "Open official site", "copyLink": "Copy link", "copied": "Copied" }
  },
  "meta": {
    "home": { "title": "ALLSII — AI Content Hub", "description": "Explore AI chat platforms and tools in one place." }
  },
  "hero": {
    "title": "Create worlds with AI",
    "subtitle": "Compare ten AI chat platforms at a glance and jump to each official site.",
    "cta": "Browse platforms"
  },
  "platforms": {
    "heading": "AI chat platforms",
    "count": "{count, plural, one {# platform} other {# platforms}}",
    "badge": { "web": "Web", "ios": "iOS", "android": "Android", "multilingual": "Multilingual" },
    "operatorLabel": "Operator",
    "languagesLabel": "Languages",
    "checkedAt": "Checked: {date}"
  },
  "footer": {
    "rights": "© {year} ALLSII. All rights reserved.",
    "note": "Platform logos and trademarks belong to their respective owners."
  }
}
```

### 사용 예시 (프레임워크 없이도 가능)

```js
// shared/i18n.js (개념 예시)
const loaders = {
  ko: () => fetch('/shared/i18n/ko.json').then(r => r.json()),
  en: () => fetch('/shared/i18n/en.json').then(r => r.json()),
  ja: () => fetch('/shared/i18n/ja.json').then(r => r.json()),
};
export async function getDict(locale, fallback = 'ko') {
  const dict = await loaders[locale]().catch(() => loaders[fallback]());
  return {
    t(key, vars = {}) {
      const val = key.split('.').reduce((o, k) => (o && k in o ? o[k] : undefined), dict);
      if (typeof val !== 'string') return key;             // 누락 키 표시
      return val.replace(/\{(\w+)\}/g, (_, k) => (k in vars ? String(vars[k]) : `{${k}}`));
    },
  };
}
```

- 실제 프로젝트에서는 `Intl.PluralRules`/`Intl.MessageFormat` 또는 라이브러리(i18next, formatjs, @astrojs/i18n 내장)로 복수형·성별을 처리하는 편이 안전합니다.
- 문자열 안의 줄바꿈이 필요하면 CSS로 처리하고, 번역가에게는 완전한 문장 단위로 넘깁니다.

### 콘텐츠(문서·마크다운) 번역

- 페이지 본문을 마크다운으로 쓴다면 `content/platforms.ko.md`, `content/platforms.en.md` 처럼 로케일별 파일을 두고, 각 파일 frontmatter에 `locale`, `slug`, `title`, `description`을 넣습니다.
- 데이터(플랫폼 목록)는 `platforms.json`처럼 언어 중립 데이터 + 표시 문자열만 로케일별로 분리합니다(예: `operator`는 고유명사로 공통, `concept`/`summary`는 로케일별).

## 5. 구현 옵션별 라우팅 팁

| 옵션 | 다국어 라우팅 | 메모 |
|---|---|---|
| **Astro** (정적, 추천) | `src/pages/[lang]/...` 또는 `i18n` 설정의 `prefixDefaultLocale` | 빌드 결과가 순수 HTML이라 GitHub Pages 배포가 쉽고 `hreflang` 생성 코드도 간단 |
| **11ty (Eleventy)** | 로케일별 collection + permalink | 설정 자유도 높음. `_data/i18n/*.json` |
| **Next.js (App Router)** | `app/[locale]/...` + `middleware` | SSR/정적 export 시 정적 호스팅 가능하나 `middleware`는 export 모드에서 제한 |
| **Vite + 바닐라** | 라우트마다 `/en/index.html` 복사 | 소규모 홈페이지면 가장 단순. 공통 레이아웃·빌드 스크립트로 hreflang 자동 생성 |
| **Jekyll** (기존 allsii.github.io 방식) | `_i18n/` 데이터 + `permalink: /en/:path/` | 기존 블로그와 같은 스택. 플러그인 없이 데이터 파일로 번역 가능 |

Astro 예시(개념):

```astro
---
// src/pages/[lang]/index.astro
import { ui } from '../../i18n/ui';
export function getStaticPaths() {
  return Object.keys(ui).map((lang) => ({ params: { lang } }));
}
const { lang } = Astro.params;
const t = ui[lang] ?? ui.ko;
---
<html lang={lang}>
  <head>
    <link rel="canonical" href={`https://allsii.example/${lang === 'ko' ? '' : lang + '/'}`} />
    <link rel="alternate" hreflang="ko" href="https://allsii.example/" />
    <link rel="alternate" hreflang="en" href="https://allsii.example/en/" />
    <link rel="alternate" hreflang="x-default" href="https://allsii.example/" />
    <title>{t.meta.home.title}</title>
  </head>
  <body><h1>{t.hero.title}</h1></body>
</html>
```

## 6. 폰트 로딩 — CJK + 라틴

CJK(한·중·일) 폰트는 한 파일이 수 MB~10MB가 넘기 때문에 **한국어/일본어/중국어 폰트를 모든 사용자에게 통째로 내려받게 하면 안 됩니다.**

### 권장 전략

1. **라틴+한글은 Pretendard**(Variable, SIL OFL) 하나로 커버합니다. 한국어 UI 기본 폰트로 적합하고 라틴 글자도 자연스럽습니다.
2. **일본어는 Noto Sans JP, 중국어는 Noto Sans SC/TC**(각각 OFL)를 `:lang(ja)` / `:lang(zh-Hans)` / `:lang(zh-Hant)`에서만 적용합니다.
3. **서브셋 woff2**로 배포합니다. Google Fonts의 `text=` 서브셋 또는 `pyftsubset`/`glyphhanger`로:
   - 페이지에 실제로 쓰인 글자 + 자주 쓰는 가나/한자(일본어 상용한자, 중국어 상용 3,500자 등)만 추출
   - 또는 `unicode-range`로 유니코드 블록을 쪼갠 Google Fonts CSS(woff2) 방식을 자체 호스팅으로 복제 — 브라우저가 필요한 블록만 내려받음
4. `@font-face` 예시:

```css
@font-face {
  font-family: "Pretendard Variable";
  src: url("/shared/fonts/PretendardVariable.subset.woff2") format("woff2-variations");
  font-weight: 45 920;
  font-display: swap;
  unicode-range: U+0020-007E, U+00A0-00FF, U+1100-11FF, U+3130-318F, U+AC00-D7A3;
}
@font-face {
  font-family: "Noto Sans JP";
  src: url("/shared/fonts/NotoSansJP.subset.woff2") format("woff2");
  font-weight: 400 700;
  font-display: swap;
  unicode-range: U+3000-30FF, U+4E00-9FFF, U+FF00-FFEF;
}
```

5. 언어별 font-family 스택:

```css
:root {
  --font-sans: "Pretendard Variable", system-ui, -apple-system, "Apple SD Gothic Neo", "Malgun Gothic", sans-serif;
}
:lang(ja) { font-family: "Noto Sans JP", "Hiragino Sans", "Yu Gothic", "Pretendard Variable", sans-serif; }
:lang(zh-Hans) { font-family: "Noto Sans SC", "PingFang SC", "Microsoft YaHei", "Pretendard Variable", sans-serif; }
:lang(zh-Hant) { font-family: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", sans-serif; }
```

6. **preload는 첫 화면에 실제로 쓰는 폰트 1개(예: ko면 Pretendard)만**. 일본어·중국어 폰트는 해당 로케일 페이지에서만 preload합니다. `crossorigin` 필수.
7. 레이아웃 안정(CLS): `size-adjust`, `ascent-override`, `descent-override` 또는 시스템 폰트와 메트릭을 맞춘 대체 폰트(`font-size-adjust` / `@font-face` 메트릭 오버라이드)를 지정합니다.
8. **줄바꿈·자간**:
   - 한국어는 `word-break: keep-all;` (어절 단위 줄바꿈), 긴 URL·영문은 `overflow-wrap: anywhere`.
   - 일본어는 `word-break: normal; overflow-wrap: anywhere; line-break: strict;` (기본 조판 규칙이 괜찮음), `line-height: 1.7~1.9`.
   - 중국어는 `word-break: normal; line-height: 1.7~1.8;`
   - 라틴 대문자 강조는 각 언어에서 과하지 않게.
9. **성능 예산**: 초기 폰트 전송량 목표 ≤ 150KB(첫 화면 1~2개 파일). `font-display: swap` 또는 `optional`로 FOIT 방지.

## 7. 날짜·숫자·통화·단위

- 날짜는 **UTC ISO 8601로 저장**하고, 표시할 때만 `Intl`로 로케일 포맷합니다.

```js
const dt = new Date('2026-12-17T03:00:00Z');
new Intl.DateTimeFormat('ko-KR', { dateStyle: 'long', timeZone: 'Asia/Seoul' }).format(dt); // 2026년 12월 17일
new Intl.DateTimeFormat('en-US', { dateStyle: 'long', timeZone: 'Asia/Seoul' }).format(dt); // December 17, 2026
new Intl.DateTimeFormat('ja-JP', { dateStyle: 'long', timeZone: 'Asia/Seoul' }).format(dt); // 2026年12月17日
new Intl.DateTimeFormat('zh-Hans-CN', { dateStyle: 'long', timeZone: 'Asia/Seoul' }).format(dt);
new Intl.NumberFormat('ko-KR', { style: 'currency', currency: 'KRW' }).format(25000); // ₩25,000
new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(19.99);  // $19.99
new Intl.RelativeTimeFormat('ja-JP', { numeric: 'auto' }).format(-1, 'day'); // 昨日
```

- **타임존**: ALLSII 기본 표시는 `Asia/Seoul`. 사용자에게 시간이 중요한 이벤트는 시간대 약어를 함께 표시(예: `2026-12-17 12:00 KST`).
- **환율**: 통화를 바꿔 표시할 때는 변환 기준 시각을 함께 적고, 서버에서 매번 환율을 받지 않으면 "참고용 환산"임을 명시합니다.
- 숫자 구분: ko/en/ja/zh 모두 천 단위 쉼표. 중국어는 만(萬) 단위를 쓰기도 한다는 점을 고려.
- 퍼센트·단위 띄어쓰기: 한국어는 `25%`, `3,000명`, 일본어 `25%`, 영어 `25%` — 템플릿에서 띄어쓰기를 하드코딩하지 말고 번역 키에 포함합니다.

## 8. RTL(아랍어·히브리어) 대비

초기 4개 언어(ko/en/ja/zh)는 모두 LTR이지만, 케이브덕·위프처럼 아랍어(ar)·히브리어(he)를 지원하는 플랫폼도 있으므로 **지금부터 구조적 CSS를 써 두면 나중에 비용이 거의 없습니다.**

- `<html lang="ar" dir="rtl">` — 로케일별 `dir` 속성을 템플릿 변수로 둡니다(`dir = rtlLocales.includes(locale) ? 'rtl' : 'ltr'`).
- `margin-left/right`, `padding-left/right` 대신 **논리 속성**: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `border-inline-start`.
- flex/grid는 자동으로 반전되므로 `flex-direction: row` 그대로 사용. 아이콘 화살표만 `[dir="rtl"] .arrow { transform: scaleX(-1); }`.
- 사용자 이름·숫자·링크를 RTL 문장 안에 넣을 때는 `<bdi>`로 격리합니다.
- `text-align: start` 사용.
- 번역 키에 들어가는 따옴표·괄호 방향은 번역가에게 맡기고, 코드에서 강제로 꾸미지 않습니다.

## 9. 언어 전환 UI

- 헤더에 언어 전환기를 항상 둡니다: `한국어 / English / 日本語 / 简体中文` — **각 언어의 고유 명칭(autonym)** 으로 표기합니다.
- 전환기는 JS 버튼이 아니라 **실제 `<a href>` 링크**로 (크롤러·새 탭·URL 공유에 유리). 예: 현재 페이지 `/platforms/` → `en` 링크는 `/en/platforms/`.
- 대응 페이지가 아직 없는 언어는 링크하지 말고 비활성(또는 언어 홈으로) 처리합니다.
- 마지막 선택 로케일을 `localStorage.setItem('allsii_locale', locale)`에 기억해 다음 방문 시에도 같은 언어로 진입하도록 합니다. 단 **첫 방문에서 브라우저 언어로 자동 리다이렉트할 때 `?lang=` 쿼리나 302가 아닌, 쿠키 없는 "추천 언어" 배너**를 띄우는 방식이 안전합니다.
- 면책·약관·개인정보 페이지가 번역되지 않았다면, 번역 페이지 하단에 "원문(한국어)이 정본"이라는 안내를 넣습니다.

## 10. QA 체크리스트

- [ ] ko 기준 모든 키가 en/ja/zh에 존재(누락 키 CI 검사)
- [ ] `<html lang>`·`dir`이 페이지마다 올바름
- [ ] hreflang 자기 참조·상호 링크·절대 URL·x-default, canonical은 자기 URL
- [ ] sitemap에 모든 로케일 URL과 alternates 포함
- [ ] `/en/` 등 서브패스에서 새로고침·뒤로가기·404가 정상 동작(정적 호스팅 404 페이지 로케일별)
- [ ] 언어별 메타 title/description/OG 이미지
- [ ] 긴 독일어·영어 문구에서 버튼/카드 넘침 없음(가변 길이 QA)
- [ ] ja/zh 글꼴이 실제로 그 로케일에서만 로드됨(Network 탭)
- [ ] 종료 후 폰트 swap 시 레이아웃 이동(CLS) 없음
- [ ] 날짜·통화·숫자 서식이 로케일에 맞음, 타임존 표시
- [ ] 언어 전환 링크가 현재 페이지의 대응 URL로 이동
- [ ] 번역 키 문자열 안에 `<b>`, `&amp;` 같은 HTML/엔티티가 없음
- [ ] 10개 플랫폼 로고의 alt 텍스트가 로케일별
- [ ] (RTL 준비) `dir="rtl"` 강제 테스트에서 레이아웃 깨짐 없음

## 11. 참고 사례 관찰 (2026-12-17)

| 서비스 | 다국어 방식 | 참고할 점 |
|---|---|---|
| 케이브덕 | `/ko`, `/en`, `/ja` … 서브패스 + hreflang 11개 + x-default | 로케일별 홈·캐릭터 설명 번역, `llms-full.txt`로 서비스 정보 공개 |
| 위프 | hreflang 14개 (서브패스) | ko/ja/zh-Hant/th/en/ar/he 등 폭넓게 대응 |
| 멜팅 | `/ko`, `/en`, `/ja` … hreflang 10개 | fr/es/pt-BR/th/vi/zh-CN/zh-TW 포함 |
| 제타 | `/ko`, `/ja`, `/en` + hreflang(지역 변형 포함) | 기존 `/ko` 기본 |
| 차차 | 루트=en, `/ja` 서브패스, hreflang `en-US`/`ja-JP`/x-default | 기본 언어가 루트인 A안 사례 |
| 그 외(크랙·티팟·리핀·베이비챗·유니챗) | 한국어 중심, 일부는 `/en` 경로·별도 도메인 | 베이비챗은 `babechat.ai`/`.us`/`.jp` 도메인 분리 |

출처: `docs/platforms.json`의 `languages`, `languages_note` (각 공식 사이트 HTML hreflang 실측).
