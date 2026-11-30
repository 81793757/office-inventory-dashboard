# Office Inventory Dashboard — Technical Specification (Tech Spec)

- **문서 버전:** v2.0 (Minimal / BaaS)
- **연관 문서:** `0_one_pager.md`, `1_product_requirements_document.md`, `2_user_stories.md`, `3_user_flow_and_screens.md`
- **상태:** Draft

---

## 1. 목적 및 미니멀 설계 방향
본 문서는 **비품실 재고 관리 대시보드(Office Inventory Dashboard)**를 최소한의 인프라와 코드로 빠르게 구축하기 위한 기술 스택, 시스템 구조, 데이터베이스 스키마 및 핵심 로직을 정의한다.

### 미니멀 설계 원칙
1. **별도 백엔드 서버 생략:** 커스텀 API 서버 대신 **Supabase**를 사용해 데이터베이스와 기본 백엔드 기능을 대체한다.
2. **원자적 재고 처리:** 입출고(`IN`, `OUT`) 및 재고조정(`ADJUST`) 시 재고 수량 변경과 이력 저장은 DB 함수(Postgres RPC / 트랜잭션)로 묶어 데이터 꼬임을 방지한다.
3. **빠른 배포 및 유지보수:** 프론트엔드 단일 앱(React + Vite)과 Supabase 프로젝트만으로 MVP를 완성하고 배포한다.

---

## 2. 미니멀 기술 스택

| 영역 | 선택 기술 | 선정 사유 |
| :--- | :--- | :--- |
| **Frontend** | React + TypeScript + Vite | 빠른 세팅과 타입 안정성 확보 |
| **Styling / UI** | Tailwind CSS + Lucide Icons | PC 테이블과 모바일 카드 뷰 등 반응형 UI 신속 구현 |
| **BaaS / DB** | Supabase (PostgreSQL + JS SDK) | 별도 서버 없이 DB, 테이블 관리, 트랜잭션(RPC) 즉시 활용 |
| **Server State** | TanStack Query (선택) 또는 React State | 입출고·등록 후 목록/요약 즉시 갱신 |
| **Hosting** | Vercel (또는 Netlify) + Supabase Cloud | 무료/저비용 호스팅 및 GitHub 연동 자동 배포 |

---

## 3. 미니멀 시스템 아키텍처

[Client: PC / Mobile Browser]
       │  HTTPS (@supabase/supabase-js)
       ▼
[Frontend: React SPA (Vite)]
  ├── Pages: Dashboard(/), Inventory(/items), Logs(/logs)
  └── Modals: TransactionModal, ItemFormModal, ItemDetailModal
       │
       ▼
[Supabase]
  ├── PostgreSQL (items, inventory_logs)
  └── Postgres RPC Function (record_stock_transaction)

---

## 4. 데이터베이스 스키마 (Supabase PostgreSQL)

### 4.1 `items` (비품 마스터)
| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | 비품 고유 식별자 |
| `name` | `TEXT` | `NOT NULL` | 품목명 |
| `category` | `TEXT` | `NOT NULL` | 카테고리 (사무용품, 전산소모품 등) |
| `unit` | `TEXT` | `NOT NULL` | 단위 (개, 박스, 권, 팩 등) |
| `current_stock` | `INTEGER` | `NOT NULL, DEFAULT 0, CHECK (current_stock >= 0)` | 현재 재고 수량 |
| `safety_stock` | `INTEGER` | `NOT NULL, DEFAULT 0, CHECK (safety_stock >= 0)` | 최소 재고(안전재고) 기준 |
| `location` | `TEXT` | `NULL` | 비품실 보관 위치 |
| `description` | `TEXT` | `NULL` | 비품 설명 |
| `is_active` | `BOOLEAN` | `NOT NULL, DEFAULT TRUE` | 활성 여부 (`FALSE` 시 목록에서 숨김) |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT NOW()` | 등록 일시 |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT NOW()` | 최종 수정 일시 |

### 4.2 `inventory_logs` (입출고 이력)
| 컬럼명 | 데이터 타입 | 제약조건 | 설명 |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK, DEFAULT gen_random_uuid()` | 이력 고유 식별자 |
| `item_id` | `UUID` | `FK -> items(id), NOT NULL` | 대상 비품 ID |
| `type` | `TEXT` | `NOT NULL, CHECK (type IN ('IN', 'OUT', 'ADJUST'))` | 거래 유형 |
| `quantity` | `INTEGER` | `NOT NULL, CHECK (quantity > 0)` | 변동 수량 |
| `stock_before` | `INTEGER` | `NOT NULL` | 변동 전 재고 |
| `stock_after` | `INTEGER` | `NOT NULL, CHECK (stock_after >= 0)` | 변동 후 재고 |
| `actor_name` | `TEXT` | `NOT NULL` | 처리자/사용자명 |
| `note` | `TEXT` | `NULL` | 메모/비고 |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL, DEFAULT NOW()` | 처리 일시 |

---

## 5. 핵심 비즈니스 규칙 및 데이터 처리 방식

### 5.1 재고 상태 판정 규칙
* `current_stock === 0` → **품절**
* `0 < current_stock <= safety_stock` → **부족**
* `current_stock > safety_stock` → **정상**

### 5.2 입출고 및 재고조정 처리
* 프론트엔드에서 출고 가능 수량(`current_stock`)을 1차로 검증하고, 중복 클릭 방지를 위해 요청 중 버튼을 비활성화한다.
* 실제 재고 차감/증가와 `inventory_logs` 기록은 단일 트랜잭션으로 처리해 중간 실패로 재고와 로그가 어긋나지 않게 한다.
* `OUT` 시 잔여 수량보다 큰 출고 요청은 거부하며, 단종·미사용 품목은 `is_active = false`로 처리해 기존 이력을 보존한다.

### 5.3 권한 및 확장 메모
* 초기 MVP는 화면의 역할 모드(`USER` / `ADMIN`)와 `localStorage`(최근 처리자명 기억 등)로 가볍게 시작한다.
* 추후 사내 로그인이나 접근 제한이 필요해지면 Supabase Auth 및 Row Level Security(RLS)를 단계적으로 붙일 수 있다.