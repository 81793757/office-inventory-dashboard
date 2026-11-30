\# Office Inventory Dashboard — Implementation Plan



\- \*\*문서 버전:\*\* v1.0

\- \*\*연관 문서:\*\* `0\_one\_pager.md`, `1\_product\_requirements\_document.md`, `2\_user\_stories.md`, `3\_user\_flow\_and\_screens.md`, `4\_tech\_spec.md`, `4\_1\_frontend\_architecture.md`, `4\_2\_backend\_architecture.md`

\- \*\*상태:\*\* Draft



\---



\## 1. 구현 개요 및 진행 전략

본 문서는 \*\*비품실 재고 관리 대시보드(Office Inventory Dashboard)\*\*의 미니멀 MVP(React + Vite + Tailwind + Supabase)를 단계별로 구현하기 위한 실행 계획이다.



\### 핵심 진행 원칙

\* \*\*작고 검증 가능한 단위:\*\* DB 스키마/RPC → 기본 조회/출고 → 관리자 등록·입고·수정 → 이력 조회·반응형 Polish 순서로 쌓아 올린다.

\* \*\*정합성 우선:\*\* 입출고(`IN`, `OUT`) 및 재고조정(`ADJUST`)은 반드시 단일 트랜잭션(Postgres RPC)으로 처리한다.

\* \*\*역할 모드 대응:\*\* 일반 직원(`USER`)은 조회 및 간편 출고(`OUT`) 위주로, 비품 관리자(`ADMIN`)는 등록·수정·비활성화·입고(`IN`)·조정(`ADJUST`)까지 다룰 수 있게 구성한다.



\---



\## 2. 단계별 구현 계획 (Phases)



\### Phase 0. 저장소 및 Supabase 프로젝트 준비

\* \*\*목표:\*\* 문서/코드 폴더 구조를 정리하고 Supabase 프로젝트와 환경변수를 연결한다.

\* \*\*주요 작업:\*\*

&#x20; \* `documentations/` 문서 정리 및 `README.md` 기본 안내 작성

&#x20; \* `supabase/` SQL 파일(`001\_create\_tables.sql`, `002\_stock\_transaction\_rpc.sql`, `seed.sql`) 준비

&#x20; \* Frontend(React + TypeScript + Vite + Tailwind) 초기화 및 `.env`에 Supabase URL / Anon Key 설정

\* \*\*완료 기준:\*\* 프론트엔드 개발 서버가 실행되고 Supabase 연결 테스트가 성공한다.



\### Phase 1. DB 스키마 및 원자적 입출고 RPC 구현

\* \*\*목표:\*\* `items`와 `inventory\_logs` 테이블, 인덱스, 제약조건, 입출고 트랜잭션 함수를 구축한다.

\* \*\*주요 작업:\*\*

&#x20; \* `items` 테이블 생성 (`id`, `name`, `category`, `unit`, `current\_stock`, `safety\_stock`, `location`, `description`, `is\_active`, `created\_at`, `updated\_at`, `CHECK` 제약조건)

&#x20; \* `inventory\_logs` 테이블 생성 (`id`, `item\_id`, `type`, `quantity`, `stock\_before`, `stock\_after`, `actor\_name`, `note`, `created\_at`)

&#x20; \* `record\_stock\_transaction` RPC 함수 작성: 활성 품목 확인, `IN`/`OUT`/`ADJUST` 수량 계산 및 재고 부족(`OUT` 시 잔여량 초과) 검증, `items.current\_stock` 갱신, `inventory\_logs` 기록을 단일 트랜잭션으로 처리

&#x20; \* 초기 샘플 데이터(`seed.sql`) 입력 및 SQL Editor에서 정상/부족/품절/초과출고 케이스 테스트

\* \*\*완료 기준:\*\* 잘못된 출고 수량 입력 시 DB 레벨에서 거부되고, 정상 처리 시 재고와 로그가 동시에 반영된다.



\### Phase 2. 대시보드 \& 비품 조회·간편 출고 플로우 (Core MVP 1차)

\* \*\*목표:\*\* 사용자가 첫 화면에서 재고와 부족 품목을 확인하고, 필요한 비품을 찾아 출고 기록을 남길 수 있게 한다.

\* \*\*주요 작업:\*\*

&#x20; \* 재고 상태 판정 유틸(`current\_stock === 0` → `품절`, `<= safety\_stock` → `부족`, `> safety\_stock` → `정상`) 구현

&#x20; \* 메인 대시보드(`/`) 구성: 요약 카드(전체/정상/부족/품절), 부족 재고 알림 목록, 최근 입출고 내역

&#x20; \* 비품 목록(`/items`) 구성: 품목명/보관 위치 검색, 카테고리·상태 필터, 위험도순 정렬(`품절` → `부족` → `정상`)

&#x20; \* 입출고 처리 모달(`StockTransactionModal`)의 `출고(OUT)` 흐름 구현: 수량(기본값 1) 및 사용자명 입력, 재고 초과 입력 차단, 제출 중 버튼 비활성화, `localStorage` 최근 사용자명 저장

&#x20; \* 저장 완료 후 대시보드·목록 상태 즉시 갱신

\* \*\*완료 기준:\*\* 일반 직원이 비품을 찾고 10초 이내에 출고 처리하여 재고 및 상태 뱃지가 즉시 변하는 것을 확인한다.



\### Phase 3. 관리자(ADMIN) 비품 마스터 및 입고·재고조정 플로우 (Core MVP 2차)

\* \*\*목표:\*\* 비품 관리자가 품목을 등록·수정·비활성화하고, 입고와 재고실사 조정을 처리할 수 있게 한다.

\* \*\*주요 작업:\*\*

&#x20; \* 헤더/상태 내 역할 전환(`USER` / `ADMIN`, `localStorage` 유지) 및 권한별 UI 제어

&#x20; \* 비품 등록/수정 모달(`ItemFormModal`) 구현: 신규 등록, 정보 및 최소 재고 수정, 품목 비활성화(`is\_active = false` Soft Delete)

&#x20; \* 비품 상세 모달(`ItemDetailModal`) 구현: 상세 정보 및 해당 품목의 최근 입출고 이력 표시

&#x20; \* `StockTransactionModal`에 `입고(IN)` 및 `재고조정(ADJUST)` 모드 추가(사유/메모 입력 지원)

\* \*\*완료 기준:\*\* 비품 등록·수정·비활성화와 입고·조정이 정상 동작하며, 비활성화된 품목이 활성 목록에서 빠지되 기존 이력은 유지된다.



\### Phase 4. 전체 입출고 이력 화면, 반응형 UI 및 배포

\* \*\*목표:\*\* 이력 조회 화면과 모바일 현장 사용성, 예외 상태를 다듬고 배포한다.

\* \*\*주요 작업:\*\*

&#x20; \* 입출고 이력 화면(`/logs`) 구현: 기간, 거래 유형(`전체`/`입고`/`출고`/`재고조정`), 품목명·처리자 검색 필터 및 이력 테이블

&#x20; \* 반응형 레이아웃 점검: `768px` 미만 모바일 화면에서 카드형 리스트 및 터치 친화적 버튼 제공

&#x20; \* 빈 상태(등록 품목 없음 / 검색 결과 없음) 안내 및 필터 초기화 버튼, 오류 토스트/메시지 정리

&#x20; \* Vercel(또는 Netlify) 배포 및 실사용 시나리오 QA

\* \*\*완료 기준:\*\* PC와 모바일 환경에서 주요 사용자 흐름(Flow A\~D)이 오류 없이 동작하고 운영 가능한 상태로 배포된다.



\---



\## 3. 권장 디렉토리 구조 (최종 통합 뷰)



&#x20;   supply-inventory-dashboard/

&#x20;   ├── documentations/

&#x20;   │   ├── 0\_one\_pager.md

&#x20;   │   ├── 1\_product\_requirements\_document.md

&#x20;   │   ├── 2\_user\_stories.md

&#x20;   │   ├── 3\_user\_flow\_and\_screens.md

&#x20;   │   ├── 4\_tech\_spec.md

&#x20;   │   ├── 4\_1\_frontend\_architecture.md

&#x20;   │   ├── 4\_2\_backend\_architecture.md

&#x20;   │   └── implementation\_plan.md

&#x20;   ├── supabase/

&#x20;   │   ├── migrations/

&#x20;   │   │   ├── 001\_create\_tables.sql

&#x20;   │   │   └── 002\_stock\_transaction\_rpc.sql

&#x20;   │   └── seed.sql

&#x20;   ├── frontend/

&#x20;   │   └── src/

&#x20;   └── README.md



\---



\## 4. 후속 확장 백로그 (MVP 이후)

\* 일반 직원용 비품 지급 요청 및 관리자 승인/반려 기능

\* 사내 계정 연동 및 Supabase Auth / RLS 정책 세분화

\* 부서별/월별 소모 통계 및 부족 재고 알림 자동화

