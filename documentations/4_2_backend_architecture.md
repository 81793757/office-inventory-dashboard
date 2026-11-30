# Office Inventory Dashboard — Backend Architecture (Supabase)

- **문서 버전:** v2.0 (Minimal / Supabase)
- **연관 문서:** `0_one_pager.md`, `1_product_requirements_document.md`, `2_user_stories.md`, `3_user_flow_and_screens.md`, `4_tech_spec.md`
- **상태:** Draft

---

## 1. 백엔드(Supabase) 설계 목표
1. **별도 서버 없는 단순 구성:** 커스텀 백엔드 서버 구축 없이 Supabase PostgreSQL과 RPC 함수만으로 MVP 백엔드 역할을 수행한다.
2. **원자적 재고 트랜잭션:** 재고 수량 변경(`items.current_stock`)과 입출고 이력 생성(`inventory_logs`)을 단일 DB 트랜잭션으로 처리해 정합성을 유지한다.
3. **음수 재고 및 이력 훼손 방지:** DB 제약조건(`CHECK`), 트랜잭션 내 검증, 이력 보존 정책으로 데이터 오류를 예방한다.

---

## 2. Supabase 구성 요소 및 SQL 관리 구조

### 2.1 활용 기능
* **Supabase Database (PostgreSQL):** `items`, `inventory_logs` 테이블 및 인덱스 관리
* **Postgres Functions (RPC):** 입출고(`IN`, `OUT`) 및 재고조정(`ADJUST`) 트랜잭션 처리
* **Supabase Dashboard / SQL Editor:** 스키마 마이그레이션, 초기 시드 데이터 입력, 데이터 조회

### 2.2 권장 SQL / 문서 관리 구조
    supabase/
    ├── migrations/
    │   ├── 001_create_tables.sql     # items, inventory_logs 테이블 및 제약조건/인덱스
    │   └── 002_stock_transaction_rpc.sql # 원자적 입출고 처리 RPC 함수
    └── seed.sql                      # 초기 샘플 비품 및 이력 데이터

---

## 3. 핵심 트랜잭션 로직 (Postgres RPC)

입출고(`IN`, `OUT`) 및 재고조정(`ADJUST`)은 클라이언트에서 수량을 각각 계산해 업데이트하지 않고, 단일 DB 함수(`record_stock_transaction`) 내부 트랜잭션으로 처리한다.

1. 대상 비품 행 조회 및 활성 상태(`is_active = true`) 확인 (`FOR UPDATE`로 동시 요청 직렬화)
2. 변동 전 재고(`stock_before`) 기준 유형별 재고 계산
   * `IN`: `stock_after = stock_before + p_quantity` (`p_quantity > 0`)
   * `OUT`: `stock_before >= p_quantity` 확인 후 `stock_after = stock_before - p_quantity` (`p_quantity > 0`, 부족 시 예외 발생)
   * `ADJUST`: 실사 기준 조정 재고 반영 및 변동량 기록
3. `items.current_stock` 및 `updated_at` 갱신
4. `inventory_logs`에 변동 전·후 수량(`stock_before`, `stock_after`), `type`, `quantity`, `actor_name`, `note` 기록 후 커밋

---

## 4. 비품 마스터 및 이력 정책

### 4.1 비품 등록, 수정 및 비활성화
* **신규 등록:** 필수값(`name`, `category`, `unit`, `current_stock`, `safety_stock`) 검증 후 `items`에 삽입; 필요 시 초기 재고 등록 이력을 함께 남긴다.
* **정보 수정:** 품목명, 카테고리, 단위, 최소 재고, 보관 위치, 설명 수정 시 `updated_at`을 갱신한다.
* **비활성화(Soft Delete):** 단종·미사용 품목은 행을 삭제하지 않고 `is_active = false`로 전환해 기존 `inventory_logs` 참조를 유지하고 대시보드·목록 집계에서 제외한다.

### 4.2 이력 불변성 및 인덱스
* **이력 불변(Append-Only):** 생성된 `inventory_logs` 레코드는 수정·삭제하지 않으며, 재고 오차는 `ADJUST` 기록으로 남긴다.
* **인덱스:** `items(is_active, category)`, `inventory_logs(item_id, created_at DESC)`, `inventory_logs(created_at DESC, type)` 인덱스를 두어 필터 및 최신순 조회를 빠르게 한다.

---

## 5. 권한 및 보안 단계적 적용
* **초기 MVP:** 사내 내부망 또는 소규모 팀 기준으로 빠르게 검증할 수 있도록 화면의 역할 모드(`USER` / `ADMIN`)와 `localStorage`를 중심으로 시작한다.
* **후속 고도화:** 외부 노출이 있거나 사용자별 접근 통제가 필요해지면 Supabase Auth와 Row Level Security(RLS) 정책을 단계적으로 적용한다.