# AGENTS.md — RHOEGO 프로젝트 AI 작업 가이드

이 문서는 RHOEGO 의류 온라인 쇼핑몰 프로젝트의 구조, 운영 방법, 보안·백업 원칙 및 AI 개발 작업 규칙을 정의합니다. 다른 AI 도구나 새로운 작업 세션에서도 이 파일과 `docs/PROGRESS.md`를 읽고 일관되게 작업을 이어갈 수 있도록 작성되었습니다.

---

## 1. 프로젝트 목적과 기술 스택

- **공식 프로젝트명**: RHOEGO (`package.json` 패키지명: `rhoego`)
- **프로젝트 경로**: `C:\202638007\RHOEGO`
- **Git 원격 저장소**: `https://github.com/202638007-lgtm/rhoego.git`
- **기본 데이터베이스 이름**: `rhoego_db`
- **서비스 목적**: 모던 미니멀 콘셉트의 실제 의류 온라인 쇼핑몰
- **로컬 접속 주소**: `http://localhost:3000`
- **기술 스택**:
  - **Runtime / Module**: Node.js (CommonJS)
  - **Web Framework**: Express `^5.3.0` (`express`)
  - **View Engine**: EJS `^7.0.2` (`ejs`)
  - **Database**: MySQL (`mysql2 ^3.24.6`, `mysql2/promise` 커넥션 풀)
  - **Session / Auth / Security**: `express-session ^1.19.0`, `bcrypt ^6.0.0`, 커스텀 CSRF 미들웨어(`crypto.timingSafeEqual`)
  - **Env / Dev**: `dotenv ^18.0.10`, `nodemon ^3.1.14`

---

## 2. 프로젝트 폴더 구조

```text
RHOEGO/
├── AGENTS.md                   # AI 작업 규칙 및 프로젝트 핸드오프 가이드
├── app.js                      # Express 앱 진입점, 세션/CSRF/공통 locals/라우터/에러 핸들러
├── database.sql                # 초기 DB 스키마 정의 (products, members 테이블)
├── package.json                # 패키지 메타데이터 및 npm 스크립트
├── package-lock.json           # 의존성 잠금 파일
├── .env                        # [Git 제외 / 열람 금지] 로컬 환경변수
├── .env.example                # 환경변수 템플릿 (예시 값만 포함)
├── .gitignore                  # Git 추적 제외 규칙
├── config/
│   └── db.js                   # MySQL 커넥션 풀(pool) 및 연결 테스트(testConnection)
├── docs/
│   ├── PROGRESS.md             # 프로젝트 현재 상태, 완료/미확인 항목, DB 구조, 변경 이력
│   └── RHOEGO_BRAND_RENEWAL.md # RHOEGO 브랜드 리뉴얼 보고서
├── middleware/
│   ├── auth.js                 # requireAuth, requireAdmin, redirectIfAuthenticated
│   └── csrf.js                 # ensureCsrfToken, verifyCsrfToken
├── routes/
│   ├── index.js                # 메인(/), 헬스체크(/health)
│   ├── auth.js                 # 회원가입/로그인/로그아웃 (/auth/*)
│   ├── products.js             # 상품 목록/카테고리/검색/상세 (/products/*)
│   ├── cart.js                 # 장바구니 조회/추가/수량변경/삭제 (/cart/*)
│   ├── orders.js               # 주문내역/주문서/트랜잭션 주문생성/완료/상세 (/orders/*)
│   └── admin.js                # 관리자 대시보드/상품/회원/주문 관리 (/admin/*)
├── utils/
│   ├── cart.js                 # cart_json 및 상품 옵션(sizes/colors) 파싱 헬퍼
│   ├── orders.js               # orders_json 파싱, 주문번호 생성, 배송지 검증, 날짜 포맷
│   └── createAdmin.js          # 관리자 계정 생성 CLI 스크립트 (npm run create-admin)
├── scripts/
│   └── seedDemoData.js         # 시연용 일반 회원 및 데모 상품 8종 등록 스크립트
├── public/
│   ├── css/style.css           # 전체 스타일 및 모바일 반응형(@media 1024px/960px/768px)
│   ├── js/main.js              # 모바일 드로어, 검색 폼, 수량 스테퍼, 중복 제출 방지, 삭제 확인
│   └── images/                 # 브랜드 로고(rhoego-logo.svg), 파비콘(favicon.svg), 배너/데모 SVG
└── views/
    ├── index.ejs               # 메인 홈
    ├── error.ejs               # 공통 오류 페이지 (403, 404 등)
    ├── partials/               # header.ejs, footer.ejs
    ├── auth/                   # login.ejs, register.ejs
    ├── products/               # list.ejs, detail.ejs, not-found.ejs
    ├── cart/                   # index.ejs
    ├── orders/                 # list.ejs, checkout.ejs, complete.ejs, detail.ejs, not-found.ejs
    └── admin/                  # _nav.ejs, dashboard.ejs, products.ejs, product-form.ejs,
                                # members.ejs, member-detail.ejs, orders.ejs, order-detail.ejs
```

---

## 3. 서버 실행 및 종료 방법

- **일반 실행**:
  ```powershell
  npm start
  ```
  (`node app.js` 실행, 기본 포트 `3000` → `http://localhost:3000`)
- **개발 모드 실행** (`nodemon` 자동 재시작):
  ```powershell
  npm run dev
  ```
- **관리자 계정 생성**:
  ```powershell
  npm run create-admin
  ```
  (`.env`의 `ADMIN_USERID`, `ADMIN_PASSWORD`, `ADMIN_NAME`, `ADMIN_EMAIL` 환경변수를 사용하며 기존 동일 아이디/이메일이 있으면 변경하지 않고 중단)
- **시연용 데이터 등록 (필요 시, 사전 백업 후 사용)**:
  ```powershell
  node scripts/seedDemoData.js
  ```
  (`.env`의 `DEMO_MEMBER_*` 환경변수를 사용하며 트랜잭션 내 멱등 등록)
- **헬스체크 확인**:
  - `GET http://localhost:3000/health` 요청 시 `{ "server": "ok", "database": "connected" | "disconnected", "message": "..." }` JSON 반환
- **서버 종료 방법**:
  - 실행 중인 터미널에서 `Ctrl + C` 입력
  - 백그라운드에 `node` 프로세스가 남아 포트를 점유한 경우, 해당 프로세스 PID만 확인하여 정상 종료

---

## 4. 데이터베이스 연결 구조

- **연결 모듈**: `config/db.js`
  - `mysql2/promise`의 `mysql.createPool` 사용 (`waitForConnections: true`, `connectionLimit: 10`, `queueLimit: 0`, `charset: 'utf8mb4'`)
  - `testConnection()`으로 커넥션 획득 및 `conn.ping()` 검증
- **코드에서 참조하는 환경변수 이름** (`.env` 열람 없이 코드에서 확인된 키):
  - DB 연결: `DB_HOST` (기본 `'127.0.0.1'`), `DB_PORT` (기본 `3306`), `DB_USER` (기본 `'root'`), `DB_PASSWORD`, `DB_NAME` (코드 내 기본값 `'rhoego_db'`, 운영 설정은 `.env` 우선)
  - 서버/세션: `PORT` (기본 `3000`), `SESSION_SECRET`, `NODE_ENV`
  - 스크립트용: `ADMIN_USERID`, `ADMIN_PASSWORD`, `ADMIN_NAME`, `ADMIN_EMAIL`, `DEMO_MEMBER_USERID`, `DEMO_MEMBER_PASSWORD`, `DEMO_MEMBER_NAME`, `DEMO_MEMBER_EMAIL`, `DEMO_MEMBER_PHONE`, `DEMO_MEMBER_ADDRESS`
- **주요 테이블 구조 (`database.sql` 기준)**:
  - `products`: 상품 정보 (`id`, `name`, `category`, `price`, `image`, `description`, `stock`, `sizes` JSON, `colors` JSON, `created_at`)
  - `members`: 회원 정보 (`id`, `userid` UNIQUE, `password`, `name`, `email` UNIQUE, `phone`, `address`, `role` DEFAULT `'user'`, `cart_json` JSON, `orders_json` JSON, `created_at`)
  - 참고: 장바구니(`cart_json`)와 주문 내역(`orders_json`)은 별도 조인 테이블이 아니라 `members` 테이블의 JSON 컬럼에 저장되는 구조입니다.

---

## 5. 주요 기능과 관련 파일

| 기능 영역 | 라우트 / 엔드포인트 | 관련 코드 및 뷰 | 핵심 동작 |
| --- | --- | --- | --- |
| 메인 / 헬스체크 | `GET /`, `GET /health` | `routes/index.js`, `views/index.ejs` | 추천/신상품 조회, 5개 카테고리(`NEW`, `BEST`, `OUTER`, `TOP`, `BOTTOM`), DB 상태 확인 |
| 회원 인증 | `GET/POST /auth/register`, `GET/POST /auth/login`, `POST /auth/logout` | `routes/auth.js`, `middleware/auth.js`, `views/auth/*` | `bcrypt`(10 rounds) 암호화, 가입 시 서버에서 `role='user'` 강제, 로그인 시 `session.regenerate` 및 CSRF 토큰 재발급 |
| 보안 (CSRF/권한) | 전역 미들웨어 | `middleware/csrf.js`, `middleware/auth.js`, `app.js` | `POST` 등 상태 변경 요청 시 `_csrf` 또는 `x-csrf-token` 검증(`timingSafeEqual`), `requireAuth` / `requireAdmin` |
| 상품 목록/상세 | `GET /products`, `GET /products/:id` | `routes/products.js`, `views/products/*` | 카테고리 필터, 상품명 `LIKE` 검색(`escapeLike`), 옵션(`sizes`, `colors`) 파싱 |
| 장바구니 | `GET /cart`, `POST /cart/add`, `/update`, `/remove` | `routes/cart.js`, `utils/cart.js`, `views/cart/index.ejs` | `members.cart_json` 기반 옵션별 병합/수량 조절/삭제 및 실시간 재고 검증 |
| 주문 처리 | `GET /orders`, `GET /orders/checkout`, `POST /orders`, `GET /orders/complete/:orderId`, `GET /orders/:orderId` | `routes/orders.js`, `utils/orders.js`, `views/orders/*` | 체크아웃 토큰 + 인메모리 락(`inFlightOrderTokens`), `FOR UPDATE` 트랜잭션 재고 차감, `orders_json` 스냅샷 저장 및 `cart_json` 비우기 |
| 관리자 기능 | `GET /admin`, `/admin/products*`, `/admin/members*`, `/admin/orders*` | `routes/admin.js`, `views/admin/*` | 대시보드 통계, 상품 CRUD, 회원 조회 및 권한 변경(본인/마지막 관리자 해제 방지), 주문 조회 및 상태 변경 |
| 브랜드 / UI | 정적 자원 및 레이아웃 | `views/partials/*`, `public/css/style.css`, `public/js/main.js`, `public/images/*` | RHOEGO SVG 워드마크/파비콘, 반응형 헤더 및 모바일 드로어(`#mobileNavDrawer`) |

---

## 6. 코딩 및 파일 수정 시 준수사항

1. **CommonJS 및 기존 패턴 유지**: `require`/`module.exports` 구조와 `pool.execute` 파라미터 바인딩 패턴을 유지합니다.
2. **SQL 인젝션 방지**: 모든 SQL 쿼리에 `?` placeholder를 사용하고 사용자 입력을 문자열로 직접 결합하지 않습니다. `LIKE` 검색 시 `escapeLike()`를 사용합니다.
3. **CSRF 토큰 필수 포함**: 새로운 `POST` 폼이나 AJAX 변경 요청을 추가할 경우 반드시 `<input type="hidden" name="_csrf" value="<%= csrfToken %>" />` 또는 `x-csrf-token` 헤더를 포함합니다.
4. **권한 검증 유지**: 로그인 필수 라우트는 `requireAuth`, 관리자 라우트는 `requireAdmin`을 적용하며 회원가입/시드 경로에서 클라이언트 입력으로 `role`을 받지 않습니다.
5. **기술 식별자 및 세션 보안 관리**: `app.js`와 `routes/auth.js`의 세션 쿠키명은 `'rhoego.sid'`로 통일되어 있으며, `app.js`의 `'rhoego-dev-fallback-secret'`은 개발용 폴백일 뿐이므로 실제 운영 환경(`NODE_ENV === 'production'`)에서는 반드시 안전한 `SESSION_SECRET` 환경변수를 사용해야 합니다. `config/db.js`, `database.sql`, `.env.example`의 기본 DB 이름은 `'rhoego_db'`를 사용합니다.
6. **중복 구현 금지**: 장바구니/주문 JSON 파싱, 옵션 파싱, 날짜 포맷, 입력 검증은 `utils/cart.js`, `utils/orders.js` 등 기존 유틸을 재사용합니다.

---

## 7. 데이터베이스 변경 시 백업 원칙

1. **사전 백업 확인**: 테이블 스키마 변경, 컬럼 추가/수정, 데이터 일괄 수정·마이그레이션, 시드 실행 전 반드시 `mysqldump` 등으로 백업을 수행하고 백업 파일 존재 및 크기를 확인합니다.
2. **데이터 보존**: 기존 `closet_db` 데이터베이스와 기존 회원·상품 데이터는 백업 및 데이터 보존을 위해 임의로 삭제(`DELETE`/`TRUNCATE`/`DROP`/`RENAME DATABASE`)하거나 초기화하지 않습니다.
3. **트랜잭션 사용**: 재고/주문/권한 등 정합성이 중요한 DB 변경 로직은 `conn.beginTransaction()`, `FOR UPDATE`, `commit()`, `rollback()` 패턴을 유지합니다.
4. **백업 파일 Git 제외**: 백업 파일(`*.bak`, `*.backup`, `*.dump`, `*.sql.bak`, `*.sql.gz`, `backup/`, `backups/`)은 절대 Git에 추가하지 않습니다.

---

## 8. 보안 및 개인정보 보호 원칙

1. **`.env` 파일 접근 금지**: `.env` 파일은 열람, 출력, 수정, 커밋하지 않습니다. 필요한 환경변수 이름만 코드(`config/db.js`, `app.js`, `utils/createAdmin.js`, `scripts/seedDemoData.js`, `.env.example`)에서 확인합니다.
2. **비밀정보 문서/코드 기록 금지**: DB 비밀번호, `SESSION_SECRET`, API 키, 관리자 비밀번호, 회원 개인정보(이메일, 전화번호, 실주소, 비밀번호 해시 등)를 코드나 문서(`AGENTS.md`, `docs/PROGRESS.md` 포함)에 절대 기록하지 않습니다.
3. **Git 스테이징 안전 확인**: 커밋 전 반드시 `git status` 및 `git diff --cached`로 `.env`, `.env.*`, `node_modules/`, `*.log`, 백업 파일이 포함되지 않았는지 확인합니다.
4. **세션/쿠키/인증 보호**: `httpOnly: true`, `sameSite: 'lax'`, 운영 환경(`NODE_ENV === 'production'`)에서 `secure: true`와 `trust proxy` 설정을 임의로 완화하지 않습니다.

---

## 9. 테스트 및 검증 방법

1. **JavaScript 문법 검사**:
   ```powershell
   node --check app.js
   node --check config/db.js
   ```
   (수정한 `.js` 파일 전체에 대해 `node --check` 실행)
2. **EJS 템플릿 및 정적 리소스 점검**:
   - 수정한 `.ejs` 템플릿 렌더링 오류 여부 및 CSS/JS 경로 확인
3. **서버 및 DB 헬스체크**:
   - `npm start` 실행 후 `GET http://localhost:3000/health` 응답(`200`, `database: "connected"`) 확인
4. **기능 및 접근 제어 검증**:
   - 공개 페이지(`/`, `/products`, `/products/:id`) 정상 응답 확인
   - 비로그인 상태에서 보호 경로(`/cart`, `/orders`, `/admin`) 접근 시 `/auth/login` 리다이렉트(302) 확인
   - 일반 회원 계정의 `/admin` 접근 시 `403` 차단 확인
   - 회원가입 → 로그인 → 장바구니 담기/수량 변경 → 주문 생성 → 관리자 대시보드/상품/주문 관리 흐름 확인
5. **반응형 UI 확인**:
   - 데스크톱 및 모바일 뷰포트(`768px` 이하)에서 모바일 메뉴 버튼(`#mobileMenuBtn`), 드로어(`#mobileNavDrawer`), 상품 카드 레이아웃 확인

---

## 10. 프로젝트 핵심 원칙 및 AI 개발 작업 규칙

### 프로젝트 핵심 원칙
- 현재 프로젝트의 공식 명칭은 `RHOEGO`입니다.
- Git 원격 저장소는 `https://github.com/202638007-lgtm/rhoego.git` 입니다.
- 기본 데이터베이스 이름은 `rhoego_db`입니다.
- `.env`는 열람하거나 출력하거나 수정하지 않습니다.
- 기존 `closet_db`는 보존하며 임의로 삭제하지 않습니다.
- `app.js`의 `'rhoego-dev-fallback-secret'`은 개발용 폴백 시크릿일 뿐이며, 실제 운영 환경에서는 반드시 안전한 `SESSION_SECRET` 환경변수를 설정해야 합니다.

### AI 개발 작업 규칙 (13개 항목)

모든 AI 에이전트 및 개발 도구는 본 프로젝트에서 작업할 때 아래 13개 규칙을 반드시 준수합니다.

1. 새로운 작업을 시작하기 전에 `AGENTS.md`와 `docs/PROGRESS.md`를 먼저 읽습니다.
2. 기존 코드를 먼저 분석하고 불필요한 파일 수정이나 중복 구현을 하지 않습니다.
3. 사용자가 요청한 범위 안에서만 작업합니다.
4. 큰 작업은 작은 단계로 나누어 진행하고 각 단계의 결과를 보고합니다.
5. 데이터베이스 변경 전 반드시 백업 여부를 확인합니다.
6. 기존 회원 및 상품 데이터를 임의로 삭제하거나 변경하지 않습니다.
7. 실제 결제, 배포, 외부 서비스 연동은 사용자의 승인 없이 진행하지 않습니다.
8. API 키, 비밀번호, 개인정보를 코드나 문서에 기록하지 않습니다.
9. `.env` 파일은 열람하거나 출력하거나 수정하지 않습니다. 필요한 환경변수 이름만 코드에서 확인합니다.
10. `.env`, `node_modules`, 로그, 백업 파일, 비밀정보가 포함된 파일은 Git에 추가하지 않습니다.
11. `npm audit fix --force` 등 호환성을 깨뜨릴 수 있는 명령은 사용자 승인 없이 실행하지 않습니다.
12. 작업이 끝나면 `docs/PROGRESS.md`를 갱신합니다.
13. 변경한 파일과 변경 이유, 테스트 결과를 간결하게 보고합니다.
