# Đề xuất: Hệ thống Quản lý Kho vật tư và Phụ tùng

**Ngày tạo:** 2026-02-02  
**Tác giả:** AI Agent  
**Trạng thái:** DRAFT - Đang nghiên cứu  
**Tham khảo:** [Grashjs/CMMS](https://github.com/Grashjs/cmms)

---

## 1. Tổng quan

### 1.1 Mục tiêu
Xây dựng hệ thống quản lý kho vật tư và phụ tùng y tế tích hợp với hệ thống quản lý thiết bị hiện tại, cho phép:

- **Quản lý kho:** Theo dõi nhiều kho vật tư (tổng, khoa/phòng)
- **Quản lý vật tư/phụ tùng:** Danh mục vật tư, quy cách, đơn vị tính, giá cả
- **Nhập kho:** Theo dõi nhà cung cấp, phiếu nhập, giá nhập
- **Xuất kho:** Liên kết với yêu cầu sửa chữa, theo dõi người nhận
- **Tồn kho:** Cảnh báo tồn kho tối thiểu, báo cáo tồn kho
- **Multi-tenant:** Phân quyền theo đơn vị (don_vi)

### 1.2 Lợi ích
✅ **Tích hợp chặt chẽ:** Liên kết vật tư với yêu cầu sửa chữa  
✅ **Kiểm soát chi phí:** Theo dõi giá nhập, giá xuất, tồn kho  
✅ **Ngăn ngừa thiếu hụt:** Cảnh báo tồn kho thấp  
✅ **Audit trail:** Lịch sử nhập/xuất đầy đủ  
✅ **Báo cáo:** Dashboard KPI, báo cáo tiêu hao  

---

## 2. Phân tích tham khảo từ Grashjs/CMMS

### 2.1 Các tính năng chính của CMMS Inventory
Từ repository [Grashjs/CMMS](https://github.com/Grashjs/cmms), hệ thống inventory bao gồm:

#### Parts Management (Quản lý phụ tùng)
- **Part Master Data:** Catalog các loại phụ tùng
  - Name, description, category
  - Cost tracking (unit cost)
  - Barcode/SKU
  - Quantity on hand (số lượng hiện có)
  - Minimum quantity (cảnh báo)
  - Images and files
  
#### Inventory Tracking
- **Stock Levels:** Theo dõi số lượng tại từng location
- **Stock In/Out:** Nhập/xuất với audit trail
- **Purchase Orders:** Tích hợp đơn đặt hàng (advanced feature)
- **Vendor Management:** Quản lý nhà cung cấp

#### Integration with Work Orders
- **Parts on Work Orders:** Liên kết phụ tùng với work order
- **Cost Calculation:** Tính toán chi phí sửa chữa (labor + parts)
- **Stock Deduction:** Tự động trừ tồn kho khi hoàn thành work order

### 2.2 Data Model từ CMMS (Conceptual)
```
Part {
  id, name, description, category
  cost, quantity, minQuantity
  barcode, location, image
}

PartConsumption {
  id, part_id, work_order_id
  quantity, cost, date
}

PurchaseOrder {
  id, vendor_id, status
  parts[], totalCost, dueDate
}
```

---

## 3. Thiết kế cho hệ thống QLTBYT Nam Phong

### 3.1 Database Schema

#### 3.1.1 Bảng `kho_vat_tu` (Kho lưu trữ)
```sql
CREATE TABLE kho_vat_tu (
  id BIGSERIAL PRIMARY KEY,
  ma_kho TEXT UNIQUE NOT NULL,
  ten_kho TEXT NOT NULL,
  loai_kho TEXT, -- 'tong_kho', 'kho_khoa', 'kho_phong'
  khoa_phong_id BIGINT REFERENCES khoa_phong(id),
  don_vi BIGINT NOT NULL REFERENCES don_vi(id),
  nguoi_quan_ly TEXT, -- tên người quản lý kho
  ghi_chu TEXT,
  active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_kho_vat_tu_don_vi ON kho_vat_tu(don_vi);
CREATE INDEX idx_kho_vat_tu_khoa_phong ON kho_vat_tu(khoa_phong_id);
```

#### 3.1.2 Bảng `vat_tu_phu_tung` (Master data vật tư)
```sql
CREATE TABLE vat_tu_phu_tung (
  id BIGSERIAL PRIMARY KEY,
  ma_vat_tu TEXT UNIQUE NOT NULL,
  ten_vat_tu TEXT NOT NULL,
  loai_vat_tu TEXT, -- 'phu_tung', 'vat_tu_tieu_hao', 'hoa_chat', etc.
  nhom_vat_tu TEXT, -- category
  quy_cach TEXT, -- specification
  don_vi_tinh TEXT, -- unit: cái, bộ, lít, kg
  hang_san_xuat TEXT,
  noi_san_xuat TEXT,
  so_dang_ky TEXT, -- số đăng ký lưu hành (cho thiết bị y tế)
  
  -- Pricing
  gia_tham_chieu NUMERIC(15,2), -- reference price
  
  -- Inventory thresholds
  ton_kho_toi_thieu INTEGER DEFAULT 0, -- minimum stock alert
  ton_kho_toi_da INTEGER, -- maximum stock
  
  -- Equipment linkage (optional)
  ap_dung_cho_thiet_bi_ids INTEGER[], -- equipment IDs this part is for
  
  -- Metadata
  mo_ta TEXT,
  ghi_chu TEXT,
  barcode TEXT UNIQUE,
  image_url TEXT,
  don_vi BIGINT NOT NULL REFERENCES don_vi(id),
  active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_vat_tu_don_vi ON vat_tu_phu_tung(don_vi);
CREATE INDEX idx_vat_tu_loai ON vat_tu_phu_tung(loai_vat_tu);
CREATE INDEX idx_vat_tu_barcode ON vat_tu_phu_tung(barcode) WHERE barcode IS NOT NULL;
```

#### 3.1.3 Bảng `phieu_nhap_kho` (Stock-in transactions)
```sql
CREATE TABLE phieu_nhap_kho (
  id BIGSERIAL PRIMARY KEY,
  so_phieu TEXT UNIQUE NOT NULL,
  ngay_nhap TIMESTAMPTZ NOT NULL DEFAULT now(),
  kho_id BIGINT NOT NULL REFERENCES kho_vat_tu(id),
  
  -- Supplier info
  nha_cung_cap TEXT,
  so_hoa_don TEXT,
  ngay_hoa_don DATE,
  
  -- Staff
  nguoi_nhap_id BIGINT REFERENCES nhan_vien(id),
  nguoi_duyet_id BIGINT REFERENCES nhan_vien(id),
  
  -- Status
  trang_thai TEXT DEFAULT 'draft', -- draft, approved, completed
  
  -- Financial
  tong_gia_tri NUMERIC(15,2),
  
  ghi_chu TEXT,
  don_vi BIGINT NOT NULL REFERENCES don_vi(id),
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_phieu_nhap_kho_don_vi ON phieu_nhap_kho(don_vi);
CREATE INDEX idx_phieu_nhap_kho_ngay ON phieu_nhap_kho(ngay_nhap);
CREATE INDEX idx_phieu_nhap_kho_trang_thai ON phieu_nhap_kho(trang_thai);
```

#### 3.1.4 Bảng `chi_tiet_nhap_kho` (Stock-in line items)
```sql
CREATE TABLE chi_tiet_nhap_kho (
  id BIGSERIAL PRIMARY KEY,
  phieu_nhap_id BIGINT NOT NULL REFERENCES phieu_nhap_kho(id) ON DELETE CASCADE,
  vat_tu_id BIGINT NOT NULL REFERENCES vat_tu_phu_tung(id),
  
  so_luong INTEGER NOT NULL CHECK (so_luong > 0),
  don_gia NUMERIC(15,2) NOT NULL,
  thanh_tien NUMERIC(15,2) GENERATED ALWAYS AS (so_luong * don_gia) STORED,
  
  -- Batch/Lot tracking
  so_lo TEXT,
  han_su_dung DATE,
  
  ghi_chu TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_chi_tiet_nhap_phieu ON chi_tiet_nhap_kho(phieu_nhap_id);
CREATE INDEX idx_chi_tiet_nhap_vat_tu ON chi_tiet_nhap_kho(vat_tu_id);
```

#### 3.1.5 Bảng `phieu_xuat_kho` (Stock-out transactions)
```sql
CREATE TABLE phieu_xuat_kho (
  id BIGSERIAL PRIMARY KEY,
  so_phieu TEXT UNIQUE NOT NULL,
  ngay_xuat TIMESTAMPTZ NOT NULL DEFAULT now(),
  kho_id BIGINT NOT NULL REFERENCES kho_vat_tu(id),
  
  -- Purpose
  loai_xuat TEXT NOT NULL, -- 'sua_chua', 'bao_tri', 'thay_the', 'khac'
  yeu_cau_sua_chua_id BIGINT REFERENCES yeu_cau_sua_chua(id), -- link to repair request
  thiet_bi_id BIGINT REFERENCES thiet_bi(id), -- direct equipment link
  
  -- Recipient
  nguoi_nhan_id BIGINT REFERENCES nhan_vien(id),
  khoa_phong_nhan TEXT,
  
  -- Staff
  nguoi_xuat_id BIGINT REFERENCES nhan_vien(id),
  nguoi_duyet_id BIGINT REFERENCES nhan_vien(id),
  
  -- Status
  trang_thai TEXT DEFAULT 'draft', -- draft, approved, completed
  
  -- Financial
  tong_gia_tri NUMERIC(15,2),
  
  ghi_chu TEXT,
  don_vi BIGINT NOT NULL REFERENCES don_vi(id),
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_phieu_xuat_kho_don_vi ON phieu_xuat_kho(don_vi);
CREATE INDEX idx_phieu_xuat_kho_ngay ON phieu_xuat_kho(ngay_xuat);
CREATE INDEX idx_phieu_xuat_kho_loai ON phieu_xuat_kho(loai_xuat);
CREATE INDEX idx_phieu_xuat_yeu_cau ON phieu_xuat_kho(yeu_cau_sua_chua_id) WHERE yeu_cau_sua_chua_id IS NOT NULL;
```

#### 3.1.6 Bảng `chi_tiet_xuat_kho` (Stock-out line items)
```sql
CREATE TABLE chi_tiet_xuat_kho (
  id BIGSERIAL PRIMARY KEY,
  phieu_xuat_id BIGINT NOT NULL REFERENCES phieu_xuat_kho(id) ON DELETE CASCADE,
  vat_tu_id BIGINT NOT NULL REFERENCES vat_tu_phu_tung(id),
  
  so_luong INTEGER NOT NULL CHECK (so_luong > 0),
  don_gia NUMERIC(15,2) NOT NULL,
  thanh_tien NUMERIC(15,2) GENERATED ALWAYS AS (so_luong * don_gia) STORED,
  
  -- Batch/Lot tracking
  so_lo TEXT,
  
  ghi_chu TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_chi_tiet_xuat_phieu ON chi_tiet_xuat_kho(phieu_xuat_id);
CREATE INDEX idx_chi_tiet_xuat_vat_tu ON chi_tiet_xuat_kho(vat_tu_id);
```

#### 3.1.7 View `ton_kho_hien_tai` (Current inventory levels)
```sql
CREATE MATERIALIZED VIEW ton_kho_hien_tai AS
SELECT 
  vt.id AS vat_tu_id,
  vt.ma_vat_tu,
  vt.ten_vat_tu,
  vt.don_vi_tinh,
  k.id AS kho_id,
  k.ten_kho,
  vt.don_vi,
  
  -- Stock in total
  COALESCE(SUM(ctn.so_luong), 0) AS tong_nhap,
  
  -- Stock out total
  COALESCE(
    (SELECT SUM(ctx.so_luong) 
     FROM chi_tiet_xuat_kho ctx
     JOIN phieu_xuat_kho px ON ctx.phieu_xuat_id = px.id
     WHERE ctx.vat_tu_id = vt.id 
       AND px.kho_id = k.id
       AND px.trang_thai = 'completed'),
    0
  ) AS tong_xuat,
  
  -- Current balance
  COALESCE(SUM(ctn.so_luong), 0) - COALESCE(
    (SELECT SUM(ctx.so_luong) 
     FROM chi_tiet_xuat_kho ctx
     JOIN phieu_xuat_kho px ON ctx.phieu_xuat_id = px.id
     WHERE ctx.vat_tu_id = vt.id 
       AND px.kho_id = k.id
       AND px.trang_thai = 'completed'),
    0
  ) AS ton_kho,
  
  vt.ton_kho_toi_thieu,
  
  -- Alert status
  CASE 
    WHEN (COALESCE(SUM(ctn.so_luong), 0) - COALESCE(
      (SELECT SUM(ctx.so_luong) 
       FROM chi_tiet_xuat_kho ctx
       JOIN phieu_xuat_kho px ON ctx.phieu_xuat_id = px.id
       WHERE ctx.vat_tu_id = vt.id 
         AND px.kho_id = k.id
         AND px.trang_thai = 'completed'),
      0
    )) <= vt.ton_kho_toi_thieu THEN 'low_stock'
    ELSE 'ok'
  END AS trang_thai_ton
  
FROM vat_tu_phu_tung vt
CROSS JOIN kho_vat_tu k
LEFT JOIN chi_tiet_nhap_kho ctn ON ctn.vat_tu_id = vt.id
LEFT JOIN phieu_nhap_kho pn ON ctn.phieu_nhap_id = pn.id AND pn.kho_id = k.id AND pn.trang_thai = 'completed'
WHERE vt.active = TRUE AND k.active = TRUE
  AND vt.don_vi = k.don_vi
GROUP BY vt.id, vt.ma_vat_tu, vt.ten_vat_tu, vt.don_vi_tinh, 
         k.id, k.ten_kho, vt.don_vi, vt.ton_kho_toi_thieu;

CREATE INDEX idx_ton_kho_vat_tu ON ton_kho_hien_tai(vat_tu_id);
CREATE INDEX idx_ton_kho_kho ON ton_kho_hien_tai(kho_id);
CREATE INDEX idx_ton_kho_don_vi ON ton_kho_hien_tai(don_vi);
CREATE INDEX idx_ton_kho_trang_thai ON ton_kho_hien_tai(trang_thai_ton);
```

### 3.2 RPC Functions (Ví dụ chính)

#### 3.2.1 `inventory_part_list` - Danh sách vật tư
```sql
CREATE OR REPLACE FUNCTION inventory_part_list(
  p_don_vi BIGINT DEFAULT NULL,
  p_loai_vat_tu TEXT DEFAULT NULL,
  p_search TEXT DEFAULT NULL,
  p_page INTEGER DEFAULT 0,
  p_page_size INTEGER DEFAULT 50
)
RETURNS TABLE (
  id BIGINT,
  ma_vat_tu TEXT,
  ten_vat_tu TEXT,
  loai_vat_tu TEXT,
  don_vi_tinh TEXT,
  ton_kho_toi_thieu INTEGER,
  gia_tham_chieu NUMERIC,
  active BOOLEAN
)
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = public
AS $$
DECLARE
  v_user_role TEXT;
  v_user_don_vi BIGINT;
BEGIN
  -- Get user context from JWT
  v_user_role := current_setting('request.jwt.claims', true)::json->>'role';
  v_user_don_vi := (current_setting('request.jwt.claims', true)::json->>'don_vi')::BIGINT;
  
  -- Tenant isolation
  IF v_user_role != 'global' THEN
    p_don_vi := v_user_don_vi;
  END IF;
  
  -- Validate permissions
  IF v_user_role NOT IN ('global', 'admin', 'to_qltb', 'technician') THEN
    RAISE EXCEPTION 'Insufficient permissions';
  END IF;
  
  RETURN QUERY
  SELECT 
    vt.id,
    vt.ma_vat_tu,
    vt.ten_vat_tu,
    vt.loai_vat_tu,
    vt.don_vi_tinh,
    vt.ton_kho_toi_thieu,
    vt.gia_tham_chieu,
    vt.active
  FROM vat_tu_phu_tung vt
  WHERE vt.don_vi = COALESCE(p_don_vi, vt.don_vi)
    AND (p_loai_vat_tu IS NULL OR vt.loai_vat_tu = p_loai_vat_tu)
    AND (p_search IS NULL OR 
         vt.ten_vat_tu ILIKE '%' || p_search || '%' OR
         vt.ma_vat_tu ILIKE '%' || p_search || '%')
    AND vt.active = TRUE
  ORDER BY vt.ten_vat_tu
  LIMIT p_page_size
  OFFSET p_page * p_page_size;
END;
$$;

GRANT EXECUTE ON FUNCTION inventory_part_list TO authenticated;
```

#### 3.2.2 `inventory_stock_in_create` - Tạo phiếu nhập kho
```sql
CREATE OR REPLACE FUNCTION inventory_stock_in_create(
  p_kho_id BIGINT,
  p_nha_cung_cap TEXT,
  p_ngay_nhap TIMESTAMPTZ,
  p_line_items JSONB, -- [{vat_tu_id, so_luong, don_gia, so_lo, han_su_dung}, ...]
  p_ghi_chu TEXT DEFAULT NULL
)
RETURNS TABLE (
  phieu_id BIGINT,
  so_phieu TEXT,
  message TEXT
)
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = public
AS $$
DECLARE
  v_user_role TEXT;
  v_user_don_vi BIGINT;
  v_user_id BIGINT;
  v_kho_don_vi BIGINT;
  v_so_phieu TEXT;
  v_phieu_id BIGINT;
  v_line_item JSONB;
  v_tong_gia_tri NUMERIC := 0;
BEGIN
  -- Get user context
  v_user_role := current_setting('request.jwt.claims', true)::json->>'role';
  v_user_don_vi := (current_setting('request.jwt.claims', true)::json->>'don_vi')::BIGINT;
  v_user_id := (current_setting('request.jwt.claims', true)::json->>'user_id')::BIGINT;
  
  -- Validate permissions
  IF v_user_role NOT IN ('global', 'admin', 'to_qltb') THEN
    RAISE EXCEPTION 'Insufficient permissions to create stock-in';
  END IF;
  
  -- Validate warehouse tenant
  SELECT k.don_vi INTO v_kho_don_vi
  FROM kho_vat_tu k
  WHERE k.id = p_kho_id;
  
  IF v_kho_don_vi IS NULL THEN
    RAISE EXCEPTION 'Warehouse not found';
  END IF;
  
  IF v_user_role != 'global' AND v_kho_don_vi != v_user_don_vi THEN
    RAISE EXCEPTION 'Access denied to warehouse';
  END IF;
  
  -- Generate receipt number
  v_so_phieu := 'NK-' || TO_CHAR(now(), 'YYYYMMDD') || '-' || LPAD(nextval('seq_phieu_nhap')::TEXT, 4, '0');
  
  -- Create receipt header
  INSERT INTO phieu_nhap_kho (
    so_phieu, ngay_nhap, kho_id, nha_cung_cap, 
    nguoi_nhap_id, trang_thai, ghi_chu, don_vi
  )
  VALUES (
    v_so_phieu, p_ngay_nhap, p_kho_id, p_nha_cung_cap,
    v_user_id, 'draft', p_ghi_chu, v_kho_don_vi
  )
  RETURNING id INTO v_phieu_id;
  
  -- Create line items
  FOR v_line_item IN SELECT * FROM jsonb_array_elements(p_line_items)
  LOOP
    INSERT INTO chi_tiet_nhap_kho (
      phieu_nhap_id, vat_tu_id, so_luong, don_gia, so_lo, han_su_dung
    )
    VALUES (
      v_phieu_id,
      (v_line_item->>'vat_tu_id')::BIGINT,
      (v_line_item->>'so_luong')::INTEGER,
      (v_line_item->>'don_gia')::NUMERIC,
      v_line_item->>'so_lo',
      (v_line_item->>'han_su_dung')::DATE
    );
    
    v_tong_gia_tri := v_tong_gia_tri + 
      ((v_line_item->>'so_luong')::INTEGER * (v_line_item->>'don_gia')::NUMERIC);
  END LOOP;
  
  -- Update total value
  UPDATE phieu_nhap_kho
  SET tong_gia_tri = v_tong_gia_tri
  WHERE id = v_phieu_id;
  
  RETURN QUERY
  SELECT v_phieu_id, v_so_phieu, 'Stock-in receipt created successfully'::TEXT;
END;
$$;

GRANT EXECUTE ON FUNCTION inventory_stock_in_create TO authenticated;
```

#### 3.2.3 `inventory_stock_levels` - Xem tồn kho
```sql
CREATE OR REPLACE FUNCTION inventory_stock_levels(
  p_don_vi BIGINT DEFAULT NULL,
  p_kho_id BIGINT DEFAULT NULL,
  p_show_low_stock_only BOOLEAN DEFAULT FALSE
)
RETURNS TABLE (
  vat_tu_id BIGINT,
  ma_vat_tu TEXT,
  ten_vat_tu TEXT,
  kho_id BIGINT,
  ten_kho TEXT,
  ton_kho INTEGER,
  ton_kho_toi_thieu INTEGER,
  trang_thai_ton TEXT
)
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = public
AS $$
DECLARE
  v_user_role TEXT;
  v_user_don_vi BIGINT;
BEGIN
  -- Get user context
  v_user_role := current_setting('request.jwt.claims', true)::json->>'role';
  v_user_don_vi := (current_setting('request.jwt.claims', true)::json->>'don_vi')::BIGINT;
  
  -- Tenant isolation
  IF v_user_role != 'global' THEN
    p_don_vi := v_user_don_vi;
  END IF;
  
  -- Refresh materialized view if stale
  REFRESH MATERIALIZED VIEW CONCURRENTLY ton_kho_hien_tai;
  
  RETURN QUERY
  SELECT 
    tk.vat_tu_id,
    tk.ma_vat_tu,
    tk.ten_vat_tu,
    tk.kho_id,
    tk.ten_kho,
    tk.ton_kho::INTEGER,
    tk.ton_kho_toi_thieu,
    tk.trang_thai_ton
  FROM ton_kho_hien_tai tk
  WHERE tk.don_vi = COALESCE(p_don_vi, tk.don_vi)
    AND (p_kho_id IS NULL OR tk.kho_id = p_kho_id)
    AND (NOT p_show_low_stock_only OR tk.trang_thai_ton = 'low_stock')
  ORDER BY 
    CASE WHEN tk.trang_thai_ton = 'low_stock' THEN 0 ELSE 1 END,
    tk.ten_vat_tu;
END;
$$;

GRANT EXECUTE ON FUNCTION inventory_stock_levels TO authenticated;
```

### 3.3 Frontend Architecture

#### 3.3.1 File Structure
```
src/app/(app)/inventory/
├── page.tsx                          # Main inventory dashboard
├── _components/
│   ├── InventoryContext.tsx          # State management
│   ├── InventoryPageClient.tsx       # Container component
│   ├── InventoryDashboard.tsx        # KPI dashboard
│   ├── PartsTable.tsx                # Parts catalog table
│   ├── PartsCreateDialog.tsx         # Create/Edit part dialog
│   ├── StockInTable.tsx              # Stock-in history
│   ├── StockInDialog.tsx             # Create stock-in
│   ├── StockOutTable.tsx             # Stock-out history
│   ├── StockOutDialog.tsx            # Create stock-out
│   ├── StockLevelsTable.tsx          # Current inventory levels
│   └── WarehouseSelect.tsx           # Warehouse selector
├── _hooks/
│   └── useInventoryContext.ts        # Context consumer hook
└── types.ts                          # TypeScript interfaces

src/components/inventory/             # Shared inventory components
├── PartCard.tsx
├── StockAlert.tsx
└── InventoryChart.tsx
```

#### 3.3.2 Tích hợp với Repair Requests
Trong repair request workflow, thêm:

```typescript
// src/app/(app)/repair-requests/_components/RepairRequestPartsDialog.tsx

interface PartUsage {
  vat_tu_id: number;
  ten_vat_tu: string;
  so_luong: number;
  don_gia: number;
  ghi_chu?: string;
}

// When completing repair, create stock-out automatically
const handleCompleteRepair = async (requestId: number, parts: PartUsage[]) => {
  // 1. Update repair request status
  await callRpc({ 
    fn: 'repair_request_update_status', 
    args: { p_id: requestId, p_status: 'completed' } 
  });
  
  // 2. Create stock-out for parts used
  if (parts.length > 0) {
    await callRpc({
      fn: 'inventory_stock_out_create',
      args: {
        p_kho_id: selectedWarehouse,
        p_loai_xuat: 'sua_chua',
        p_yeu_cau_sua_chua_id: requestId,
        p_line_items: parts.map(p => ({
          vat_tu_id: p.vat_tu_id,
          so_luong: p.so_luong,
          don_gia: p.don_gia
        }))
      }
    });
  }
};
```

#### 3.3.3 Dashboard KPIs
```typescript
// src/app/(app)/inventory/_components/InventoryDashboard.tsx

interface InventoryKPI {
  totalParts: number;
  lowStockCount: number;
  totalStockValue: number;
  monthlyConsumption: number;
  topUsedParts: { name: string; quantity: number }[];
}

const InventoryDashboard = () => {
  const { data: kpis } = useQuery({
    queryKey: ['inventory-kpis', donVi],
    queryFn: () => callRpc({ fn: 'inventory_dashboard_kpis', args: { p_don_vi: donVi } })
  });
  
  return (
    <div className="grid grid-cols-4 gap-4">
      <Card>
        <CardHeader>Tổng số vật tư</CardHeader>
        <CardContent>{kpis?.totalParts}</CardContent>
      </Card>
      <Card>
        <CardHeader>Cảnh báo tồn kho thấp</CardHeader>
        <CardContent className="text-red-600">{kpis?.lowStockCount}</CardContent>
      </Card>
      <Card>
        <CardHeader>Giá trị tồn kho</CardHeader>
        <CardContent>{formatCurrency(kpis?.totalStockValue)}</CardContent>
      </Card>
      <Card>
        <CardHeader>Tiêu hao tháng này</CardHeader>
        <CardContent>{kpis?.monthlyConsumption} items</CardContent>
      </Card>
    </div>
  );
};
```

### 3.4 Phân quyền (RBAC)

| Role | Quyền hạn |
|------|-----------|
| **global** | Full access toàn bộ hệ thống inventory |
| **admin** | Quản lý inventory trong don_vi của mình |
| **to_qltb** | Tạo/Sửa/Xóa vật tư, Nhập/Xuất kho, Xem báo cáo |
| **technician** | Xem danh sách vật tư, Xuất kho (cho sửa chữa), Xem tồn kho |
| **qltb_khoa** | Xem vật tư và tồn kho của khoa/phòng mình |
| **user** | Chỉ xem (read-only) |

---

## 4. Roadmap triển khai

### Phase 1: Foundation (Tuần 1-2)
- [ ] Tạo database schema (7 tables + materialized view)
- [ ] Tạo sequences và indexes
- [ ] Migration script với rollback procedures
- [ ] Seed data mẫu cho testing

### Phase 2: Backend RPC Functions (Tuần 2-3)
- [ ] `inventory_warehouse_*` (CRUD warehouses)
- [ ] `inventory_part_*` (CRUD parts catalog)
- [ ] `inventory_stock_in_*` (Stock-in operations)
- [ ] `inventory_stock_out_*` (Stock-out operations)
- [ ] `inventory_stock_levels` (Query stock levels)
- [ ] `inventory_dashboard_kpis` (Dashboard metrics)
- [ ] Add to ALLOWED_FUNCTIONS whitelist
- [ ] Test RPC functions với Postman/curl

### Phase 3: Frontend - Basic CRUD (Tuần 3-4)
- [ ] Setup routes `/inventory`
- [ ] InventoryContext với TanStack Query
- [ ] Parts Management page (list, create, edit, delete)
- [ ] Warehouse Management page
- [ ] Stock Levels view (với cảnh báo low stock)
- [ ] TypeScript interfaces

### Phase 4: Frontend - Transactions (Tuần 4-5)
- [ ] Stock-in workflow (multi-step form)
- [ ] Stock-out workflow
- [ ] Transaction history tables
- [ ] Search and filtering
- [ ] Barcode scanner integration (optional)

### Phase 5: Integration & Dashboard (Tuần 5-6)
- [ ] Link stock-out với repair requests
- [ ] Dashboard với KPIs và charts
- [ ] Low stock alerts (notification bell)
- [ ] Báo cáo tiêu hao (consumption reports)
- [ ] Export Excel functionality

### Phase 6: Testing & Polish (Tuần 6-7)
- [ ] Unit tests cho RPC functions
- [ ] E2E tests với Playwright
- [ ] Performance optimization (indexes, caching)
- [ ] Mobile responsive testing
- [ ] Documentation updates

### Phase 7: Advanced Features (Optional - Future)
- [ ] Purchase Orders management
- [ ] Vendor management
- [ ] Auto-reorder triggers
- [ ] Batch/Lot tracking with expiry alerts
- [ ] Cost analysis and forecasting
- [ ] Equipment-Part relationship matrix

---

## 5. Ví dụ Use Cases

### Use Case 1: Nhập kho phụ tùng mới
**Actor:** Nhân viên tổ QLTB  
**Flow:**
1. Vào trang Inventory → Nhập kho
2. Chọn kho (Kho tổng)
3. Điền thông tin nhà cung cấp, ngày nhập
4. Thêm các dòng vật tư: chọn vật tư, nhập số lượng, đơn giá
5. Hệ thống tính tổng giá trị
6. Lưu phiếu nhập → Tự động cập nhật tồn kho

### Use Case 2: Xuất kho cho sửa chữa
**Actor:** Kỹ thuật viên  
**Flow:**
1. Từ màn hình Repair Request đang xử lý
2. Click "Xuất vật tư" → Dialog hiện lên
3. Chọn kho xuất
4. Tìm và chọn vật tư cần dùng (có autocomplete)
5. Nhập số lượng
6. Xác nhận → Tạo phiếu xuất tự động
7. Tồn kho giảm, phiếu xuất link với repair request

### Use Case 3: Cảnh báo tồn kho thấp
**Actor:** Trưởng tổ QLTB  
**Flow:**
1. Login → Dashboard hiển ngay số vật tư sắp hết
2. Click vào alert → Xem chi tiết các mặt hàng low stock
3. Quyết định đặt hàng (tạo purchase order - phase 7)
4. Email notification tự động khi có vật tư < threshold

### Use Case 4: Báo cáo tiêu hao tháng
**Actor:** Admin/Manager  
**Flow:**
1. Inventory → Báo cáo
2. Chọn tháng, chọn kho (hoặc all)
3. Hệ thống tổng hợp:
   - Top 10 vật tư tiêu hao nhiều nhất
   - Tổng giá trị xuất kho
   - So sánh với tháng trước
4. Export Excel để báo cáo lãnh đạo

---

## 6. Cân nhắc kỹ thuật

### 6.1 Performance
- **Materialized View:** `ton_kho_hien_tai` cần REFRESH định kỳ (cron job hoặc manual trigger)
- **Indexes:** Đầy đủ trên foreign keys, date fields, tenant fields
- **Pagination:** Tất cả list queries phải có pagination
- **Caching:** Cache parts catalog trong React Query (staleTime: 5 phút)

### 6.2 Security
- **RLS Alternative:** Vẫn dùng RPC-only, không RLS
- **Tenant Isolation:** Validate don_vi trong mọi RPC function
- **Audit Trail:** Lưu `created_at`, `updated_at`, `nguoi_nhap_id`, `nguoi_xuat_id`
- **Transaction Integrity:** Dùng database transactions cho multi-step operations

### 6.3 Data Integrity
- **CHECK Constraints:** `so_luong > 0`, `don_gia >= 0`
- **Foreign Keys với CASCADE:** Đảm bảo referential integrity
- **Status Validation:** Draft → Approved → Completed (không skip bước)
- **Concurrent Access:** Handle race conditions khi nhiều user xuất kho cùng lúc

### 6.4 Scalability
- **Partitioning:** Có thể partition `phieu_nhap_kho`, `phieu_xuat_kho` theo năm (future)
- **Archiving:** Archive phiếu > 2 năm vào bảng lịch sử riêng
- **Multi-warehouse:** Thiết kế sẵn cho mô hình nhiều kho (cross-warehouse transfers)

---

## 7. So sánh với CMMS

| Feature | Grashjs/CMMS | QLTBYT Nam Phong |
|---------|--------------|-------------------|
| **Parts Catalog** | ✅ Full-featured | ✅ Adapted for medical supplies |
| **Multi-location** | ✅ Multiple sites | ✅ Multi-tenant + warehouses |
| **Stock In/Out** | ✅ Basic | ✅ Vietnamese workflow |
| **Work Order Integration** | ✅ Parts on WO | ✅ Link to repair requests |
| **Purchase Orders** | ✅ Advanced | 🔄 Phase 7 (future) |
| **Vendor Management** | ✅ Full | 🔄 Phase 7 (future) |
| **Cost Tracking** | ✅ Per-part cost | ✅ Per-transaction cost |
| **Barcode** | ✅ Supported | ✅ Planned |
| **Mobile App** | ✅ React Native | ❌ PWA only |
| **Batch/Lot Tracking** | ⚠️ Limited | ✅ Planned (expiry dates) |

### Key Differences:
1. **Medical Context:** QLTBYT focuses on medical equipment parts, pharmaceutical supplies
2. **Regulatory:** Need to track `so_dang_ky` (medical device registration numbers)
3. **Multi-tenant:** Built-in from day 1 (CMMS is single-tenant per deployment)
4. **Vietnamese Workflows:** Adapted for Vietnam healthcare regulations
5. **Simpler MVP:** Start with core features, expand gradually

---

## 8. Rủi ro và giảm thiểu

| Rủi ro | Mức độ | Giảm thiểu |
|--------|--------|------------|
| **Complexity quá cao** | Cao | Chia nhỏ thành phases, MVP trước |
| **Performance issues với materialized view** | Trung bình | Indexes tốt + REFRESH CONCURRENTLY |
| **User adoption thấp** | Trung bình | Training + documentation chi tiết |
| **Data migration từ Excel** | Cao | Import tool + validation |
| **Concurrent stock-out conflicts** | Trung bình | Optimistic locking + transactions |
| **Scope creep** | Cao | Stick to roadmap, defer advanced features |

---

## 9. Success Metrics

Sau 3 tháng triển khai:
- ✅ 100% vật tư được catalog hóa trong hệ thống
- ✅ 90% phiếu xuất kho được link với repair requests
- ✅ Giảm 50% thời gian tìm kiếm vật tư (so với Excel)
- ✅ 0 trường hợp thiếu hụt vật tư quan trọng (nhờ low stock alerts)
- ✅ Báo cáo chi phí vật tư chính xác 100%

---

## 10. Kết luận

Hệ thống Quản lý Kho vật tư và Phụ tùng là bổ sung quan trọng cho QLTBYT Nam Phong, học hỏi từ best practices của Grashjs/CMMS nhưng được điều chỉnh cho ngữ cảnh y tế Việt Nam.

### Điểm mạnh của đề xuất này:
✅ **Multi-tenant native:** Phân quyền chặt chẽ theo don_vi  
✅ **Tích hợp sâu:** Liên kết chặt với repair requests và equipment  
✅ **Scalable:** Thiết kế database hỗ trợ growth  
✅ **Phân giai đoạn:** Roadmap 7 phases rõ ràng  
✅ **Security-first:** RPC-only model nhất quán với hệ thống hiện tại  

### Bước tiếp theo:
1. **Review và phê duyệt** đề xuất này
2. **Refinement:** Điều chỉnh chi tiết dựa trên feedback
3. **Kickoff Phase 1:** Bắt đầu với database schema migration

---

**Tài liệu tham khảo:**
- [Grashjs/CMMS GitHub](https://github.com/Grashjs/cmms)
- [Atlas CMMS Documentation](https://docs.atlas-cmms.com)
- QLTBYT Nam Phong CLAUDE.md, AGENTS.md
- Existing migrations: `supabase/migrations/`

**Người đề xuất:** AI Agent  
**Ngày:** 2026-02-02  
**Version:** 1.0 DRAFT
