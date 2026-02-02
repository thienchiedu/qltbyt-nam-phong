# Inventory Management System - Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         INVENTORY MANAGEMENT SYSTEM                      │
│                        (Hệ thống Quản lý Kho vật tư)                    │
└─────────────────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────────────────┐
│                              FRONTEND LAYER                               │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │  /inventory (Main Dashboard)                                     │   │
│  │  ┌─────────────┐ ┌──────────────┐ ┌────────────────┐           │   │
│  │  │ KPI Cards   │ │ Low Stock    │ │ Charts         │           │   │
│  │  │ • Total     │ │ Alerts       │ │ • Top Parts    │           │   │
│  │  │ • Low Stock │ │ • Expiry     │ │ • Consumption  │           │   │
│  │  │ • Value     │ │ • Action Btn │ │ • Trends       │           │   │
│  │  └─────────────┘ └──────────────┘ └────────────────┘           │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                           │
│  ┌────────────────┐  ┌─────────────────┐  ┌──────────────────┐         │
│  │ Parts Catalog  │  │ Stock In/Out    │  │ Stock Levels     │         │
│  │ • List/Grid    │  │ • Create Form   │  │ • By Warehouse   │         │
│  │ • Create/Edit  │  │ • Line Items    │  │ • Real-time      │         │
│  │ • Search       │  │ • Approval      │  │ • Alerts         │         │
│  │ • Barcode      │  │ • History       │  │ • Export         │         │
│  └────────────────┘  └─────────────────┘  └──────────────────┘         │
│                                                                           │
│  ┌────────────────────────────────────────────────────────────────┐     │
│  │ Integration: Repair Requests                                    │     │
│  │ ┌──────────────────┐          ┌─────────────────────┐          │     │
│  │ │ Repair Dialog    │ ──────▶ │ Parts Selection     │          │     │
│  │ │ • Complete       │          │ • Auto Stock-Out    │          │     │
│  │ │ • Parts Used     │          │ • Cost Tracking     │          │     │
│  │ └──────────────────┘          └─────────────────────┘          │     │
│  └────────────────────────────────────────────────────────────────┘     │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ TanStack Query + RPC Client
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                            API GATEWAY LAYER                              │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  /api/rpc/[fn]  (RPC Security Gateway)                                   │
│  ┌─────────────────────────────────────────────────────────────┐         │
│  │ • JWT Validation                                             │         │
│  │ • Function Whitelist Check                                   │         │
│  │ • Sign request with SUPABASE_JWT_SECRET                      │         │
│  │ • Forward to Supabase                                        │         │
│  └─────────────────────────────────────────────────────────────┘         │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
                                    │
                                    │ Signed RPC Call
                                    ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                          SUPABASE (PostgreSQL)                            │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌────────────────────────────────────────────────────────────┐          │
│  │ RPC FUNCTIONS (Business Logic)                             │          │
│  │                                                             │          │
│  │  Parts Management:                                         │          │
│  │  • inventory_part_list()          • inventory_part_create()│          │
│  │  • inventory_part_get()           • inventory_part_update()│          │
│  │  • inventory_part_delete()                                 │          │
│  │                                                             │          │
│  │  Warehouse Management:                                     │          │
│  │  • inventory_warehouse_list()     • inventory_warehouse_*  │          │
│  │                                                             │          │
│  │  Stock Transactions:                                       │          │
│  │  • inventory_stock_in_create()    • inventory_stock_in_*   │          │
│  │  • inventory_stock_out_create()   • inventory_stock_out_*  │          │
│  │  • inventory_stock_in_approve()                            │          │
│  │  • inventory_stock_out_approve()                           │          │
│  │                                                             │          │
│  │  Stock Levels:                                             │          │
│  │  • inventory_stock_levels()       (with low stock alerts)  │          │
│  │  • inventory_transaction_history()                         │          │
│  │                                                             │          │
│  │  Dashboard:                                                │          │
│  │  • inventory_dashboard_kpis()                              │          │
│  │  • inventory_consumption_report()                          │          │
│  │                                                             │          │
│  │  ✅ All functions have:                                    │          │
│  │     - Tenant isolation (don_vi check)                      │          │
│  │     - Role-based permission check                          │          │
│  │     - SECURITY DEFINER with search_path hardening          │          │
│  └────────────────────────────────────────────────────────────┘          │
│                                                                           │
│  ┌────────────────────────────────────────────────────────────┐          │
│  │ DATABASE TABLES (No RLS - RPC only)                        │          │
│  │                                                             │          │
│  │  Master Data:                                              │          │
│  │  ┌──────────────────┐     ┌──────────────────────┐        │          │
│  │  │ kho_vat_tu       │     │ vat_tu_phu_tung      │        │          │
│  │  │ ─────────────    │     │ ───────────────      │        │          │
│  │  │ id               │     │ id                   │        │          │
│  │  │ ma_kho           │     │ ma_vat_tu            │        │          │
│  │  │ ten_kho          │     │ ten_vat_tu           │        │          │
│  │  │ loai_kho         │     │ loai_vat_tu          │        │          │
│  │  │ khoa_phong_id    │     │ don_vi_tinh          │        │          │
│  │  │ don_vi ───────┐  │     │ gia_tham_chieu       │        │          │
│  │  │ active         │  │     │ ton_kho_toi_thieu    │        │          │
│  │  └────────────────┘  │     │ barcode              │        │          │
│  │                      │     │ don_vi ──────────┐   │        │          │
│  │                      │     └──────────────────┘   │        │          │
│  │                      │                            │        │          │
│  │  Transactions:       │      Multi-tenant         │        │          │
│  │  ┌──────────────────┐│     isolation             │        │          │
│  │  │ phieu_nhap_kho   ││◀────────────────────────┘         │          │
│  │  │ ─────────────    ││                                    │          │
│  │  │ id               ││                                    │          │
│  │  │ so_phieu         ││                                    │          │
│  │  │ ngay_nhap        ││                                    │          │
│  │  │ kho_id ──────────┼┘                                    │          │
│  │  │ nha_cung_cap     │                                     │          │
│  │  │ trang_thai       │                                     │          │
│  │  │ tong_gia_tri     │                                     │          │
│  │  │ don_vi           │                                     │          │
│  │  └────────┬─────────┘                                     │          │
│  │           │                                               │          │
│  │           │ 1:N                                           │          │
│  │           ▼                                               │          │
│  │  ┌──────────────────────┐                                │          │
│  │  │ chi_tiet_nhap_kho    │                                │          │
│  │  │ ─────────────────    │                                │          │
│  │  │ id                   │                                │          │
│  │  │ phieu_nhap_id        │                                │          │
│  │  │ vat_tu_id ────────┐  │                                │          │
│  │  │ so_luong          │  │                                │          │
│  │  │ don_gia           │  │                                │          │
│  │  │ thanh_tien        │  │                                │          │
│  │  │ so_lo             │  │                                │          │
│  │  │ han_su_dung       │  │                                │          │
│  │  └───────────────────┘  │                                │          │
│  │                         │                                │          │
│  │                         └──────────┐                     │          │
│  │                                    │                     │          │
│  │  ┌──────────────────┐              │                     │          │
│  │  │ phieu_xuat_kho   │              │                     │          │
│  │  │ ─────────────    │              │                     │          │
│  │  │ id               │              │                     │          │
│  │  │ so_phieu         │              │                     │          │
│  │  │ ngay_xuat        │              │                     │          │
│  │  │ kho_id           │              │                     │          │
│  │  │ loai_xuat        │◀─ Link to   │                     │          │
│  │  │ yeu_cau_sua_chua_id │ repair     │                     │          │
│  │  │ thiet_bi_id      │   requests  │                     │          │
│  │  │ don_vi           │              │                     │          │
│  │  └────────┬─────────┘              │                     │          │
│  │           │                        │                     │          │
│  │           │ 1:N                    │                     │          │
│  │           ▼                        │                     │          │
│  │  ┌──────────────────────┐          │                     │          │
│  │  │ chi_tiet_xuat_kho    │          │                     │          │
│  │  │ ─────────────────    │          │                     │          │
│  │  │ phieu_xuat_id        │          │                     │          │
│  │  │ vat_tu_id ───────────┼──────────┘                     │          │
│  │  │ so_luong             │                                │          │
│  │  │ don_gia              │                                │          │
│  │  └──────────────────────┘                                │          │
│  │                                                           │          │
│  │  Computed:                                               │          │
│  │  ┌────────────────────────────────────────┐             │          │
│  │  │ ton_kho_hien_tai (Materialized View)   │             │          │
│  │  │ ────────────────────────────────       │             │          │
│  │  │ • Aggregates IN/OUT by part & warehouse│             │          │
│  │  │ • Shows current stock levels            │             │          │
│  │  │ • Flags low stock alerts                │             │          │
│  │  │ • Refreshed periodically or on-demand   │             │          │
│  │  └────────────────────────────────────────┘             │          │
│  └────────────────────────────────────────────────────────────┘          │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘


┌───────────────────────────────────────────────────────────────────────────┐
│                          DATA FLOW EXAMPLES                               │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  1. CREATE STOCK-IN (Nhập kho):                                          │
│     User → StockInDialog → mutation.mutate(formData)                     │
│       → callRpc('inventory_stock_in_create', {...})                      │
│       → /api/rpc/inventory_stock_in_create                               │
│       → Validate JWT & whitelist                                         │
│       → Supabase RPC: inventory_stock_in_create()                        │
│           ├─ Check permissions (role, don_vi)                            │
│           ├─ INSERT phieu_nhap_kho                                       │
│           ├─ INSERT chi_tiet_nhap_kho (line items)                       │
│           └─ RETURN success                                              │
│       → Invalidate queries (TanStack)                                    │
│       → Refresh stock levels view                                        │
│                                                                           │
│  2. CREATE STOCK-OUT from Repair Request:                                │
│     Repair Complete → PartsUsageDialog → Select parts                    │
│       → callRpc('inventory_stock_out_create', {                          │
│           p_loai_xuat: 'sua_chua',                                       │
│           p_yeu_cau_sua_chua_id: requestId,                              │
│           p_line_items: [...]                                            │
│         })                                                               │
│       → Creates phieu_xuat_kho linked to repair request                  │
│       → Deducts from stock                                               │
│       → Tracks cost for reporting                                        │
│                                                                           │
│  3. VIEW STOCK LEVELS (with alerts):                                     │
│     User → StockLevelsTable                                              │
│       → useQuery('inventory-stock-levels')                               │
│       → callRpc('inventory_stock_levels', {                              │
│           p_don_vi: currentDonVi,                                        │
│           p_show_low_stock_only: showAlertsOnly                          │
│         })                                                               │
│       → Returns computed stock with alerts                               │
│       → Display with color-coded badges                                  │
│                                                                           │
│  4. DASHBOARD KPIs:                                                      │
│     Dashboard → useInventoryDashboard(donVi)                             │
│       → callRpc('inventory_dashboard_kpis')                              │
│       → Aggregates:                                                      │
│           • Total parts count                                            │
│           • Low stock count                                              │
│           • Total stock value                                            │
│           • Monthly consumption                                          │
│           • Top used parts                                               │
│       → Display in KPI cards and charts                                  │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘


┌───────────────────────────────────────────────────────────────────────────┐
│                       SECURITY & MULTI-TENANCY                            │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Every RPC function enforces:                                            │
│                                                                           │
│  ┌────────────────────────────────────────────────────────┐             │
│  │ 1. Extract JWT claims:                                 │             │
│  │    v_user_role   = jwt.claims.role                     │             │
│  │    v_user_don_vi = jwt.claims.don_vi                   │             │
│  │    v_user_id     = jwt.claims.user_id                  │             │
│  │                                                         │             │
│  │ 2. Permission check:                                   │             │
│  │    IF v_user_role NOT IN allowed_roles THEN            │             │
│  │      RAISE EXCEPTION 'Insufficient permissions'        │             │
│  │                                                         │             │
│  │ 3. Tenant isolation:                                   │             │
│  │    IF v_user_role != 'global' THEN                     │             │
│  │      p_don_vi = v_user_don_vi  -- Force tenant         │             │
│  │                                                         │             │
│  │ 4. Validate resource ownership:                        │             │
│  │    SELECT ... WHERE don_vi = p_don_vi                  │             │
│  │    IF NOT FOUND THEN                                   │             │
│  │      RAISE EXCEPTION 'Access denied'                   │             │
│  └────────────────────────────────────────────────────────┘             │
│                                                                           │
│  Role Permissions:                                                       │
│  ┌────────────┬─────────┬─────────┬─────────┬─────────┐                │
│  │ Role       │ View    │ Create  │ Edit    │ Delete  │                │
│  ├────────────┼─────────┼─────────┼─────────┼─────────┤                │
│  │ global     │ All     │ All     │ All     │ All     │                │
│  │ admin      │ Tenant  │ Tenant  │ Tenant  │ Tenant  │                │
│  │ to_qltb    │ Tenant  │ Yes     │ Yes     │ Limited │                │
│  │ technician │ Tenant  │ Stock-  │ Limited │ No      │                │
│  │            │         │ out only│         │         │                │
│  │ qltb_khoa  │ Dept    │ No      │ No      │ No      │                │
│  │ user       │ Limited │ No      │ No      │ No      │                │
│  └────────────┴─────────┴─────────┴─────────┴─────────┘                │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘


┌───────────────────────────────────────────────────────────────────────────┐
│                    TECHNOLOGY STACK & PATTERNS                            │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  Frontend:                                                                │
│  • Next.js 15 (App Router)                                               │
│  • React 18 with TypeScript (strict mode)                                │
│  • TanStack Query v5 for data fetching                                   │
│  • Context API for component state                                       │
│  • Radix UI + Tailwind CSS                                               │
│  • React Hook Form + Zod validation                                      │
│                                                                           │
│  Backend:                                                                │
│  • Supabase (PostgreSQL)                                                 │
│  • RPC-only architecture (no RLS)                                        │
│  • SECURITY DEFINER functions                                            │
│  • Materialized views for performance                                    │
│                                                                           │
│  Auth:                                                                   │
│  • NextAuth v4 with JWT                                                  │
│  • Custom RPC gateway middleware                                         │
│  • Role-based access control (RBAC)                                      │
│                                                                           │
│  Patterns:                                                               │
│  • Component Context Pattern (like RepairRequests)                       │
│  • Self-contained dialogs                                                │
│  • Optimistic updates with TanStack Query                                │
│  • Error boundaries                                                      │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

## Key Design Decisions

### 1. Multi-tenant Architecture
- **Don_vi (tenant) field** on all tables
- RPC functions enforce tenant isolation
- Global role can access all tenants
- Non-global users limited to their don_vi

### 2. Transaction-based Inventory
- Stock-in/out as immutable transactions
- Current stock computed from transaction history
- Materialized view for performance
- Full audit trail

### 3. Integration with Existing System
- Links to `yeu_cau_sua_chua` (repair requests)
- Links to `thiet_bi` (equipment)
- Consistent with existing patterns
- Reuses authentication and authorization

### 4. Vietnamese Medical Context
- Support for `so_dang_ky` (medical device registration)
- Batch/Lot tracking with expiry dates
- Medical equipment part categories
- VN healthcare regulations compliance

### 5. Performance Considerations
- Indexes on all foreign keys and query fields
- Materialized view for stock levels
- Pagination on all list endpoints
- Query caching with TanStack Query

### 6. Security First
- No direct table access (RPC only)
- JWT-based authentication
- Role-based permissions
- Tenant isolation checks
- Audit trail for all changes

---

**Version:** 1.0  
**Created:** 2026-02-02  
**Format:** ASCII Diagram
