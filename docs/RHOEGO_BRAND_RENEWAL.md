# RHOEGO 브랜드 리뉴얼 보고서

## 1. 브랜드명 변경 전후

| 구분 | 변경 전 (이전 프로젝트명 기준) | 변경 후 |
| --- | --- | --- |
| 공식 브랜드명 | 이전 프로젝트명 (국문/영문 브랜드명) | RHOEGO |
| 기본 사이트 타이틀 | `이전 프로젝트명 \| 모던 미니멀 패션 스토어` | `RHOEGO \| 모던 미니멀 패션 스토어` |
| 관리자 타이틀 접미사 | `이전 프로젝트명` / `이전 프로젝트명 관리자` | `RHOEGO 관리자` |
| 관리자 상단 배지 | 이전 영문 관리자 배지 | `RHOEGO ADMIN` |
| 로고 표현 | 텍스트 워드마크 (이전 프로젝트명) | 전용 SVG 기하학적 영문 워드마크 (`rhoego-logo.svg`) |
| Favicon | 빈 데이터 URI (`data:,`) | 전용 SVG 모노그램 파비콘 (`favicon.svg`) |
| 메인 히어로 타이틀 | `ESSENTIAL MINIMAL` + 이전 영문 브랜드명 | `ESSENTIAL MINIMAL RHOEGO` |
| 에디토리얼 배너 문구 | 이전 영문 브랜드명 + `ATELIER` | `RHOEGO ATELIER` |
| 메타 / OG 정보 | 미설정 | `meta description`, `og:type`, `og:site_name("RHOEGO")`, `og:title`, `og:description` |

---

## 2. 수정한 파일 목록

### 뷰 템플릿 (`views/`)
- `views/partials/header.ejs`: 페이지 제목 기본값, `meta description`, `og:type` / `og:site_name` / `og:title` / `og:description`, `favicon.svg` 연결, 데스크톱/모바일 드로어 RHOEGO SVG 워드마크 적용
- `views/partials/footer.ejs`: RHOEGO SVG 워드마크 적용, 브랜드 소개 및 저작권 표기(`© 2026 RHOEGO. All rights reserved.`) 변경, 기존 임시 도메인 이메일 및 임시 사업자 정보 문구 제거 후 안내 준비 문구로 정리
- `views/index.ejs`: 메인 히어로 타이틀/소개 문구, 배너 `alt` 텍스트, 추천 상품 빈 상태 안내 문구 변경
- `views/auth/login.ejs`: 로그인 안내 문구 및 회원가입 유도 문구 변경
- `views/auth/register.ejs`: 회원가입 안내 문구 및 이메일 placeholder(`name@example.com`) 변경
- `views/cart/index.ejs`: 빈 장바구니 안내 문구 변경
- `views/orders/list.ejs`: 빈 주문 내역 안내 문구 변경
- `views/admin/_nav.ejs`: 관리자 네비게이션 배지(`RHOEGO ADMIN`) 변경

### 라우트·미들웨어·서버 (`routes/`, `middleware/`, `app.js`)
- `app.js`: 서버 실행 로그 메시지(`[Server] RHOEGO server is running ...`), 세션 쿠키명(`rhoego.sid`), 개발용 세션 폴백 시크릿(`rhoego-dev-fallback-secret`) 통일
- `middleware/auth.js`: 403 권한 없음 페이지 타이틀 변경
- `routes/index.js`: 메인 페이지 타이틀 및 `BEST` 카테고리 설명 문구 변경
- `routes/auth.js`: 회원가입/로그인 페이지 타이틀 변경 및 로그아웃 쿠키 삭제 대상(`rhoego.sid`) 통일
- `routes/products.js`: 상품 목록/카테고리/검색/상세/404 페이지 타이틀 변경
- `routes/cart.js`: 장바구니 페이지 타이틀 변경
- `routes/orders.js`: 주문 내역/주문서/주문 완료/주문 상세/404 페이지 타이틀 변경
- `routes/admin.js`: 관리자 대시보드/상품/회원/주문/오류 페이지 타이틀 변경

### 스타일·이미지·환경 템플릿 (`public/`, `config/`, `database.sql`, `.env.example`, `package.json`)
- `public/css/style.css`: `.brand-logo-img`, `.footer-logo-img`, 모바일 드로어 로고 정렬(`.mobile-drawer-header .brand-logo`) 스타일 추가
- `public/images/hero-banner.svg`: `aria-label` 및 `RHOEGO ATELIER` 텍스트 변경
- `public/images/no-image.svg`: `aria-label` 및 `RHOEGO` 워드마크 텍스트 변경
- `.env.example`: `DB_NAME=rhoego_db`, `ADMIN_NAME`, `DEMO_MEMBER_NAME` 예시 값 정리
- `config/db.js`, `database.sql`: 기본 데이터베이스 이름을 `rhoego_db`로 통일
- `package.json`, `package-lock.json`: 패키지명을 `rhoego`로 통일

---

## 3. 신규 생성한 로고 및 이미지

- `public/images/rhoego-logo.svg`: White / Black / Beige 미니멀 톤과 조화를 이루는 `#111111` 단색 기하학적 산세리프 벡터 패스 기반의 `RHOEGO` 영문 워드마크
- `public/images/favicon.svg`: `#111111` 다크 배경 위에 `#faf8f5` `R` 모노그램과 `#c8b69e` 베이지 포인트 라인을 배치한 전용 파비콘

---

## 4. 기술적 식별자 통일 현황

브랜드 리뉴얼 초기에는 무중단 호환성을 위해 이전 프로젝트명 기반 기술 식별자를 임시 유지했으나, 이후 후속 정리를 통해 프로젝트 식별자를 RHOEGO 기준으로 통일했습니다.

- 프로젝트 폴더 경로: `C:\202638007\RHOEGO`
- 패키지 이름: `"name": "rhoego"` (`package.json`, `package-lock.json`)
- 기본 데이터베이스명: `rhoego_db` (`database.sql`, `config/db.js`, `.env.example` — 기존 MySQL의 이전 데이터베이스는 백업·보존 목적으로 유지)
- 세션 쿠키명: `rhoego.sid` (`app.js`, `routes/auth.js`)
- 개발용 세션 폴백 시크릿: `rhoego-dev-fallback-secret` (`app.js` — 운영 환경에서는 반드시 안전한 `SESSION_SECRET` 환경변수 필수)
- Git 원격 저장소(`origin`): `https://github.com/202638007-lgtm/rhoego.git`
- 데이터베이스 테이블 및 컬럼명: `members`, `products`, `cart_json`, `orders_json` 등 기존 스키마 유지
- 기존 URL 및 라우트 경로: `/`, `/auth/*`, `/products/*`, `/cart/*`, `/orders/*`, `/admin/*`, `/health`

---

## 5. 기존 기능 유지 여부

- 회원가입, 로그인/로그아웃, CSRF 검증 및 세션 인증 유지
- 상품 목록, 카테고리 필터, 상품명 검색, 상품 상세 옵션 선택 유지
- 장바구니 담기, 수량 변경, 삭제 및 재고 확인 로직 유지
- 주문서 작성, 트랜잭션 기반 주문 생성 및 주문 내역/상세 조회 유지
- 관리자 대시보드, 상품 CRUD, 회원 권한 관리, 주문 상태 관리 기능 유지

---

## 6. 테스트 결과

| 검증 항목 | 결과 | 세부 내용 |
| --- | --- | --- |
| EJS 템플릿 컴파일 | 통과 (리뉴얼 당시 확인) | `views/` 하위 23개 `.ejs` 파일 모두 컴파일 성공 |
| JavaScript 문법 검사 | 통과 (`2026-12-08`) | `app.js`, `config/`, `middleware/`, `routes/`, `utils/`, `scripts/`, `public/js/` 등 15개 `.js` 파일 `node --check` 통과 |
| 정적 문자열 검색 | 통과 (`2026-12-08`) | 프로젝트 소유 코드·설정에서 이전 브랜드명 및 이전 기술 식별자 제거 완료 (기존 DB 보존 안내 문구 제외) |
| Express 서버 & DB 헬스체크 | 환경 제약 (`ETIMEDOUT`) | 리뉴얼 당시 HTTP 200 확인; 이후 샌드박스 환경에서는 네트워크 제한으로 MySQL 연결 `ETIMEDOUT` 발생(일반 로컬 환경 재확인 필요) |

---

## 7. DB 변경 여부

- 스키마 테이블/컬럼 구조 변경: 없음 (`products`, `members` 테이블 구조 동일)
- 기존 MySQL의 이전 데이터베이스 및 레코드 데이터는 백업·보존 원칙에 따라 삭제·변경하지 않고 유지합니다.

---

## 8. 남아 있는 이전 브랜드 표시

- **사용자에게 노출되는 UI / HTML / SVG / 타이틀 / 메타 영역**: **0건** (전체 제거 완료)
- **코드 및 설정 내 기술 식별자**: `rhoego`, `rhoego_db`, `rhoego.sid`, `rhoego-dev-fallback-secret`으로 통일 완료 (단, `AGENTS.md` 및 `docs/PROGRESS.md` 내 기존 DB 보존 원칙 문서에는 보존 대상 DB명 참조가 남아 있음)

---

## 9. 추가로 개선할 사항

1. **도메인·사업자 정보 확정 반영**: 공식 도메인 및 사업자 정보가 확정되면 `views/partials/footer.ejs`와 `views/partials/header.ejs`(`og:url`, `og:image` 절대 URL)를 업데이트합니다.
2. **안내 페이지 라우트 추가**: 푸터의 `/about`(브랜드 소개), `/terms`(이용약관), `/privacy`(개인정보처리방침) 링크에 대응하는 정적/동적 안내 페이지를 추후 추가하면 완성도가 높아집니다.
3. **고해상도 파비콘 확장**: Apple Touch Icon(`apple-touch-icon.png`) 및 `favicon.ico`를 추가 생성해 구형 브라우저 및 모바일 홈 화면 추가 대응을 보완할 수 있습니다.
4. **결제 시스템 연동 준비**: 향후 PG사 연동 시 결제창 호출 상호명 및 주문 알림 문구에 `RHOEGO` 브랜드명이 일관되게 전달되도록 구성합니다.
