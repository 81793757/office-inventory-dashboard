\# Office Inventory Dashboard — Frontend Architecture



\- \*\*문서 버전:\*\* v1.1

\- \*\*연관 문서:\*\* `0\_one\_pager.md`, `1\_product\_requirements\_document.md`, `2\_user\_stories.md`, `3\_user\_flow\_and\_screens.md`, `4\_tech\_spec.md`

\- \*\*상태:\*\* Draft



\---



\## 1. 프론트엔드 설계 목표

1\. \*\*단일 앱 내 빠른 화면 전환:\*\* 메인 대시보드(`/`), 비품 목록(`/items`), 입출고 이력(`/logs`) 간 이동과 모달 액션을 지연 없이 제공한다.

2\. \*\*현장 친화적 반응형 UI:\*\* 데스크톱에서는 정보 밀도가 높은 테이블을, 모바일/태블릿(너비 768px 미만)에서는 한 손 조작이 쉬운 카드형 리스트를 제공한다.

3\. \*\*방어적 UX 및 데이터 동기화:\*\* 재고 초과 출고 차단, 요청 중 버튼 비활성화(중복 반영 방지), 최근 처리자명 자동 기억 및 서버 상태 즉시 갱신을 구현한다.



\---



\## 2. 기술 스택 및 디렉토리 구조



\### 2.1 프론트엔드 스택

\* \*\*코어:\*\* React + TypeScript + Vite

\* \*\*스타일링 및 아이콘:\*\* Tailwind CSS + Lucide Icons

\* \*\*서버 상태 및 폼 검증:\*\* TanStack Query + React Hook Form / Zod



\### 2.2 디렉토리 구조

&#x20;   frontend/

&#x20;   ├── src/

&#x20;   │   ├── api/                    # API 클라이언트 및 도메인별 요청 함수

&#x20;   │   │   ├── client.ts

&#x20;   │   │   ├── dashboard.api.ts

&#x20;   │   │   ├── items.api.ts

&#x20;   │   │   └── logs.api.ts

&#x20;   │   ├── components/             # 공용 UI 및 레이아웃 컴포넌트

&#x20;   │   │   ├── layout/             # Header, Sidebar, MobileNav

&#x20;   │   │   └── ui/                 # Badge, Modal, Button, EmptyState, Toast

&#x20;   │   ├── features/               # 도메인 기능별 모듈

&#x20;   │   │   ├── dashboard/          # KpiCards, LowStockAlertList, RecentLogsList

&#x20;   │   │   ├── inventory/          # InventoryTable, InventoryCardList, FilterBar, ItemFormModal, ItemDetailModal

&#x20;   │   │   ├── transactions/       # StockTransactionModal (OUT / IN / ADJUST)

&#x20;   │   │   └── logs/               # TransactionHistoryTable, LogFilterBar

&#x20;   │   ├── hooks/                  # useRole, useRecentActor, useDebounce

&#x20;   │   ├── types/                  # TypeScript 타입 정의 (Item, StockLog, StockStatus 등)

&#x20;   │   ├── utils/                  # getStockStatus, formatDate

&#x20;   │   ├── App.tsx

&#x20;   │   └── main.tsx

&#x20;   └── package.json



\---



\## 3. 화면 및 모달 아키텍처



\### 3.1 페이지 구성

\* \*\*메인 대시보드 (`/`):\*\*

&#x20; \* \*\*KPI 요약 카드:\*\* 전체 비품 수, 정상 재고 수, 재고 부족 수, 품절 수 표시. 부족·품절 카드 클릭 시 해당 상태 필터가 적용된 비품 목록으로 즉시 이동한다.

&#x20; \* \*\*부족 재고 알림 목록:\*\* `품절` 및 `부족` 상태 품목을 우선 노출하며, 보관 위치·현재/최소 재고 확인 및 `\[입고]` 처리 모달로 바로 연결한다.

&#x20; \* \*\*최근 입출고 내역:\*\* 최근 변동 기록 요약 표시 및 전체 이력 화면(`/logs`) 이동 링크를 제공한다.

\* \*\*비품 목록 (`/items`):\*\*

&#x20; \* \*\*검색 및 필터:\*\* 품목명/보관 위치 검색어(300ms 디바운스), 카테고리 필터, 재고 상태 필터(`전체`, `정상`, `부족`, `품절`), 필터 초기화 버튼을 제공한다.

&#x20; \* \*\*반응형 뷰 전환:\*\*

&#x20;   \* 데스크톱(`768px` 이상): `InventoryTable`로 상태 뱃지, 카테고리, 품목명 및 보관 위치, 현재/최소 재고, 최근 수정일, 액션 버튼을 표시한다.

&#x20;   \* 모바일(`768px` 미만): `InventoryCardList`로 전환해 비품실 현장에서 터치하기 쉬운 `\[출고]`, `\[입고]` 버튼을 배치한다.

\* \*\*입출고 이력 (`/logs`):\*\*

&#x20; \* \*\*필터링:\*\* 기간 선택, 거래 유형(`전체`, `입고`, `출고`, `재고조정`), 품목명/처리자 검색을 지원한다.

&#x20; \* \*\*이력 테이블:\*\* 처리 일시, 거래 유형, 품목명, 변동 수량(`+`, `-`), 변동 후 잔여량, 처리자, 메모를 표시한다.



\### 3.2 모달 구성

\* \*\*입출고 처리 모달 (`StockTransactionModal`):\*\* 대상 품목의 출고(`OUT`), 입고(`IN`), 재고조정(`ADJUST`)을 처리한다.

\* \*\*비품 등록/수정 모달 (`ItemFormModal`):\*\* Admin 권한으로 신규 비품 등록, 정보 및 최소 재고 수정, 품목 비활성화(Soft Delete)를 수행한다.

\* \*\*비품 상세 모달 (`ItemDetailModal`):\*\* 특정 비품의 상세 규격, 설명, 해당 품목의 최근 입출고 이력을 확인한다.



\---



\## 4. 상태 관리 및 데이터 동기화 전략



| 상태 유형 | 관리 도구 | 대상 및 동작 방식 |

| :--- | :--- | :--- |

| \*\*서버 상태\*\* | TanStack Query | `\['dashboard']`, `\['items', filters]`, `\['logs', filters]` 쿼리 키로 관리하며, 등록·수정·비활성화·입출고 뮤테이션 성공 시 관련 쿼리를 일괄 무효화(`invalidateQueries`)해 화면을 즉시 갱신한다. |

| \*\*필터/검색 상태\*\* | Local State / URL Params | 검색 키워드(디바운스), 카테고리, 재고 상태 필터, 기간 조건을 관리하며 대시보드 카드 클릭 시 초기 필터 값을 전달한다. |

| \*\*모달 상태\*\* | Local State | 활성 모달 유형(`TRANSACTION`, `ITEM\_FORM`, `ITEM\_DETAIL`)과 선택된 대상 비품(`targetItem`), 기본 거래 유형(`defaultType`)을 관리한다. |

| \*\*사용자 편의 상태\*\* | `localStorage` + Context | 현재 역할 모드(`USER` / `ADMIN`)와 직전 입력한 처리자 이름(`lastActorName`)을 저장해 현장 출고 시 반복 입력 피로를 줄인다. |



\---



\## 5. 핵심 UX 규칙 및 예외 처리 기준



\### 5.1 입출고 모달 방어 로직

\* \*\*역할별 탭 제어:\*\* 일반 직원(`USER`) 모드에서는 `출고(OUT)`만 활성화하고 `입고(IN)` 및 `재고조정(ADJUST)`은 숨김 또는 잠금 처리한다.

\* \*\*수량 및 재고 검증:\*\* 수량은 `1` 이상의 정수만 허용하며, `출고(OUT)` 선택 시 `현재 재고`를 초과하는 수량을 입력하면 인라인 경고 문구를 표시하고 제출 버튼을 비활성화한다.

\* \*\*중복 제출 방지:\*\* API 요청 진행 중(`isPending === true`)에는 확인 버튼을 비활성화해 더블 클릭으로 인한 이중 차감·입고를 차단한다.



\### 5.2 시각적 구분 및 빈 상태(Empty State)

\* \*\*상태 뱃지:\*\* `품절`(위험/빨강), `부족`(경고/주황), `정상`(정상/초록)을 색상과 텍스트 라벨로 함께 표기해 직관적으로 식별할 수 있게 한다.

\* \*\*빈 상태 처리:\*\* 등록된 비품이 없을 때는 `\[첫 비품 등록하기]` 액션을, 검색·필터 조건에 일치하는 결과가 없을 때는 `\[필터 초기화]` 버튼을 노출한다.

\* \*\*오류 피드백:\*\* API 요청 실패나 동시성 충돌로 인한 재고 부족 오류 발생 시 토스트 알림 또는 모달 내 인라인 메시지로 원인을 명확히 안내한다.

