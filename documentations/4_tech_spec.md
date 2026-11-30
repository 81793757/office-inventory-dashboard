\# Office Inventory Dashboard — Technical Specification (Tech Spec)



\- \*\*문서 버전:\*\* v1.2

\- \*\*연관 문서:\*\* `0\_one\_pager.md`, `1\_product\_requirements\_document.md`, `2\_user\_stories.md`, `3\_user\_flow\_and\_screens.md`

\- \*\*상태:\*\* Draft



\---



\## 1. 목적 및 시스템 개요

본 문서는 \*\*비품실 재고 관리 대시보드(Office Inventory Dashboard)\*\*의 MVP 구현을 위한 기술 스택, 시스템 아키텍처, 프론트엔드·백엔드 설계 방향, 데이터베이스 스키마, REST API 및 핵심 비즈니스 규칙을 하나의 문서로 정의한다.



\### 설계 핵심 원칙

1\. \*\*데이터 정합성:\*\* 재고 수량 변경과 입출고 이력 생성을 단일 트랜잭션으로 처리해 불일치를 방지한다.

2\. \*\*빠른 현장 입력 UX:\*\* 일반 직원이 10초 이내에 출고를 기록하고, 관리자가 부족/품절 품목을 즉시 파악할 수 있도록 구성한다.

3\. \*\*점진적 확장성:\*\* 초기 MVP는 경량 역할 모드(`USER` / `ADMIN`)로 빠르게 구축하고, 추후 사내 인증(SSO/JWT) 및 권한 세분화로 확장한다.



\---



\## 2. 권장 기술 스택



| 영역 | 선택 기술 | 선정 사유 |

| :--- | :--- | :--- |

| \*\*Frontend\*\* | React + TypeScript + Vite | 빠른 개발 속도와 타입 안정성 확보 |

| \*\*Styling / UI\*\* | Tailwind CSS + Lucide Icons | PC 테이블과 모바일 카드 뷰 등 반응형 UI 신속 구현 |

| \*\*Server State\*\* | TanStack Query | 조회 캐싱 및 입출고/등록 후 연관 데이터 자동 갱신 |

| \*\*Backend\*\* | Node.js + TypeScript (Express 또는 Fastify) | 프론트엔드와 타입 공유 및 간결한 REST API 구성 |

| \*\*ORM / Validation\*\* | Prisma ORM + Zod | 트랜잭션 제어, 타입 안전한 쿼리, 요청값 유효성 검증 |

| \*\*Database\*\* | PostgreSQL | ACID 트랜잭션, `CHECK` 제약조건 및 인덱스 지원 |



\---



\## 3. 시스템 아키텍처



\[Client: PC / Mobile Browser]

&#x20;      │  HTTPS (REST API / JSON)

&#x20;      ▼

\[Frontend: React SPA]

&#x20; ├── Pages: Dashboard(/), Inventory(/items), Logs(/logs)

&#x20; └── Modals: TransactionModal, ItemFormModal, ItemDetailModal

&#x20;      │

&#x20;      ▼

\[Backend API Server: Node.js + TypeScript]

&#x20; ├── Validation (Zod) \& Role Guard (USER / ADMIN)

&#x20; └── Transaction Service (Prisma)

&#x20;      │  ACID Transaction

&#x20;      ▼

\[Database: PostgreSQL]

&#x20; ├── items (비품 마스터)

&#x20; └── inventory\_logs (입출고 이력 - Append Only)



\---



\## 4. 프론트엔드 및 백엔드 설계 요약



\### 4.1 프론트엔드 구조 및 UX 포인트

\* \*\*화면 구성:\*\* 메인 대시보드(`/`), 비품 목록(`/items`), 입출고 이력(`/logs`) 및 입출고 처리·비품 등록/수정·비품 상세 모달로 구성한다.

\* \*\*상태 관리:\*\* 서버 데이터는 TanStack Query로 관리해 입출고 완료 시 대시보드 KPI와 목록을 즉시 갱신하고, 역할(`USER`/`ADMIN`)과 최근 처리자 이름은 `localStorage`를 활용해 입력 편의성을 높인다.

\* \*\*반응형 및 방어적 UX:\*\* 모바일 화면(너비 768px 미만)에서는 카드형 리스트를 제공하고, 출고 시 현재 재고 초과 입력 차단 및 요청 중 버튼 비활성화로 중복 반영을 막는다.



\### 4.2 백엔드 구조 및 트랜잭션 포인트

\* \*\*계층 분리:\*\* `routes / controllers` — `schemas (Zod)` — `services` — `prisma` 구조로 분리해 검증과 비즈니스 규칙을 명확히 한다.

\* \*\*원자적 트랜잭션 및 동시성 제어:\*\* 입출고(`IN`, `OUT`) 및 재고조정(`ADJUST`) 처리 시 재고 계산·갱신과 로그 저장을 하나의 트랜잭션으로 묶고, DB `CHECK (current\_stock >= 0)` 제약조건과 함께 처리해 음수 재고나 누락을 방지한다.

\* \*\*권한 및 이력 정책:\*\* 비품 등록/수정/비활성화 및 `IN`/`ADJUST` 처리는 `ADMIN`만 허용하며, 생성된 입출고 이력은 수정·삭제 없이 유지하고 오차는 `ADJUST`로 보정한다.



\---



\## 5. 데이터베이스 스키마



\### 5.1 `items` (비품 마스터)

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |

| :--- | :--- | :--- | :--- |

| `id` | `UUID` | `PK` | 비품 고유 식별자 |

| `name` | `VARCHAR(120)` | `NOT NULL` | 품목명 |

| `category` | `VARCHAR(50)` | `NOT NULL` | 카테고리 |

| `unit` | `VARCHAR(20)` | `NOT NULL` | 단위 (개, 박스, 권, 팩 등) |

| `current\_stock` | `INTEGER` | `NOT NULL, DEFAULT 0, CHECK (>= 0)` | 현재 재고 수량 |

| `safety\_stock` | `INTEGER` | `NOT NULL, DEFAULT 0, CHECK (>= 0)` | 최소 재고(안전재고) 기준 |

| `location` | `VARCHAR(100)` | `NULL` | 비품실 보관 위치 |

| `description` | `TEXT` | `NULL` | 비품 설명 |

| `is\_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | 활성 여부 (`FALSE` 시 Soft Delete) |

| `created\_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT NOW()` | 등록 일시 |

| `updated\_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT NOW()` | 최종 수정 일시 |



\### 5.2 `inventory\_logs` (입출고 이력)

| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |

| :--- | :--- | :--- | :--- |

| `id` | `UUID` | `PK` | 이력 고유 식별자 |

| `item\_id` | `UUID` | `FK -> items(id), NOT NULL` | 대상 비품 ID |

| `type` | `VARCHAR(10)` | `NOT NULL, CHECK (IN, OUT, ADJUST)` | 거래 유형 |

| `quantity` | `INTEGER` | `NOT NULL, CHECK (> 0)` | 변동 수량 |

| `stock\_before` | `INTEGER` | `NOT NULL` | 변동 전 재고 |

| `stock\_after` | `INTEGER` | `NOT NULL, CHECK (>= 0)` | 변동 후 재고 |

| `actor\_name` | `VARCHAR(60)` | `NOT NULL` | 처리자/사용자명 |

| `note` | `TEXT` | `NULL` | 메모/비고 |

| `created\_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT NOW()` | 처리 일시 |



\---



\## 6. 핵심 비즈니스 규칙 및 REST API



\### 6.1 재고 상태 판정 규칙

\* `current\_stock === 0` → \*\*품절\*\*

\* `0 < current\_stock <= safety\_stock` → \*\*부족\*\*

\* `current\_stock > safety\_stock` → \*\*정상\*\*



\### 6.2 API 엔드포인트 (`/api/v1`)

| Method | Endpoint | 권한 | 설명 |

| :--- | :--- | :---: | :--- |

| `GET` | `/dashboard/summary` | All | KPI 요약, 부족 품목, 최근 이력 조회 |

| `GET` | `/items` | All | 비품 목록 조회(검색, 카테고리, 상태 필터, 위험도순 정렬) |

| `GET` | `/items/:id` | All | 비품 상세 및 해당 품목 이력 조회 |

| `POST` | `/items` | Admin | 신규 비품 등록 |

| `PATCH` | `/items/:id` | Admin | 비품 정보 및 최소 재고 수정 |

| `DELETE` | `/items/:id` | Admin | 비품 비활성화 (`is\_active = false`) |

| `POST` | `/items/:id/transactions` | All / Admin | 입출고(`OUT`은 All, `IN`/`ADJUST`는 Admin) 처리 |

| `GET` | `/logs` | All | 전체 입출고 이력 조회(기간, 유형, 검색어 필터) |

