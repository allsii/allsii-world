# AI 채팅 플랫폼 10곳 조사 정리

- 조사·작성: 피클 (ALLSII-World 자료 조사 담당)
- 조사 기준일: 2026-12-17 (KST)
- 원본 데이터: [`platforms.json`](./platforms.json) · 로고 파일: [`assets/logos/`](../assets/logos/)
- 조사 방법: 10곳 공식 홈페이지를 실제 HTTP GET으로 라이브 확인(전부 HTTP 200). 각 사이트의 `<title>`·meta description·hreflang·manifest·푸터, 공식 약관·고객센터·공지 페이지를 근거로 정리. 제3자 출처(요금 집계 사이트 등)로만 확인한 값은 `(제3자)` 로 표시.
- 모든 로고는 각 공식 도메인에서 직접 내려받았고, 파일 형식·크기·해시를 검증했습니다. 10곳 모두 로고 확보 성공(미확보·핫링크 차단 0건).

## 한눈에 보기

| # | 플랫폼 | 공식 URL | 운영사(공개 기준) | 웹/앱 | 공식 언어(hreflang) | 재화·과금 |
|---|--------|----------|-------------------|-------|---------------------|-----------|
| 1 | 케이브덕 (Caveduck) | https://caveduck.io/ko | 주식회사 워프스페이스 / Warp Space Global Inc. | 웹·iOS·Android | ko, en, ja, zh-Hans, zh-Hant, fr, es, pt, de, ar, ru (11) | 윙(유료)·깃털(무료)·우표, PLUS 구독 |
| 2 | 크랙 (Crack) | https://crack.wrtn.ai/ | 주식회사 뤼튼테크놀로지스 | 웹·iOS·Android | 사이트 표기 없음(ko-KR 기본), 보도상 일본·북미 서비스 | 크래커(유료 재화), 기본 모드 무료 |
| 3 | 티팟 (Teapot) | https://teapotchat.com/ | 주식회사 페어리테일 | 웹·iOS·Android | 사이트 표기 없음(ko), App Store ko+6개 언어 | 리프(유료 재화), 구독 없음 |
| 4 | 리핀 (RE:PIN) | https://repin.chat/ | Zelopus (안선희 / SEONHEE AN) | 웹·iOS·Android | ko, en, ja | 카본(무료 획득+충전) |
| 5 | 위프 (WHIF) | https://www.whif.io/ | 주식회사 벙커키즈 | 웹·iOS·Android | ko, ja, zh-Hant, zh-HK, th, pt-BR, id, en, es, ru, ms, vi, ar, he (14) | 위프 포인트 + 인앱 구매 |
| 6 | 베이비챗 (BabeChat) | https://www.babechat.ai/ | 주식회사 일레븐 | 웹·iOS·Android(베타) | ko(ai)·en(us)·ja(jp) 도메인 | 프로챗(재화), 메모리 플러스 구독, 베리 |
| 7 | 유니챗 (UniChat) | https://www.univers.chat/ | UniChat (CEO & Founder 김성호) | 웹·iOS (Android 준비 중) | ko | 스텔라(크레딧) |
| 8 | 멜팅 (Melting) | https://melting.chat/ko | (주)와트니 | 웹·iOS·Android | ko, en, es, fr, ja, pt-BR, th, vi, zh-CN, zh-TW (10) | 콘(재화), 구독 없음 |
| 9 | 차차 (Chacha) | https://chacha-ai.io/ja | Kinkaku株式会社 | 웹·iOS·Android | ja, en | 다이아 + 정기구독(Basic/Plus/Pro, チャチャパス) |
| 10 | 제타 (zeta) | https://zeta-ai.io/ko | 주식회사 스캐터랩 | 웹·iOS·Android | ko, ja, en | 피스(재화) + 제타패스 구독 |

> ⚠️ 가격·재화 정책은 자주 바뀝니다. 아래 금액은 조사 시점 공개 화면/공식 문서 기준이며, 결제 전 공식 화면에서 다시 확인해야 합니다.

---

## 1. 케이브덕 (Caveduck)

- **공식 URL**: https://caveduck.io/ko (루트 https://caveduck.io) — HTTP 200
- **페이지 제목**: 케이브덕 - 살아있는 AI 캐릭터 채팅
- **운영사**: 주식회사 워프스페이스 (Warpspace Corp.). 해외 법인 Warp Space Global Inc. — 1111B S Governors Ave STE 28283, Dover, DE 19904, support: contact@caveduck.io (공식 `llms-full.txt` 및 푸터)
- **서비스 소개**: AI 캐릭터 채팅 플랫폼. 캐릭터를 직접 만들고 Claude·GPT·Gemini·DeepSeek 등 여러 모델과 대화. 멀티 LLM, 로어북, 세계관 시나리오, 표정, TTS, 채팅 내 이미지 생성, 호감도, 에피소드 스토리, 크리에이터 마켓·월간 콘테스트를 제공. 공식 문서는 "Native multilingual support across 10 locales"라고 소개하며, 캐릭터 이름·설명도 로케일별 번역.
- **지원 플랫폼**: 웹, iOS(App Store id6651829734), Android(com.warpspace.caveduckaos)
- **지원 언어**: 공식 hreflang 11개 — ko, en, ja, zh-Hans, zh-Hant, fr, es, pt, de, ar, ru (+ x-default). (공식 문서 내 "10 languages" / "11 locales" 표현이 함께 존재)
- **요금 구조(공개 정보)**: 무료 재화 **깃털(Feathers)** + 유료 재화 **윙(Wings)** + 선택형 구독 **케이브덕 PLUS**(구독 시 우표 5장 제공). 공식 문서에 "points-based currency (wings/feathers) or an optional premium subscription"으로 기재. 상세 가격표는 로그인 후 상점 화면에서 확인. (제3자 2026-12 집계: PLUS 웹 30일 ₩25,000 / US$19.99)
- **로고 파일**:
  - `assets/logos/caveduck.png` — 512×512 PNG, manifest 아이콘 (https://caveduck.io/_next/static/media/android-chrome-512x512.02n6owiuuexxl.png)
  - `assets/logos/caveduck-wordmark.svg` — 공식 로고(와드마크) SVG (https://caveduck.io/_next/static/media/caveduck-logo-light.35r5sc0fauqxt.svg)
  - `assets/logos/caveduck-favicon.ico` — 파비콘
- **확인 못 한 것**: 상세 가격표(로그인 필요).

## 2. 크랙 (Crack)

- **공식 URL**: https://crack.wrtn.ai/ — HTTP 200
- **페이지 제목**: 크랙 / 설명: "무한한 재미로 향하는 차원의 틈, 크랙에서 AI 콘텐츠를 플레이해 보세요!"
- **운영사**: 주식회사 뤼튼테크놀로지스 (Wrtn Technologies, Inc.) — 뤼튼 공식 서비스 페이지·크랙 고객센터(© 2026 Wrtn Technologies, Inc.)·뤼튼/크랙 약관
- **서비스 소개**: AI 캐릭터·스토리 채팅 플랫폼. 한마디로 전개되는 선택형 인터랙티브 스토리, 데이팅·무협·RPG·판타지 등 다양한 장르, 최대 5명이 함께하는 파티챗, 캐릭터·스토리·이미지 제작. 뤼튼의 캐릭터 챗에서 분리되어 2025-04-03 단독 웹/앱으로 출시.
- **지원 플랫폼**: 웹, iOS/Android 앱
- **지원 언어**: 공식 사이트는 hreflang 없음, `html lang="ko-KR"`. 뤼튼은 일본 서비스와 북미 확장을 발표했고 일본어·영어 서비스가 안내됨(보도 기준). *공식 사이트의 언어 전환 목록으로는 검증하지 못함.*
- **요금 구조**: 유료 재화 **크래커(Cracker)**. 직접 구매하거나 출석 체크·도전과제로 획득, 대화 모드별 차감량 상이. 일반 모드는 무료로 이용 가능(뤼튼 출시 보도자료).
- **로고 파일**:
  - `assets/logos/crack.svg` — 공식 파비콘 SVG 96×96 (https://crack.wrtn.ai/favicon/favicon.svg)
  - `assets/logos/crack-512.png` — 512×512 PWA 아이콘
  - `assets/logos/crack-favicon.ico`
- **확인 못 한 것**: 비로그인 상태의 크래커 가격표, 공식 언어 전환 UI.

## 3. 티팟 (Teapot)

- **공식 URL**: https://teapotchat.com/ — HTTP 200
- **페이지 제목**: 티팟 / 설명: "teapot(티팟)은 fairytale이 만든 캐릭터 AI 채팅 서비스입니다."
- **운영사**: 주식회사 페어리테일 (Fairytale Co., Ltd.) — 대표 최희량, 경기도 광주시 중앙로 95-3, 6층 602-4호(역동, 서울클리닉 센터), 사업자등록번호 476-86-03625, 통신판매업신고 제2025-경기광주-2208호, support@fairytale.ai.kr (푸터)
- **서비스 소개**: AI 캐릭터 채팅. 판타지·로맨스·일상 캐릭터와 대화, **시리즈** 기능(채팅방·대화 내역·페르소나·장기기억을 유지한 채 시리즈 내 다른 캐릭터로 이동), 캐릭터 제작·공개/비공개, SafeNet 0~4 등급 기반 캐릭터 정책.
- **지원 플랫폼**: 웹, iOS App Store(id6812664196), Android 앱(2026-11-12 앱 정식출시 공지)
- **지원 언어**: 공식 사이트 hreflang 없음, `html lang="ko"`. App Store 표기: 한국어 + 6개 언어.
- **요금 구조**: 유료 재화 **리프(Leaf)** 충전형. 웹 1,000리프 ₩1,000(1리프≈1원)부터, 앱 스토어 IAP 1,000리프 ₩1,400. 작품·모델별 정량제 또는 토큰 기반 종량제 선택. 본인 인증·출석·퀘스트로 무료 리프 지급. 구독 상품 없음(제3자 확인).
- **로고 파일**:
  - `assets/logos/teapot.svg` — 공식 `/icon.svg` 345×292 (https://teapotchat.com/icon.svg)
  - `assets/logos/teapot-512.png` — 512×512 아이콘
- **확인 못 한 것**: 비로그인 웹 요금표(로그인 후 표시), 공식 다국어 경로(teapotchat.com/en은 404).

## 4. 리핀 (RE:PIN / Repin)

- **공식 URL**: https://repin.chat/ — HTTP 200
- **페이지 제목**: 리핀 - AI 캐릭터 채팅 / 소개: "나만의 AI 캐릭터와 대화하는 인터랙티브 채팅 서비스."
- **운영사**: **Zelopus (안선희 / SEONHEE AN)** — App Store 판매자·앱 저작권(© 2026 Zelopus), Google Play 개발자 안선희. 공식 사이트의 "사업자 정보" 버튼은 JS로 내용을 채우는 영역이라 정적 수집에서는 사업자등록번호 등을 확인하지 못함.
- **서비스 소개**: 단일 캐릭터 1:1 대화, 다중 캐릭터 스토리, 등장인물·관계·사건을 자동 정리하는 **기억 시스템**과 긴 대화 자동 요약, 캐릭터 마법사(1분 제작), AI 이미지·상황별 이미지, 메신저·SNS·편지 장면 카드, BGM·모델 선택.
- **지원 플랫폼**: 웹, iOS(App Store id6777156399), Android(Google Play)
- **지원 언어**: ko, en, ja — `/en` 경로 200 응답, App Store 표기 한국어 + 2개 언어. hreflang 태그는 없음.
- **요금 구조**: 재화 **카본(Carbon)**. 미션·광고·친구 초대·리뷰 등으로 무료 획득, 충전 가능, 첫 충전 보너스. 제작 도구별 카본 소모(캐릭터 자동 채우기 50카본, 이미지 자동 생성 30카본 등 — 제3자 정리).
- **로고 파일**:
  - `assets/logos/repin.png` — 512×512 PNG (https://repin.chat/favicon-512.png; 사이트 JSON-LD logo https://repin.chat/Logo.png 와 동일 파일)
  - `assets/logos/repin-192.png` — 192×192 PNG
- **확인 못 한 것**: 사업자 정보(법인명·번호), 로그인 후 충전 가격표.

## 5. 위프 (WHIF)

- **공식 URL**: https://www.whif.io/ — HTTP 200
- **페이지 제목**: WHIF
- **운영사**: 주식회사 벙커키즈 (Bunker kids Co., Ltd.) — 대표이사 정승완, 부산광역시 금정구 부산대학로50번길 68, 사업자등록번호 281-87-02078 (공식 기업 사이트 bunkerkids.net)
- **서비스 소개**: BL·로맨스 특화 AI 캐릭터 채팅. 웹소설 같은 묘사, **6가지 감정**(애정·집착·신뢰·호감·혐오·두려움) 관계 시스템, 일상 DM, 커플룸, 웹툰·웹소설 공식 라이선스 캐릭터, 캐릭터 제작·수익 정산.
- **지원 플랫폼**: 웹, iOS(App Store id6753713932), Android(Google Play io.whif, 100만+ 다운로드)
- **지원 언어**: 공식 hreflang 14개 — ko, ja, zh-Hant, zh-HK, th, pt-BR, id, en, es, ru, ms, vi, ar, he (+ x-default)
- **요금 구조**: **위프(WHIF) 포인트**. 신규 가입 1,000위프, 친구 초대 3,000위프, 매일 출석 200위프 지급. 인앱 구매로 충전. (스토어 공식 설명)
- **로고 파일**:
  - `assets/logos/whif.png` — 192×192 PNG (https://www.whif.io/android-icon-192x192.png)
  - `assets/logos/whif-favicon.ico`
- **확인 못 한 것**: 위프 포인트 충전 가격표(로그인 필요). 사이트 본문은 JS 렌더링이라 정적 HTML에 텍스트가 적음.

## 6. 베이비챗 (BabeChat)

- **공식 URL**: https://www.babechat.ai/ — HTTP 200 (영어 https://babechat.us/, 일본어 https://www.babechat.jp/ 도 각각 200)
- **페이지 제목**: 베이비챗(BabeChat) - 한계 없는 AI 채팅
- **운영사**: 주식회사 일레븐 (Eleven, Co., Ltd.) — 대표자 이관형, 경기도 용인시 수지구 광교중앙로 338, A동 828호, 사업자등록번호 291-88-02960, 통신판매업신고 2024-용인기흥-8022, 070-8064-2623, contact@babechat.ai (푸터·App Store)
- **서비스 소개**: "한계 없는 AI 채팅". **프로챗 모드**(고성능 AI 모델 토글), 프롬프트·페르소나·유저노트·로어북 기반 캐릭터 제작, 세이프티 필터(성인 인증 후 OFF), 크리에이터 활동·**베리(Berry)** 수익, 크로스오버 이벤트.
- **지원 플랫폼**: 웹(PC·모바일), iOS(App Store id6740225767), Android(앱 베타 — 공식 FAQ 안내)
- **지원 언어**: 한국어(babechat.ai), English(babechat.us), 日本語(babechat.jp). App Store 표기 한국어 + 3개 언어.
- **요금 구조**: **프로챗(ProChat)** 재화. 구매·출석 보상·친구 초대·제작자 보상으로 획득. 자동충전 상품 4,900원=5,000프로챗 ~ 89,000원=100,000프로챗. **메모리 플러스** 단건 22,000원 / 30일 정기 19,800원. 출석체크 플러스(7일) 2,900원 프로모션. 크리에이터 보상은 베리(적립률 등급별 10~37%, 10베리=1프로챗 전환).
- **로고 파일**:
  - `assets/logos/babechat.png` — 512×512 PNG (https://www.babechat.ai/android-chrome-512x512.png)
  - `assets/logos/babechat-favicon-32.png` — 32×32 PNG
- **확인 못 한 것**: 웹 로그인 상태의 실시간 상품 가격.

## 7. 유니챗 (UniChat)

- **공식 URL**: https://www.univers.chat/ — HTTP 200
- **페이지 제목**: 유니챗 - AI 캐릭터 채팅 | AI 캐릭터챗 & 롤플레이
- **운영사**: UniChat — 공식 회사 소개 페이지에 **CEO & Founder 김성호**(솔로프리너로서 2개 프로젝트 운영, contact@univers.chat), © 2026 UniChat. *법인명·사업자등록번호는 공개 페이지에서 확인되지 않음.*
- **서비스 소개**: AI 캐릭터 롤플레이 + **AI 세계관 빌더(위키)**. 멀티에이전트 파이프라인(Librarian → State Analyzer → Actor), 벡터 임베딩 기반 장기기억(NEXUS), Human-in-the-loop 위키 도구 호출 에이전트, Google Cloud Vertex AI 기반, 크레딧 수익 모델.
- **지원 플랫폼**: 웹(PC·모바일), iOS 앱(App Store id6829391912, 2026-11-12 출시). **Android 앱은 준비 중**(공식 공지).
- **지원 언어**: 한국어(`html lang="ko"`, hreflang 없음). 공식 FAQ에 "한국어 사용자를 위해 만든 서비스"라고 명시.
- **요금 구조**: 크레딧 **스텔라(Stella)**. 가입 시 무료 크레딧, 모델별 차등 소비, 추가 크레딧 유료 구매(유료 크레딧 유효기간 1년). 고정가 예: Gemini 2.5 Flash 20스텔라/턴, Gemini 3 Flash 40, Gemini 2.5 Pro 75, Gemini 3 Pro 120, 2026-12 카본·아르곤 140스텔라/턴(정가 240/220).
- **로고 파일**:
  - `assets/logos/unichat.png` — 512×512 PNG (https://www.univers.chat/icons/icon-512.png?v=20261105)
- **확인 못 한 것**: 법인 정보, 비로그인 가격표(/credits는 로그인으로 리다이렉트).

## 8. 멜팅 (Melting)

- **공식 URL**: https://melting.chat/ko — HTTP 200
- **페이지 제목**: 멜팅 - 나를 더 잘 기억하는 AI 캐릭터 채팅
- **운영사**: (주)와트니 (Watnee Inc.) — 대표이사 송예슬, 경기도 용인시 수지구 수지로 98, 나동 3층 302호·303호·304호(상현동), 사업자등록번호 709-87-03560, 통신판매업신고 2025-용인기흥-02034, support@melting.chat (푸터·약관)
- **서비스 소개**: 여성향 로맨스·연애 시뮬레이션 AI 캐릭터 채팅. "나를 더 잘 기억하는 AI 캐릭터 채팅", 호감도 모드·스토리 모드, 자동 진행, 캐릭터 제작, 매주 앰배서더 크리에이터 신작·인기 랭킹·라이징 캐릭터.
- **지원 플랫폼**: 웹, iOS(App Store id6745810835), Android(Google Play chat.melting.apppp, 10만+ 다운로드)
- **지원 언어**: 공식 hreflang 10개 — ko, en, es, fr, ja, pt-BR, th, vi, zh-CN, zh-TW (+ x-default)
- **요금 구조**: 재화 **콘(cone)**. 대화 모드별 정량제(호감도 모드 7콘/턴, 스토리 모드 9콘/턴 — 제3자·도움말 기준). 앱 충전 100콘 ₩1,800 ~ 10,000콘 ₩172,000. 출석(광고)·캐릭터 퀴즈·친구 초대·멜팅 로또로 무료 콘. 가입 후 10분 무제한. 콘 유효기간 1년. 구독 없음(App Store).
- **로고 파일**:
  - `assets/logos/melting.png` — 192×192 PNG (https://melting.chat/favicon/android-icon-192x192.png)
  - `assets/logos/melting-wordmark.webp` — 공식 워드마크 640×121 WebP
- **확인 못 한 것**: 웹 로그인 상태의 충전 가격표, 턴당 콘 소모량(공식 도움말 비로그인 확인 불가).

## 9. 차차 (Chacha, 구 Anirole)

- **공식 URL**: https://chacha-ai.io/ja (루트는 en-US 기본) — HTTP 200
- **페이지 제목**: AIチャット・AI画像生成&投稿サイト（無料） - チャチャ
- **운영사**: Kinkaku株式会社 (Kinkaku, Inc.) — 공식 이용약관(docs.chacha-ai.io/terms), Google Play 개발자 정보(도쿄도 시부야구 도겐자카, support@kinkaku.com)
- **서비스 소개**: AI 캐릭터 롤플레이 채팅 + 애니풍 AI 일러스트 생성·투고 커뮤니티. 표지·프롬프트·첫 장면·등록의 캐릭터 제작 가이드, **나레이터·멀티캐릭터·스테이터스** 지원. 기본 채팅 무료(광고 표시). 이전 이름 Anirole.
- **지원 플랫폼**: 웹, iOS, Android(Google Play package ai.anirole.mobile)
- **지원 언어**: ja, en — 공식 hreflang `en-US`(https://chacha-ai.io), `ja-JP`(https://chacha-ai.io/ja), x-default(en)
- **요금 구조**: 기본 채팅 무료(광고) + 재화 **다이아(ダイヤ)** + 정기구독(Web Basic/Plus/Pro, 앱 チャチャパス). 다이아 최소 1개/생성, 구독 지급 다이아 60일·웹 구매 170일·앱 구매 무기한 유효(공식 FAQ). (제3자 2026-10: Web Basic $10/600다이아, Plus $15/1,000, Premium $30/2,000 · 앱 チャチャパス 월 ¥1,500)
- **로고 파일**:
  - `assets/logos/chacha.svg` — 공식 `/icon.svg` 114×114 (https://chacha-ai.io/icon.svg)
  - `assets/logos/chacha-512.png` — 512×512 PWA 아이콘
  - `assets/logos/chacha.png` — 180×180 apple-icon
- **확인 못 한 것**: 비로그인 공식 요금 페이지(가격은 제3자 정리 인용).

## 10. 제타 (zeta)

- **공식 URL**: https://zeta-ai.io/ko — HTTP 200
- **페이지 제목**: 제타 / 소개: "대한민국 1등 원조 AI 채팅 맛집 제타(zeta). 다른 덴 유료, 이 집은 무료."
- **운영사**: 주식회사 스캐터랩 (Scatter Lab, Inc.) — 대표이사 김종윤, 서울특별시 성동구 왕십리로 125, 901, 2호(성수동1가, KD타워), 사업자등록번호 215-87-57315, 통신판매업신고 2021-서울성동-00664, contact@zeta-ai.io (약관)
- **서비스 소개**: AI 스토리 채팅 플랫폼(구 Nutty 메신저). 플롯(콘텐츠) 기반 스토리 체험, 캐릭터·세계관 제작, 추천 답변, 스냅샷, 설정집, zeta/koji/luca 모델, 파트너 프로그램.
- **지원 플랫폼**: 웹, iOS(App Store id1619030760), Android(Google Play com.scatterlab.messenger, 500만+ 다운로드)
- **지원 언어**: ko, ja, en — 공식 hreflang에 ko/ja/en 및 지역 변형 다수 + x-default
- **요금 구조**: 재화 **피스(Pieces)** + 구독 **제타패스**. 기본 zeta 모델 대화는 무료(광고 시청, 웹 일일 한도 있음). koji 5피스/턴, luca 10피스/턴. 제타패스 월 구독 시 매달 보너스 200피스 지급(공식 공지 2026-02-25). (제3자·공식 FAQ 정리: 제타패스 웹 월 10,900원 / 앱 월 14,900원, 200피스 2,000원(웹)부터)
- **로고 파일**:
  - `assets/logos/zeta.png` — 512×512 PNG (https://image.zeta-ai.io/favicon/symbol.png?w=512)
  - `assets/logos/zeta-favicon.ico`
- **확인 못 한 것**: 가격표의 공식 비로그인 페이지(공식 FAQ가 로그인/JS 기반일 수 있음).

---

## 로고 파일 검증표

| 파일 | 플랫폼 | 형식 | 크기 | 바이트 | sha256(앞16) | 출처 |
|------|--------|------|------|--------|--------------|------|
| caveduck.png | 케이브덕 | PNG | 512×512 | 10,842 | 3d81ab377bfbb5ba | manifest icon |
| caveduck-wordmark.svg | 케이브덕 | SVG | 408×55 | 6,907 | 354fb0a46927a993 | 공식 로고 img |
| caveduck-favicon.ico | 케이브덕 | ICO | 16/32 | 15,406 | 126cce6158d8c45e | link rel=icon |
| crack.svg | 크랙 | SVG | 96×96 | 288 | 4ee8a5398a3dca37 | favicon.svg |
| crack-512.png | 크랙 | PNG | 512×512 | 9,300 | 4507d4b2ac4c2f67 | manifest |
| crack-favicon.ico | 크랙 | ICO | 16/32 | 1,210 | 37afbd709ea02889 | favicon.ico |
| teapot.svg | 티팟 | SVG | 345×292 | 642 | f0f536f2cea20466 | /icon.svg |
| teapot-512.png | 티팟 | PNG | 512×512 | 5,382 | 997bca501f19e282 | manifest |
| repin.png | 리핀 | PNG | 512×512 | 6,693 | e3bba2878f493d07 | /favicon-512.png |
| repin-192.png | 리핀 | PNG | 192×192 | 1,773 | b1d11573b53596b1 | link rel=icon |
| whif.png | 위프 | PNG | 192×192 | 31,256 | 8b059159b208e589 | android-icon |
| whif-favicon.ico | 위프 | ICO | 16/32 | 14,510 | 963d67a4a68b1e72 | favicon.ico |
| babechat.png | 베이비챗 | PNG | 512×512 | 23,565 | a7205bddb19e50bc | manifest |
| babechat-favicon-32.png | 베이비챗 | PNG | 32×32 | 990 | c26ae85ed4afec98 | favicon-32x32 |
| unichat.png | 유니챗 | PNG | 512×512 | 24,543 | 97edef0264d38464 | /icons/icon-512.png |
| melting.png | 멜팅 | PNG | 192×192 | 6,644 | 91108cfab1007fce | android-icon |
| melting-wordmark.webp | 멜팅 | WebP | 640×121 | 6,266 | 49aaa6a179e47e76 | 공식 logo img |
| chacha.svg | 차차 | SVG | 114×114 | 683 | a4b36fb3b3570099 | /icon.svg |
| chacha-512.png | 차차 | PNG | 512×512 | 15,999 | 9429877c2969ffcc | manifest |
| chacha.png | 차차 | PNG | 180×180 | 9,003 | 485a30808bf38ebb | apple-icon |
| zeta.png | 제타 | PNG | 512×512 | 11,543 | 7c2294425aee9b32 | symbol.png?w=512 |
| zeta-favicon.ico | 제타 | ICO | 48/32/16 | 15,086 | 4b9b60945ce3200e | favicon.ico |

전체 주소는 `platforms.json`의 `logo.primary.source_url` / `logo.additional[].source_url`에 각각 들어 있습니다.

## 남은 빈칸(후속 조사 후보)

1. **가격의 공식 화면 확인** — 크랙(크래커), 티팟 웹 요금표, 리핀 카본 충전표, 위프 포인트 충전표, 유니챗 `/credits`, 멜팅 웹 콘 충전표, 차차 웹 요금 페이지, 제타 공식 FAQ 가격. 대부분 로그인 또는 JS 렌더링 후 노출됩니다.
2. **운영 주체 보완** — 리핀 사업자 정보(사이트 내 JS 영역), 유니챗 법인 정보.
3. **크랙 언어 지원** — 공식 사이트 hreflang 없음. 일본어·영어 지원은 언론 보도 기준.
4. 로고 이용 조건(상표 사용 가이드)은 각사에 별도 공지가 있는지 미확인. 홈페이지에는 출처 표기와 함께 플랫폼 참조용으로만 사용 권장.
