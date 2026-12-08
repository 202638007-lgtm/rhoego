# PROGRESS.md — RHOEGO 프로젝트 진행 현황

이 문서는 `RHOEGO` 프로젝트의 현재 상태, 실제 파일 검증 결과, 미확인 사항, 데이터베이스 구조 및 향후 작업을 기록하는 인수인계 문서입니다. 확인되지 않은 런타임·DB·`.env` 상태는 추측하지 않고 **미확인**으로 표기합니다.

---

## 1. 프로젝트 현재 상태

- **프로젝트명**: RHOEGO (`package.json` `"name": "rhoego"`)
- **프로젝트 경로**: `C:\202638007\RHOEGO`
- **Git 원격 저장소 (`origin`)**: `https://github.com/202638007-lgtm/rhoego.git`
- **기본 데이터베이스 이름**: `rhoego_db` (`config/db.js`, `database.sql`, `.env.example` 통일 완료)
- **로컬 접속 주소**: `http://localhost:3000` (기본 포트 `3000`)
- **코드 상태**:
  - 쇼핑몰 핵심 기능(회원 인증, 상품 조회/검색, 장바구니, 트랜잭션 주문, 관리자 대시보드/상품/회원/주문 관리) 및 RHOEGO 브랜드 UI·모바일 반응형 구성이 코드베이스에 구현되어 있음
  - 코드·설정·문서 전반의 기술 식별자(`rhoego`, `rhoego_db`, `rhoego.sid`, `rhoego-dev-fallback-secret`) 통일 완료
  - 수정한 JavaScript 파일(`app.js`, `config/db.js`, `routes/auth.js`) 포함 주요 JS 파일 `node --check` 문법 검사 통과 및 Express 서버 기동(`GET /auth/login` HTTP `200`, `Set-Cookie: rhoego.sid=...`) 확인 (`2026-12-08`)
- **Git 상태**:
  - 기존 Git 저장소(`main` 브랜치, 커밋 `b439eae docs: add project handoff and progress`, `9bc2b1e first commit`) 보존 중
  - `origin` 주소를 `https://github.com/202638007-lgtm/rhoego.git`으로 변경 완료
  - `git ls-remote origin` 확인 시 `remote: Repository not found` 응답 발생 (원격 저장소 미생성 또는 접근 권한 확인 필요)
  - 기존 브랜드 리뉴얼 및 이번 명칭 통일·문서 갱신 변경분은 일괄 스테이징/커밋하지 않고 워킹 트리에 보존 중 (`push` 미수행)
- **런타임 / DB 상태**:
  - 현재 작업 환경(네트워크 제한 샌드박스)에서 MySQL 연결 시 `ETIMEDOUT`이 발생하여 실제 `rhoego_db` 접속, 데이터 건수, `/health` DB 연결 응답 및 브라우저 실동작은 **미확인** 상태임

---

## 2. 완료된 작업 (실제 파일 대조 확인 결과)

| 항목 | 확인 상태 | 근거 파일 / 확인 내용 |
| --- | --- | --- |
| 회원가입, 로그인, 로그아웃 | 확인됨 | `routes/auth.js`, `views/auth/register.ejs`, `views/auth/login.ejs` |
| 비밀번호 암호화 및 CSRF 보호 | 확인됨 | `bcrypt`(10 rounds, `routes/auth.js`), `middleware/csrf.js` (`ensureCsrfToken`, `verifyCsrfToken`), `app.js` |
| 회원 권한 및 관리자 기능 | 확인됨 | `middleware/auth.js` (`requireAuth`, `requireAdmin`), `routes/admin.js`, `views/admin/*` |
| 상품 목록 및 상세 페이지 | 확인됨 | `routes/products.js` (카테고리 필터, 검색, 상세 조회), `views/products/*` |
| 장바구니 기능 | 확인됨 | `routes/cart.js`, `utils/cart.js`, `views/cart/index.ejs` (`cart_json` 기반 추가/수량변경/삭제/재고확인) |
| 주문 기능 | 확인됨 | `routes/orders.js`, `utils/orders.js`, `views/orders/*` (`FOR UPDATE` 트랜잭션, 재고 차감, `orders_json` 저장) |
| 관리자 상품 및 주문 관리 | 확인됨 | `routes/admin.js`, `views/admin/products.ejs`, `product-form.ejs`, `orders.ejs`, `order-detail.ejs`, `members.ejs` |
| RHOEGO 브랜드 및 로고 적용 | 확인됨 | `public/images/rhoego-logo.svg`, `favicon.svg`, `hero-banner.svg`, `no-image.svg`, `views/partials/*`, `docs/RHOEGO_BRAND_RENEWAL.md` |
| 모바일 반응형 화면 구성 | 확인됨 | `public/css/style.css` (`@media` 1024px / 960px / 768px), `public/js/main.js` (모바일 드로어), `views/partials/header.ejs` |
| 프로젝트 폴더명 `RHOEGO` 및 패키지명 `rhoego` 변경 | 확인됨 | `C:\202638007\RHOEGO`, `package.json`, `package-lock.json` (`"name": "rhoego"`) |
| 인수인계 문서 및 AI 작업 규칙 구축 | 완료 | `AGENTS.md`, `docs/PROGRESS.md` 생성 및 커밋(`b439eae`), `.gitignore` 백업 파일 제외 규칙 보강 |
| 기술 식별자 RHOEGO 통일 및 Git `origin` 변경 (`2026-12-08`) | 완료 | `config/db.js`, `database.sql`, `.env.example`(`rhoego_db`), `app.js`, `routes/auth.js`(`rhoego.sid`, `rhoego-dev-fallback-secret`), `git remote set-url origin` (`https://github.com/202638007-lgtm/rhoego.git`), 문서 3종(`AGENTS.md`, `docs/PROGRESS.md`, `docs/RHOEGO_BRAND_RENEWAL.md`) 갱신 |

---

## 3. 아직 확인되지 않은 사항

다음 항목은 본 세션의 보안 원칙(`.env` 열람 금지) 및 실행 환경 제약(네트워크 제한 샌드박스에서 MySQL 연결 `ETIMEDOUT`, 브라우저 미실행)으로 직접 검증하지 못해 **미확인**으로 기록합니다.

| 항목 | 현재 상태 | 사유 |
| --- | --- | --- |
| 기존 `closet_db`를 `rhoego_db`로 복원 여부 | **미확인** | 현재 작업 환경에서 MySQL 연결 실패(`ETIMEDOUT`)로 실제 DB 목록/스키마 조회 불가 |
| 회원 데이터 3건, 상품 데이터 8건 복원 여부 | **미확인** | 동일 사유로 `members`, `products` 실 레코드 수 미조회 |
| `.env`의 `DB_NAME`이 `rhoego_db`로 설정되었는지 여부 | **미확인** | 보안 원칙상 `.env` 파일 열람 금지로 직접 확인하지 않음 |
| MySQL 연결 및 `/health` 정상 응답 여부 | **미확인** | `npm start` 기준 Express 서버는 기동(`GET /auth/login` HTTP `200`, `rhoego.sid` 쿠키 발급 확인)했으나, 샌드박스 환경에서 MySQL 연결 `ETIMEDOUT`으로 `/health` 요청 타임아웃 발생 |
| 브라우저에서 기본 쇼핑몰 정상 작동 여부 | **미확인** | 본 세션에서 실제 브라우저 E2E 화면 확인 미수행 |
| 새 GitHub 원격 저장소(`rhoego.git`) 접근 가능 여부 | **미확인 / 미접근** | `git ls-remote origin` 실행 시 `remote: Repository not found` 오류 발생 |

---

## 4. 현재 데이터베이스 구조

아래 구조는 저장소의 `database.sql` 파일 기준(`rhoego_db`)이며, 실제 실행 중인 MySQL 서버의 실시간 스키마 및 데이터 건수는 **미확인**입니다.

### `products` 테이블
- `id`: `INT AUTO_INCREMENT PRIMARY KEY`
- `name`: `VARCHAR(100) NOT NULL`
- `category`: `VARCHAR(50) NOT NULL` (`NEW`, `BEST`, `OUTER`, `TOP`, `BOTTOM`)
- `price`: `INT NOT NULL`
- `image`: `VARCHAR(255)`
- `description`: `TEXT`
- `stock`: `INT NOT NULL DEFAULT 0`
- `sizes`: `JSON`
- `colors`: `JSON`
- `created_at`: `DATETIME DEFAULT CURRENT_TIMESTAMP`

### `members` 테이블
- `id`: `INT AUTO_INCREMENT PRIMARY KEY`
- `userid`: `VARCHAR(50) NOT NULL UNIQUE`
- `password`: `VARCHAR(255) NOT NULL` (`bcrypt` 해시)
- `name`: `VARCHAR(50) NOT NULL`
- `email`: `VARCHAR(100) NOT NULL UNIQUE`
- `phone`: `VARCHAR(20)`
- `address`: `VARCHAR(255)`
- `role`: `VARCHAR(20) NOT NULL DEFAULT 'user'` (`'user'` / `'admin'`)
- `cart_json`: `JSON` (장바구니 항목 배열)
- `orders_json`: `JSON` (주문 스냅샷 배열)
- `created_at`: `DATETIME DEFAULT CURRENT_TIMESTAMP`

---

## 5. 최근 변경된 프로젝트 정보 (`2026-12-08`)

- **Git 원격 저장소 변경**: `origin` → `https://github.com/202638007-lgtm/rhoego.git`
- **기본 데이터베이스명 통일**: `config/db.js` (`DB_NAME || 'rhoego_db'`), `database.sql` (`CREATE DATABASE IF NOT EXISTS rhoego_db`, `USE rhoego_db`), `.env.example` (`DB_NAME=rhoego_db`)
  - 기존 MySQL의 `closet_db` 데이터베이스는 백업 및 데이터 보존 목적으로 삭제·변경하지 않고 유지
- **세션 식별자 통일**:
  - 세션 쿠키명: `rhoego.sid` (`app.js`, `routes/auth.js`)
  - 세션 폴백 시크릿: `rhoego-dev-fallback-secret` (`app.js`, 개발용 폴백 전용 — 운영 환경에서는 반드시 안전한 `SESSION_SECRET` 환경변수 사용 필수)
- **문서 정리**: `AGENTS.md`, `docs/PROGRESS.md`, `docs/RHOEGO_BRAND_RENEWAL.md` 갱신

---

## 6. 발견된 오류 및 주의사항

1. **세션 쿠키명 변경에 따른 기존 브라우저 세션 초기화**:
   - 세션 쿠키명을 `'rhoego.sid'`로 변경함에 따라 기존 쿠키로 로그인되어 있던 브라우저 세션은 초기화되며 재로그인이 필요합니다.
2. **개발용 세션 폴백 시크릿 보안 주의**:
   - `app.js`의 `'rhoego-dev-fallback-secret'`은 로컬 개발용 폴백 값일 뿐이므로, 실제 운영 환경(`NODE_ENV === 'production'`)에서는 반드시 예측 불가능한 `SESSION_SECRET` 환경변수를 설정해야 합니다.
3. **Git 원격 저장소(`rhoego.git`) 미확인**:
   - `git ls-remote origin` 결과 `remote: Repository not found`가 반환되었습니다. GitHub에 `202638007-lgtm/rhoego` 저장소를 생성하거나 접근 권한을 확인한 뒤 push해야 합니다.
4. **푸터 안내 링크 404**:
   - `views/partials/footer.ejs`에 `/about`, `/terms`, `/privacy` 링크가 있으나 `app.js`와 `routes/`에 해당 라우트가 구현되어 있지 않아 현재 404 응답이 반환됩니다.
5. **주문 취소 시 재고 복원 미구현**:
   - `routes/admin.js` 주문 상태 변경(`POST /admin/orders/:memberId/:orderId/status`)은 `orders_json`의 `status` 값만 변경하며, `주문취소`로 변경 시 `products.stock`을 자동 복구하지 않습니다.
6. **인메모리 세션 및 주문 락**:
   - `express-session`이 기본 MemoryStore를 사용하고 `routes/orders.js`의 중복 제출 락(`inFlightOrderTokens`)이 프로세스 메모리에 저장되므로, 서버 재시작 시 초기화됩니다.
7. **워킹 트리 미커밋 변경분 보존 상태**:
   - 기존 브랜드 리뉴얼, `package.json`/`package-lock.json`, `.gitignore` 및 이번 명칭 통일 변경분이 스테이징·커밋되지 않은 상태로 워킹 트리에 남아 있으므로, 커밋 전 `git status`와 `git diff` 검토가 필요합니다.

---

## 7. 다음에 진행할 작업

1. **로컬 일반 터미널에서 DB·서버·브라우저 실검증**:
   - `npm start` 실행 후 `http://localhost:3000/health` 응답(`database: "connected"`) 확인
   - MySQL `rhoego_db` 데이터(회원 3건, 상품 8건) 및 기존 `closet_db` 보존 상태 확인
   - 브라우저에서 회원가입/로그인(`rhoego.sid` 쿠키 발급·로그아웃 삭제), 상품 조회, 장바구니, 주문, 관리자 페이지, 모바일 반응형 화면 확인
2. **GitHub 원격 저장소(`rhoego.git`) 생성/권한 확인 및 워킹 트리 커밋 정리**:
   - GitHub `202638007-lgtm/rhoego` 저장소 생성 또는 권한 확인 후 `git ls-remote origin` 재확인
   - 워킹 트리의 변경 파일 검토 후 용도별로 안전하게 스테이징/커밋(`.env` 제외 필수) 및 필요 시 push
3. **안내 페이지 및 운영 고도화 (사용자 승인 후)**:
   - 푸터의 `/about`, `/terms`, `/privacy` 안내 페이지 추가 검토
   - 사업자 정보·도메인 확정 반영, 영구 세션 스토어 적용, 실제 결제(PG) 연동(사용자 승인 필수)

---

## 8. 마지막 검증 날짜

- **마지막 검증 날짜**: `2026-12-08`
- **검증 범위**:
  - `git remote -v` 새 주소(`https://github.com/202638007-lgtm/rhoego.git`) 적용 확인 (`git ls-remote origin`은 `Repository not found` 반환)
  - 프로젝트 소유 파일 대상 `CLOSET`/`closet`/`클로젯` 정적 검색 및 기술 식별자(`rhoego_db`, `rhoego.sid`, `rhoego-dev-fallback-secret`, `rhoego`) 통일 확인
  - `node --check` 문법 검사(`app.js`, `config/db.js`, `routes/auth.js` 등) 통과
  - `node app.js` 기동 후 `GET http://localhost:3000/auth/login` HTTP `200` 및 `Set-Cookie: rhoego.sid=...` 응답 확인
  - MySQL 실접속(`ETIMEDOUT`), `/health` DB 연결 응답, `rhoego_db` 레코드 수, 브라우저 UI 동작은 환경 제약 및 `.env` 열람 금지 원칙에 따라 **미확인**
