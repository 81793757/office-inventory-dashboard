\# Office Inventory Dashboard — Backend Architecture



\- \*\*문서 버전:\*\* v1.1

\- \*\*연관 문서:\*\* `0\_one\_pager.md`, `1\_product\_requirements\_document.md`, `2\_user\_stories.md`, `3\_user\_flow\_and\_screens.md`, `4\_tech\_spec.md`

\- \*\*상태:\*\* Draft



\---



\## 1. 백엔드 설계 목표

1\. \*\*원자적 트랜잭션 보장:\*\* 재고 수량 변경(`items.current\_stock`)과 입출고 이력 생성(`inventory\_logs`)을 단일 데이터베이스 트랜잭션으로 처리해 데이터 불일치를 방지한다.

2\. \*\*동시성 및 음수 재고 방어:\*\* 동시 출고 요청이나 잘못된 수량 입력으로 재고가 음수가 되거나 이중 반영되지 않도록 검증과 DB 제약조건을 함께 적용한다.

3\. \*\*명확한 계층 분리:\*\* 라우팅/컨트롤러, 스키마 검증, 비즈니스 서비스, 데이터 접근 계층을 분리해 유지보수와 테스트를 쉽게 한다.



\---



\## 2. 기술 스택 및 디렉토리 구조



\### 2.1 백엔드 스택

\* \*\*런타임 및 프레임워크:\*\* Node.js + TypeScript (Express 또는 Fastify)

\* \*\*유효성 검증:\*\* Zod

\* \*\*ORM 및 데이터베이스:\*\* Prisma ORM + PostgreSQL



\### 2.2 디렉토리 구조

&#x20;   backend/

&#x20;   ├── prisma/

&#x20;   │   ├── schema.prisma           # items, inventory\_logs 스키마 및 인덱스

&#x20;   │   └── seed.ts                 # 초기 비품 및 이력 시드 데이터

&#x20;   ├── src/

&#x20;   │   ├── config/                 # 환경변수 로드 및 Prisma 클라이언트 초기화

&#x20;   │   ├── middlewares/            # roleGuard, errorHandler, requestLogger

&#x20;   │   ├── modules/

&#x20;   │   │   ├── dashboard/          # dashboard.routes.ts, dashboard.controller.ts, dashboard.service.ts

&#x20;   │   │   ├── items/              # items.routes.ts, items.controller.ts, items.service.ts, items.schema.ts

&#x20;   │   │   └── logs/               # logs.routes.ts, logs.controller.ts, logs.service.ts, logs.schema.ts

&#x20;   │   ├── utils/                  # AppError, calculateStockStatus

&#x20;   │   ├── app.ts                  # 미들웨어 및 라우터 등록

&#x20;   │   └── server.ts               # 서버 실행 엔트리포인트

&#x20;   └── package.json



\---



\## 3. 핵심 비즈니스 로직 및 트랜잭션 처리



\### 3.1 입출고 및 재고조정 트랜잭션 (`POST /api/v1/items/:id/transactions`)

1\. 대상 비품 조회 및 활성 상태(`is\_active === true`) 확인

2\. 거래 유형(`IN`, `OUT`, `ADJUST`)에 따른 변동 전·후 재고 계산

&#x20;  \* `IN`: `stock\_after = stock\_before + quantity` (`ADMIN` 전용)

&#x20;  \* `OUT`: `stock\_before >= quantity` 검증 후 `stock\_after = stock\_before - quantity` (`USER` / `ADMIN` 허용)

&#x20;  \* `ADJUST`: 실사 기준 조정 수량 반영 및 변동량 기록 (`ADMIN` 전용, 사유/메모 기재 권장)

3\. `items.current\_stock` 업데이트와 `inventory\_logs` 레코드 생성을 단일 트랜잭션으로 커밋

4\. 재고 상태(`OUT\_OF\_STOCK` / `LOW\_STOCK` / `NORMAL`)를 계산해 응답에 포함



\### 3.2 비품 마스터 등록, 수정 및 비활성화

\* \*\*신규 등록 (`POST /api/v1/items`):\*\* 필수값 검증 후 비품 생성; 초기 재고가 `0`보다 큰 경우 초기 재고 반영 이력을 함께 남길 수 있도록 구성

\* \*\*정보 수정 (`PATCH /api/v1/items/:id`):\*\* 품목명, 카테고리, 단위, 최소 재고, 보관 위치, 설명 수정 및 `updated\_at` 갱신

\* \*\*비활성화 (`DELETE /api/v1/items/:id`):\*\* 물리 삭제 대신 `is\_active = false`로 Soft Delete 처리해 기존 `inventory\_logs` 이력 참조를 보존하고 활성 목록·KPI 집계에서 제외



\---



\## 4. 권한 제어 및 입력 검증 정책



\### 4.1 역할 가드 (`roleGuard`)

\* MVP 단계에서는 요청 헤더(예: `x-user-role: ADMIN | USER`) 또는 경량 세션 기준으로 역할을 판별한다.

\* 비품 등록·수정·비활성화 및 `IN`, `ADJUST` 트랜잭션은 `ADMIN` 권한을 요구하며, 일반 직원 요청 시 `403` 에러를 반환한다.

\* 추후 사내 인증(JWT / OAuth2) 도입 시 미들웨어에서 사용자·역할을 주입하는 방식으로 확장한다.



\### 4.2 Zod 스키마 검증

\* `quantity` 및 `safety\_stock`: 정수 검증 및 하한선(`quantity >= 1`, `safety\_stock >= 0`) 적용

\* `name`, `category`, `unit`, `actor\_name`: 공백 문자열(`trim().min(1)`) 차단

\* `type`: `'IN' | 'OUT' | 'ADJUST'` 허용 목록 제한



\---



\## 5. 이력 불변성, 인덱스 및 에러 처리

\* \*\*이력 불변(Append-Only):\*\* 생성된 입출고 이력은 수정·삭제 API를 제공하지 않으며, 재고 오차는 `ADJUST` 트랜잭션으로 기록한다.

\* \*\*인덱스:\*\* `items(is\_active, category)`, `inventory\_logs(item\_id, created\_at)`, `inventory\_logs(created\_at, type)` 조합으로 필터 및 정렬 조회 성능을 확보한다.

\* \*\*표준 에러 응답:\*\* 유효성 오류(`400`), 재고 부족(`400`), 권한 없음(`403`), 대상 없음(`404`), 서버 오류(`500`)를 일관된 JSON 포맷으로 반환한다.

