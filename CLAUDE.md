# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.
## 작업시작시 룰 ##
작업시작시 95% 확신이 들 때까지  저에게 추가 질문 할 것
확신이 안 서면  코드실행하지 말고 물어볼것.

## 프로젝트 구성

이 저장소는 선풍건설산업(SP DEMOLITION, 광주광역시 철거·해체 전문)의 두 개 독립 프로젝트를 포함합니다.

### 1. `sunpoong-site/` — 회사 홍보 웹사이트 + Android 앱

Vanilla HTML/CSS/JS 멀티페이지 사이트. Capacitor로 Android 앱으로 패키징.

**개발 명령어 (sunpoong-site/ 디렉토리에서 실행):**
```bash
npm run dev        # 웹 서버 + 파일 감시 동시 실행 (browser-sync :3000)
npm run serve      # 웹 서버만 (browser-sync)
npm run build      # www/ 동기화 + Capacitor Android 동기화
npm run cap:run    # Android 기기에서 라이브 리로드 실행
npm run open       # Android Studio 열기
```

**아키텍처:**
- `*.html` 파일들이 페이지 단위 (index, about, services, projects, contact, board, demolition 등)
- `css/style.css`, `js/app.js` — 공통 스타일/스크립트
- `js/config.js` — Supabase URL·anon key, 회사 정보 상수
- `js/db.js` — Supabase 클라이언트 래퍼 (견적문의, 게시판)
- `scripts/sync-www.js` — HTML/CSS/JS/이미지를 `www/`로 복사 (Capacitor webDir)
- `www/` — Capacitor가 읽는 빌드 결과물 (직접 편집 금지, sync 스크립트가 생성)
- `android/` — Capacitor Android 프로젝트

**백엔드:** Supabase (PostgreSQL). 스키마는 `supabase-setup.sql` 참조.  
테이블: `inquiries` (견적 문의), `board_posts` (게시판), `admin_users` (관리자).

**배포:** GitHub Pages (`https://wangun1004.github.io/sunpoong-site/`)

---

### 2. `gwangju-demolition/` — 광주광역시 건축물 해체계획서 자동화 앱

React + Vite + Tailwind PWA. 7단계 위자드로 해체계획서 작성 후 AI(Claude API)로 내용 생성, CAD 도면 출력.

**개발 명령어 (gwangju-demolition/ 디렉토리에서 실행):**
```bash
npm run dev        # Vite 개발 서버
npm run build      # dist/ 빌드
npm run deploy     # 빌드 후 GitHub Pages 배포 (gh-pages)
npm run preview    # 빌드 결과물 로컬 미리보기
```

**아키텍처:**
- `src/App.jsx` — 7단계 위자드 라우팅, 진행바, 헤더
- `src/store/formStore.js` — Zustand + persist (localStorage `demolition-form-v3`). 전체 폼 상태 단일 스토어
- `src/components/wizard/Step1~7.jsx` — 단계별 입력 폼
- `src/lib/permitCalculator.js` — 건축물관리법 제30·31조 기준 신고/허가 자동 판별 로직
- `src/lib/cadGenerator.js` — DXF 파일 생성 (dxf-writer 라이브러리)
- `src/lib/gwangjuData.js` — 광주광역시 5개 구 데이터 (동구·서구·남구·북구·광산구)
- `src/components/AIGenerator.jsx` — Anthropic Claude API 호출로 해체계획서 내용 자동 생성
- `src/components/CADViewer.jsx` — 생성된 DXF 미리보기
- `src/components/Settings.jsx` — Anthropic API 키 입력 (localStorage 저장)

**핵심 비즈니스 로직:**
- 허가/신고 판별: 연면적 500㎡↑, 지상 3층↑, 높이 12m↑, PC구조, 특수구조 중 하나라도 해당하면 허가제
- 구청별 별도 첨부서류: 북구(폐기물처리계획서), 광산구(교통소통 대책서), 동구(석면조사)

**배포:** GitHub Pages (`https://wangun1004.github.io/gwangju-demolition/`), base path `/gwangju-demolition/`

**Anthropic API 키:** 사용자가 앱 내 설정 화면에서 직접 입력. 코드에 하드코딩 금지.
