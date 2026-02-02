# Tóm tắt: Đề xuất Hệ thống Quản lý Kho vật tư và Phụ tùng

**Tài liệu chi tiết:** `inventory-management-proposal.md`

---

## 📌 Mục tiêu chính

Xây dựng hệ thống quản lý kho vật tư y tế tích hợp với hệ thống QLTBYT hiện tại, cho phép:

1. **Quản lý danh mục vật tư/phụ tùng** - Catalog đầy đủ, có barcode, giá cả
2. **Nhập kho** - Tracking nhà cung cấp, phiếu nhập, giá nhập
3. **Xuất kho** - Liên kết với yêu cầu sửa chữa, theo dõi tiêu hao
4. **Theo dõi tồn kho** - Real-time, cảnh báo tồn kho thấp
5. **Báo cáo chi phí** - Dashboard KPI, báo cáo tiêu hao

---

## 🎯 Điểm nổi bật

### ✅ Học hỏi từ Grashjs/CMMS
- Parts Management system hoàn chỉnh
- Stock In/Out workflow đã được verify
- Integration với Work Orders (tương tự repair requests)
- Dashboard và reporting

### ✅ Điều chỉnh cho QLTBYT Nam Phong
- **Multi-tenant:** Phân quyền chặt chẽ theo `don_vi`
- **Medical context:** Hỗ trợ số đăng ký lưu hành, hạn sử dụng
- **Vietnamese workflows:** Phù hợp quy trình y tế VN
- **Tích hợp sẵn có:** Link với equipment, repair requests

---

## 🗂️ Database Schema (7 tables)

### Core Tables
1. **`kho_vat_tu`** - Danh sách các kho (tổng kho, kho khoa)
2. **`vat_tu_phu_tung`** - Master data vật tư (catalog)
3. **`phieu_nhap_kho`** - Phiếu nhập kho (header)
4. **`chi_tiet_nhap_kho`** - Chi tiết nhập (line items)
5. **`phieu_xuat_kho`** - Phiếu xuất kho (header)
6. **`chi_tiet_xuat_kho`** - Chi tiết xuất (line items)
7. **`ton_kho_hien_tai`** - Materialized view tồn kho

### Key Features
- ✅ Multi-tenant isolation (don_vi)
- ✅ Link với equipment và repair requests
- ✅ Batch/Lot tracking với hạn sử dụng
- ✅ Supplier tracking
- ✅ Cost tracking (đơn giá nhập/xuất)
- ✅ Low stock alerts

---

## 🔧 RPC Functions (Examples)

```sql
-- Danh sách vật tư
inventory_part_list(p_don_vi, p_search, p_page)

-- Tạo phiếu nhập kho
inventory_stock_in_create(p_kho_id, p_nha_cung_cap, p_line_items)

-- Xuất kho cho sửa chữa
inventory_stock_out_create(p_kho_id, p_yeu_cau_sua_chua_id, p_line_items)

-- Xem tồn kho
inventory_stock_levels(p_don_vi, p_show_low_stock_only)

-- Dashboard KPIs
inventory_dashboard_kpis(p_don_vi)
```

Tất cả functions đều có:
- ✅ Tenant isolation check
- ✅ Role-based permission check
- ✅ Security DEFINER with search_path hardening
- ✅ Proper error handling

---

## 💻 Frontend Architecture

### Page Structure
```
/inventory
├── Dashboard (KPIs, alerts, charts)
├── Vật tư/Phụ tùng (Parts catalog CRUD)
├── Kho (Warehouse management)
├── Nhập kho (Stock-in transactions)
├── Xuất kho (Stock-out transactions)
├── Tồn kho (Current stock levels)
└── Báo cáo (Reports & analytics)
```

### Component Pattern
Sử dụng pattern giống RepairRequests:
- Context API for state management
- TanStack Query for data fetching
- Self-contained dialogs
- Radix UI + Tailwind for consistency

### Integration với Repair Requests
Khi hoàn thành sửa chữa → Tự động xuất kho vật tư đã dùng:

```typescript
// Repair completion flow
1. User completes repair request
2. System prompts for parts used
3. Auto-create stock-out linked to repair request
4. Update inventory levels
5. Track cost for reporting
```

---

## 📅 Roadmap (7 Phases)

### Phase 1: Foundation (Tuần 1-2)
- Database schema migration
- Indexes and sequences
- Seed data

### Phase 2: Backend RPC (Tuần 2-3)
- 15+ RPC functions
- Whitelist configuration
- Testing

### Phase 3: Frontend Basic (Tuần 3-4)
- Parts management CRUD
- Warehouse management
- Stock levels view

### Phase 4: Transactions (Tuần 4-5)
- Stock-in workflow
- Stock-out workflow
- Transaction history

### Phase 5: Integration (Tuần 5-6)
- Link với repair requests
- Dashboard KPIs
- Low stock alerts

### Phase 6: Testing (Tuần 6-7)
- Unit tests
- E2E tests
- Performance tuning

### Phase 7: Advanced (Optional - Future)
- Purchase Orders
- Vendor management
- Auto-reorder
- Cost forecasting

**Total timeline:** 6-7 tuần cho MVP (Phase 1-6)

---

## 🎨 UI Examples

### Dashboard
```
┌─────────────────────────────────────────────┐
│  📊 Inventory Dashboard                     │
├─────────────┬─────────────┬─────────────────┤
│ Tổng vật tư │ Cảnh báo    │ Giá trị tồn    │
│    456      │    12 ⚠️    │  2.5 tỷ VNĐ    │
├─────────────┴─────────────┴─────────────────┤
│  📈 Top 10 vật tư tiêu hao tháng này        │
│  1. Bóng đèn nội soi - 45 cái              │
│  2. Pin lithium 3V - 32 viên               │
│  ...                                        │
├─────────────────────────────────────────────┤
│  🔴 Cảnh báo tồn kho thấp                   │
│  • Dung dịch NaCl 0.9% (còn 5/50 chai)     │
│  • Ống thông tiểu (còn 8/30 cái)          │
└─────────────────────────────────────────────┘
```

### Parts Catalog Table
```
┌──────────┬─────────────────┬──────────┬─────────┬──────────┐
│ Mã VT    │ Tên vật tư      │ Tồn kho  │ Tối thiểu│ Trạng thái│
├──────────┼─────────────────┼──────────┼─────────┼──────────┤
│ VT-001   │ Bóng đèn X-quang│    25    │    10   │ ✅ OK    │
│ VT-002   │ Pin Lithium CR2 │     8    │    20   │ ⚠️ Thấp  │
│ VT-003   │ Băng dính y tế  │    150   │    50   │ ✅ OK    │
└──────────┴─────────────────┴──────────┴─────────┴──────────┘
```

### Stock-In Dialog
```
┌─────────────────────────────────────────┐
│  Tạo phiếu nhập kho                     │
├─────────────────────────────────────────┤
│  Kho:          [Kho tổng ▼]            │
│  Nhà CC:       [Công ty ABC]           │
│  Ngày nhập:    [02/02/2026]            │
│                                         │
│  ┌────────────────────────────────────┐│
│  │ Vật tư        │ SL  │ Đơn giá      ││
│  ├───────────────┼─────┼──────────────┤│
│  │ Bóng đèn...   │ 50  │ 150,000      ││
│  │ Pin CR2       │ 100 │  45,000      ││
│  └────────────────────────────────────┘│
│  Tổng: 12,000,000 VNĐ                  │
│                                         │
│  [Hủy]              [Lưu phiếu nhập]  │
└─────────────────────────────────────────┘
```

---

## 👥 Phân quyền

| Role | Quyền hạn |
|------|-----------|
| **global** | Full access inventory toàn hệ thống |
| **admin** | Quản lý inventory trong don_vi |
| **to_qltb** | CRUD vật tư, Nhập/Xuất kho, Báo cáo |
| **technician** | Xem vật tư, Xuất kho (sửa chữa), Xem tồn |
| **qltb_khoa** | Xem vật tư và tồn của khoa mình |
| **user** | Read-only |

---

## 📊 Use Cases

### 1️⃣ Nhập kho vật tư mới
1. Nhân viên QLTB vào Inventory → Nhập kho
2. Chọn kho, nhập thông tin NCC
3. Thêm các dòng vật tư với số lượng, giá
4. Lưu → Tự động cập nhật tồn kho

### 2️⃣ Xuất kho cho sửa chữa
1. Kỹ thuật viên xử lý repair request
2. Click "Xuất vật tư" trong repair dialog
3. Chọn vật tư cần dùng, nhập số lượng
4. Xác nhận → Tạo phiếu xuất tự động
5. Link với repair request, giảm tồn kho

### 3️⃣ Cảnh báo tồn kho thấp
1. Dashboard hiển thị số vật tư sắp hết
2. Email/notification tự động
3. Manager xem chi tiết và quyết định đặt hàng

### 4️⃣ Báo cáo tiêu hao tháng
1. Vào Báo cáo, chọn tháng
2. Xem Top 10 vật tư tiêu hao
3. So sánh với tháng trước
4. Export Excel báo cáo lãnh đạo

---

## ⚖️ So sánh với Grashjs/CMMS

| Feature | CMMS | QLTBYT Nam Phong | Note |
|---------|------|------------------|------|
| Parts Catalog | ✅ | ✅ | Adapted for medical |
| Multi-location | ✅ | ✅ | Multi-tenant built-in |
| Stock In/Out | ✅ | ✅ | VN workflow |
| Work Order Link | ✅ | ✅ | Repair requests |
| Purchase Orders | ✅ | 🔄 Phase 7 | Future |
| Vendor Mgmt | ✅ | 🔄 Phase 7 | Future |
| Barcode | ✅ | ✅ | Planned |
| Mobile App | ✅ Native | ❌ PWA | Different approach |
| Batch Tracking | ⚠️ Limited | ✅ | With expiry dates |

**Key difference:** QLTBYT is multi-tenant from day 1, medical-focused, Vietnamese regulations

---

## 🚦 Success Metrics

Sau 3 tháng triển khai:
- ✅ 100% vật tư được catalog trong hệ thống
- ✅ 90% phiếu xuất link với repair requests
- ✅ Giảm 50% thời gian tìm kiếm (vs Excel)
- ✅ 0 thiếu hụt vật tư quan trọng (thanks alerts)
- ✅ Báo cáo chi phí chính xác 100%

---

## 🎯 Bước tiếp theo

### Ngay lập tức:
1. **Review** đề xuất chi tiết trong `inventory-management-proposal.md`
2. **Feedback** từ stakeholders (Trưởng QLTB, Admin, Kỹ thuật viên)
3. **Refinement** dựa trên feedback
4. **Approval** để bắt đầu Phase 1

### Nếu được phê duyệt:
1. ✅ **Phase 1 Start:** Tạo database migration (2 tuần)
2. ✅ **Phase 2-3:** Backend + Frontend basic (3-4 tuần)
3. ✅ **Phase 4-6:** Complete MVP (6-7 tuần total)

### Sau MVP:
- Đào tạo users
- Rollout từng khoa/phòng
- Thu thập feedback
- Phase 7 (advanced features) nếu cần

---

## 📝 Tài liệu

- **Chi tiết đầy đủ:** `openspec/specs/inventory-management-proposal.md`
- **Database ERD:** (sẽ tạo sau khi approve)
- **API Documentation:** (sẽ tạo trong Phase 2)
- **User Manual:** (sẽ tạo trong Phase 6)

---

**Questions?** Đọc proposal chi tiết hoặc hỏi AI agent để clarify!

**Version:** 1.0 DRAFT  
**Date:** 2026-02-02
