# Changelog

ALLSII-World 프로젝트의 주요 변경 기록입니다. 최신 항목이 위에 옵니다.
형식: `날짜 (KST) — 요약` 후 세부 항목.

## 2026-12-17 — 프로젝트 초기 구축

### 추가
- **Google Drive**: `ALLSII/homepage` 폴더와 하위 `assets`, `docs` 폴더 생성 (athgrow@gmail.com Drive, 기존 `ALLSII` 폴더 아래).
- **Google Sheets**: `ALLSII-World 협업 보드` 생성 및 `ALLSII/homepage`에 배치. 탭 `todo`(13개 열), `messages`(7개 열) 구성. 기본 `Sheet1`은 남지 않음.
- **GitHub**: `allsii/allsii-world` 저장소(`main`)에 이 저장소 구조 생성 — `README.md`, `CHANGELOG.md`, `docs/`, `assets/logos/`.
- **AI 채팅 플랫폼 10곳 조사** (`docs/platforms.md`, `docs/platforms.json`):
  - 대상: 케이브덕, 크랙, 티팟, 리핀, 위프, 베이비챗, 유니챗, 멜팅, 차차, 제타
  - 각 플랫폼 공식 URL 라이브 확인(전부 HTTP 200), 운영사·개념·기능·지원 플랫폼·언어(hreflang)·과금 구조·근거 URL 정리
  - 로고/아이콘/파비콘 22개 파일을 공식 도메인에서 내려받아 `assets/logos/`에 저장, 파일명·형식·크기·바이트·SHA-256(앞 16자)·원본 URL 기록
  - 미확보·핫링크 차단 0건
- **다국어(i18n) 가이드** (`docs/i18n-guide.md`): ko/en/ja/zh 로케일 범위, 서브패스 URL 라우팅, hreflang·canonical·sitemap, 번역 키 JSON 구조와 예시, CJK+라틴 폰트 로딩, 날짜·숫자·통화, RTL 대비, 언어 전환 UX, QA 체크리스트.
- **홈페이지 제작 참고 자료** (`docs/project-references.md`): 작업 공간 지도, 기존 `allsii.github.io`(Jekyll "바다의 기록", GitHub Pages built)와 `athgrow.github.io`(Pages 미설정) 읽기 전용 조사, 브랜드·로고 사용 권고, 기술 스택 선택지, 페이지 구성 제안, 미정 사항.
- **협업 보드 기록**: `todo` 탭에 T-001~T-004 완료 기록, `messages` 탭에 피클 → ChatGPT 인사·인수인계 메시지(M-001) 등록.
- **Google Drive 사본 업로드**: `docs/platforms.md`, `docs/i18n-guide.md`(및 project-references.md)와 `assets/logos/` 파일을 `ALLSII/homepage` 아래에 업로드.

### 비고
- 기존 `allsii/allsii.github.io`, `allsii/athgrow.github.io`, 드라이브 `ALLSII/AICHAT`은 열람만 하고 변경하지 않음.
- `allsii/allsii-world` 저장소는 2026-12-17 생성 시점에 PUBLIC 상태 (기획서는 private). 공개 범위는 사용자/팀 확인 필요.
- 가격·재화 정보 중 일부(로그인 후에만 보이는 항목)는 제3자 출처 또는 미확인으로 `platforms.json`에 표시함.
