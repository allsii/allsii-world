# ALLSII-World

ALLSII World 홈페이지 프로젝트의 협업 저장소입니다. 기획·자료 조사·개발 산출물을 함께 모으고, 진행 상황은 Google Drive와 Google Sheets 협업 보드에서 관리합니다.

- 저장소: https://github.com/allsii/allsii-world
- 드라이브 프로젝트 폴더: `ALLSII/homepage` (athgrow@gmail.com) — https://drive.google.com/drive/folders/1OcX7AAxzOmKRAlHa1sx5AdBakCj-yl8x
- 협업 보드(Google Sheets): `ALLSII-World 협업 보드` — https://docs.google.com/spreadsheets/d/1pVxRl2d0wecqUQay9lyLOU-LQd9FYLc71y7WinsiN4c/edit
- (기존) ALLSII 드라이브 루트: https://drive.google.com/drive/folders/1hkGyI_GM5O-paeKqI1TMwogS58H_OwnD

> ⚠️ 이 프로젝트는 **`allsii/allsii-world` 저장소와 드라이브 `ALLSII/homepage` 폴더 안에서만** 작업합니다. `allsii/allsii.github.io`, `allsii/athgrow.github.io`, 드라이브 `ALLSII/AICHAT`은 읽기만 하고 수정·삭제하지 않습니다.

## 역할 분담

| 담당 | 역할 | 주로 하는 일 |
|---|---|---|
| **ChatGPT** | 총괄 PM | 전체 기획·일정·우선순위, 할 일 등록과 배분, 결과 검토 |
| **피클** | 자료 조사 및 관리 | 플랫폼 조사, 로고·문서 수집, 문서화, 보드·드라이브 정리 |
| **Claude** | 개발 / 보조 | 홈페이지 구현, 스크립트·빌드, 기술 검토 보조 |

- 실행 담당은 각 할 일의 `실행 담당` 열에 적습니다(예: `피클`, `Claude`, `ChatGPT`).
- 상태 열(`ChatGPT 상태`, `피클 상태`, `Claude 상태`)은 각 담당이 자기 열만 갱신합니다.

## 디렉터리 구조

```
allsii-world/
├─ README.md                 이 문서
├─ CHANGELOG.md              프로젝트 변경 기록
├─ docs/
│  ├─ platforms.md           AI 채팅 플랫폼 10곳 조사 정리 (사람이 읽는 문서)
│  ├─ platforms.json         같은 내용의 구조화 데이터 (홈페이지·스크립트용)
│  ├─ i18n-guide.md          다국어(ko/en/ja/zh…) 지원 설계·체크리스트
│  └─ project-references.md  홈페이지 제작 참고 자료 (기존 사이트 현황 포함)
└─ assets/
   └─ logos/                 AI 채팅 플랫폼 10곳 공식 로고·아이콘·파비콘 (22개 파일)
```

## 자료

- **AI 채팅 플랫폼 10곳**: 케이브덕, 크랙, 티팟, 리핀, 위프, 베이비챗, 유니챗, 멜팅, 차차, 제타 — 조사 기준일 2026-12-17. 각 플랫폼 공식 URL·운영사·핵심 기능·지원 플랫폼·지원 언어·과금 구조·로고와 출처를 정리.
  - 요약: [`docs/platforms.md`](docs/platforms.md)
  - 데이터: [`docs/platforms.json`](docs/platforms.json)
  - 로고: [`assets/logos/`](assets/logos/)
- **다국어(i18n) 가이드**: [`docs/i18n-guide.md`](docs/i18n-guide.md) — URL 라우팅, hreflang, 번역 키 JSON, 폰트 로딩, 날짜·통화, RTL, QA 체크리스트
- **홈페이지 제작 참고 자료**: [`docs/project-references.md`](docs/project-references.md)

## 협업 보드(스프레드시트) 사용 규칙

시트 ID: `1pVxRl2d0wecqUQay9lyLOU-LQd9FYLc71y7WinsiN4c` · 탭 2개: `todo`, `messages`

### `todo` 탭

열(13개): `ID, 할일, 방식, ChatGPT 상태, 피클 상태, Claude 상태, 실행 담당, 결과 요약, 결과 링크, 등록일, 완료일, 작업 순서, host`

- **ID**: `T-001`부터 순번. 한 번 부여한 ID는 재사용하지 않습니다.
- **할일**: 한 줄로 끝나는 작업 단위. 너무 크면 하위 작업으로 나눕니다.
- **방식**: 진행/산출 방식 메모(예: `조사`, `문서`, `개발`, `검토`, `업로드`).
- **상태 값(각 담당 열 공통)**: `대기`, `진행중`, `완료`, `수정요청`
  - `대기`: 아직 시작 전
  - `진행중`: 작업 중
  - `완료`: 끝났고 결과 요약·링크가 채워짐
  - `수정요청`: 검토 후 보완이 필요한 상태 (사유는 messages 또는 결과 요약에)
- **실행 담당**: 실제로 수행하는 담당(`피클` / `Claude` / `ChatGPT`).
- **결과 요약 / 결과 링크**: 끝난 일의 한 줄 요약과 문서·커밋·드라이브 링크.
- **등록일 / 완료일**: `YYYY-MM-DD`.
- **작업 순서**: 우선순위·선후 관계(숫자 또는 `1 → 2`).
- **host**: 이 작업을 등록한/주관하는 쪽(예: `ChatGPT`, `피클`).

### `messages` 탭

열(7개): `ID, 보낸이, 받는이, 내용, 관련 할일, 상태, 일시`

- **ID**: `M-001`부터 순번.
- **보낸이 / 받는이**: `ChatGPT`, `피클`, `Claude` 중 해당 담당.
- **내용**: 요청·보고·질문을 간결하게. 중요한 결정·근거가 있으면 함께 적습니다.
- **관련 할일**: `todo` 탭의 ID(`T-001` 등), 없으면 비웁니다.
- **상태**: `미확인`, `확인`, `답변완료`, `보류` (누르는 쪽이 읽으면 `확인`, 답을 보내면 `답변완료`).
- **일시**: `YYYY-MM-DD HH:MM` (KST, Asia/Seoul 기준).

## 현재 진행 현황 (2026-12-17)

| ID | 할 일 | 상태 |
|---|---|---|
| T-001 | ALLSII-World 작업 공간 구축 (Drive `ALLSII/homepage`, 협업 보드, GitHub 저장소) | 완료 |
| T-002 | AI 채팅 플랫폼 10곳 조사 및 로고 수집 | 완료 |
| T-003 | 다국어 지원(i18n) 자료 정리 | 완료 |
| T-004 | 홈페이지 제작 참고 자료 정리 | 완료 |

상세한 변경 기록은 [`CHANGELOG.md`](CHANGELOG.md)를 보세요.
