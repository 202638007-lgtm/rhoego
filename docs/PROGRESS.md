# PROGRESS.md — RHOEGO 프로젝트 진행 현황

이 문서는 `RHOEGO` 프로젝트의 현재 상태, 실제 파일 검증 결과, 미확인 사항, 데이터베이스 구조 및 향후 작업을 기록하는 인수인계 문서입니다. 확인되지 않은 런타임·DB·`.env` 상태는 추측하지 않고 **미확인**으로 표기합니다.

---

## 1. 프로젝트 현재 상태

- **프로젝트명**: RHOEGO (`package.json` `"name": "rhoego"`)
- **프로젝트 경로**: `C:\202638007\RHOEGO`
- **로컬 접속 주소**: `http://localhost:3000` (기본 포트 `3000`)
- **코드 상태**:
  - 쇼핑몰 핵심 기능(회원 인증, 상품 조회/검색, 장바구니, 트랜잭션 주문, 관리자 대시보드/상품/회원/주문 관리) 및 RHOEGO 브랜드 UI·모바일 반응형 구성이 코드베이스에 구현되어 있음
  - 주요 JavaScript 파일 15개에 대한 `node --check` 문법 검사 통과 (`2026-12-08` 확인)
- **Git 상태**:
  - 기존 Git 저장소(`main` 브랜치, 초기 커밋 `9bc2b1e first commit`, 원격 `origin`: `https://github.com/202638007-lgtm/closet.git`) 유지 중
  - 기존 브랜드 리뉴얼 및 `package.json`/`package-lock.json` 프로젝트명 변경 작업분이 워킹 트리에 미커밋 상태로 남아 있음
  - 이번 인수인계 작업에서는 기존 미커밋 파일을 임의 스테이징하지 않고 `AGENTS.md`와 `docs/PROGRESS.md`만 별도 커밋 대상으로 관리함
- **런타임 / DB 상태**:
  - 현재 작업 환경(네트워크 제한 샌드박스)에서 MySQL 연결 시 `ETIMEDOUT`이 발생하여 실제 DB 접속 및 브라우저 실동작은 **미확인** 상태임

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
| 프로젝트 폴더명 `closet` → `RHOEGO` 변경 | 확인됨 | 현재 작업 디렉토리 `C:\202638007\RHOEGO` |
| `package.json` 프로젝트명 `rhoego` 변경 | 확인됨 | `package.json` 및 `package-lock.json`의 `"name": "rhoego"` 확인 (Git 워킹 트리 미커밋 상태) |
| 인수인계 문서 및 AI 작업 규칙 구축 | 완료 | `AGENTS.md`, `docs/PROGRESS.md` 생성 및 `.gitignore` 백업 파일 제외 규칙 보강 |

---

## 3. 아직 확인되지 않은 사항

다음 항목은 이전 기록으로 전달되었으나, 본 세션의 보안 원칙(`.env` 열람 금지) 및 실행 환경 제약(네트워크 제한 샌드박스에서 MySQL 연결 `ETIMEDOUT`, 브라우저 미실행)으로 직접 검증하지 못해 **미확인**으로 기록합니다.

| 항목 | 현재 상태 | 사유 |
| --- | --- | --- |
| 기존 `closet_db`를 `rhoego_db`로 복원 여부 | **미확인** | 현재 작업 환경에서 MySQL 연결 실패(`ETIMEDOUT`)로 실제 DB 목록/스키마 조회 불가 |
| 회원 데이터 3건, 상품 데이터 8건 복원 여부 | **미확인** | 동일 사유로 `members`, `products` 실 레코드 수 미조회 |
| `.env`의 `DB_NAME`을 `rhoego_db`로 변경 여부 | **미확인** | 보안 원칙상 `.env` 파일 열람 금지로 직접 확인하지 않음 |
| MySQL 연결 및 서버 실행 정상 여부 | **미확인** | `config/db.js`의 `testConnection()` 호출 시 현재 샌드박스 환경에서 `ETIMEDOUT` 발생 (일반 로컬 환경 재확인 필요) |
| 브라우저에서 기본 쇼핑몰 정상 작동 여부 | **미확인** | 본 세션에서 실제 서버 기동 및 브라우저 E2E 화면 확인 미수행 |

---

## 4. 현재 데이터베이스 구조

아래 구조는 저장소의 `database.sql` 파일 기준이며, 실제 실행 중인 MySQL 서버(`rhoego_db`)의 실시간 스키마 및 데이터 건수는 **미확인**입니다.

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

## 5. 최근 변경된 프로젝트 정보

- **폴더명 변경**: `closet` → `RHOEGO` (`C:\202638007\RHOEGO`)
- **패키지명 변경**: `package.json`, `package-lock.json`의 `"name"`을 `"closet"` → `"rhoego"`로 변경 (워킹 트리 수정 상태, 미커밋)
- **브랜드 리뉴얼**: UI, 페이지 타이틀, 메타/OG 태그, SVG 로고(`rhoego-logo.svg`), 파비콘(`favicon.svg`), 배너/플레이스홀더 SVG를 `RHOEGO`로 교체 (`docs/RHOEGO_BRAND_RENEWAL.md` 참고, 워킹 트리 수정·미추적 상태)
- **인수인계 환경 구축 (`2026-12-08`)**:
  - 루트에 `AGENTS.md` 생성
  - `docs/PROGRESS.md` 생성
  - `.gitignore`에 백업 파일(`*.bak`, `*.backup`, `*.dump`, `*.sql.bak`, `*.sql.gz`, `backup/`, `backups/`) 및 `.env.*`(`!.env.example` 예외) 제외 규칙 보강 (워킹 트리 수정 상태)

---

## 6. 발견된 오류 및 주의사항

1. **잔존 `closet` 식별자 불일치 주의**:
   - `config/db.js`의 `DB_NAME` 폴백 기본값이 `'closet_db'`로 남아 있음 (`.env`에 `DB_NAME`이 없으면 `closet_db`를 참조함)
   - `database.sql`과 `.env.example`에도 `closet_db`가 남아 있음
   - `app.js` 및 `routes/auth.js`의 세션 쿠키명은 `'closet.sid'`, `app.js`의 세션 폴백 시크릿은 `'closet-dev-fallback-secret'`임
   - Git 원격 저장소 `origin` URL이 `https://github.com/202638007-lgtm/closet.git`으로 설정되어 있음
2. **푸터 안내 링크 404**:
   - `views/partials/footer.ejs`에 `/about`, `/terms`, `/privacy` 링크가 있으나 `app.js`와 `routes/`에 해당 라우트가 구현되어 있지 않아 현재 404 응답이 반환됨
3. **주문 취소 시 재고 복원 미구현**:
   - `routes/admin.js` 주문 상태 변경(`POST /admin/orders/:memberId/:orderId/status`)은 주석에 명시된 대로 `orders_json`의 `status` 값만 변경하며, `주문취소`로 변경 시 `products.stock`을 자동 복구하지 않음
4. **인메모리 세션 및 주문 락**:
   - `express-session`이 기본 MemoryStore를 사용하고 `routes/orders.js`의 중복 제출 락(`inFlightOrderTokens`)이 프로세스 메모리에 저장되므로, 서버 재시작 시 세션·락 상태가 초기화되며 다중 인스턴스 환경에는 적합하지 않음
5. **워킹 트리 미커밋 변경분 존재**:
   - `git status` 상 브랜드 리뉴얼 및 패키지명 변경 관련 22개 수정 파일(및 `.gitignore` 수정)과 미추적 파일(`docs/RHOEGO_BRAND_RENEWAL.md`, `public/images/favicon.svg`, `public/images/rhoego-logo.svg`)이 스테이징되지 않은 상태로 남아 있음

---

## 7. 다음에 진행할 작업

1. **로컬 환경 런타임·DB 실검증 (최우선)**:
   - 일반 로컬 터미널에서 `npm start` 실행 후 `http://localhost:3000/health` 응답(`database: "connected"`) 확인
   - `rhoego_db` 복원 여부 및 `members`(3건), `products`(8건) 데이터 확인
   - 브라우저에서 회원가입/로그인, 상품 조회, 장바구니, 주문, 관리자 페이지, 모바일 반응형 화면 정상 작동 확인
2. **기존 미커밋 작업분 Git 정리**:
   - 브랜드 리뉴얼(`views/`, `routes/`, `public/`, `docs/RHOEGO_BRAND_RENEWAL.md`), `package.json`/`package-lock.json`, `.gitignore` 변경분 검토 후 용도별 커밋 진행 여부 결정
3. **식별자 및 미구현 페이지 정리 (사용자 승인 후)**:
   - `config/db.js`, `database.sql`, `.env.example`의 `closet_db` 기본값을 `rhoego_db`로 통일할지 검토
   - 푸터의 `/about`, `/terms`, `/privacy` 정적/동적 안내 페이지 추가 여부 결정
4. **운영 고도화 (추후 사용자 승인 시)**:
   - 사업자 정보·도메인 확정 반영, MySQL/Redis 기반 세션 스토어 적용, 실제 결제(PG) 연동(사용자 승인 필수)

---

## 8. 마지막 검증 날짜

- **마지막 검증 날짜**: `2026-12-08`
- **검증 범위**:
  - 프로젝트 전체 파일 구조 및 라우트·미들웨어·유틸·뷰·CSS·JS 코드 정적 확인 완료
  - 주요 JavaScript 15개 파일 `node --check` 문법 검사 통과
  - `.gitignore` 및 Git 저장소 상태 확인 완료 (`.env` 미추적·무시 확인)
  - MySQL 실접속, `rhoego_db` 데이터 건수, 서버 HTTP 응답, 브라우저 UI 동작은 현재 환경 제약 및 `.env` 열람 금지 원칙에 따라 **미확인**
