# Quick Reference: Inventory Management Implementation

Các code snippets quan trọng để tham khảo khi implement.

---

## 📋 Table of Contents

1. [Database Schema Examples](#database-schema-examples)
2. [RPC Function Examples](#rpc-function-examples)
3. [TypeScript Types](#typescript-types)
4. [React Components Examples](#react-components-examples)
5. [TanStack Query Hooks](#tanstack-query-hooks)

---

## Database Schema Examples

### Creating Warehouse Table
```sql
CREATE TABLE kho_vat_tu (
  id BIGSERIAL PRIMARY KEY,
  ma_kho TEXT UNIQUE NOT NULL,
  ten_kho TEXT NOT NULL,
  loai_kho TEXT CHECK (loai_kho IN ('tong_kho', 'kho_khoa', 'kho_phong')),
  khoa_phong_id BIGINT REFERENCES khoa_phong(id),
  don_vi BIGINT NOT NULL REFERENCES don_vi(id),
  nguoi_quan_ly TEXT,
  ghi_chu TEXT,
  active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Indexes
CREATE INDEX idx_kho_vat_tu_don_vi ON kho_vat_tu(don_vi);
CREATE INDEX idx_kho_vat_tu_khoa_phong ON kho_vat_tu(khoa_phong_id) 
  WHERE khoa_phong_id IS NOT NULL;
CREATE INDEX idx_kho_vat_tu_active ON kho_vat_tu(active) WHERE active = TRUE;

-- RLS disabled (RPC-only architecture)
ALTER TABLE kho_vat_tu DISABLE ROW LEVEL SECURITY;
```

### Creating Parts Master Table
```sql
CREATE TABLE vat_tu_phu_tung (
  id BIGSERIAL PRIMARY KEY,
  ma_vat_tu TEXT UNIQUE NOT NULL,
  ten_vat_tu TEXT NOT NULL,
  loai_vat_tu TEXT,
  nhom_vat_tu TEXT,
  quy_cach TEXT,
  don_vi_tinh TEXT NOT NULL DEFAULT 'cái',
  hang_san_xuat TEXT,
  noi_san_xuat TEXT,
  so_dang_ky TEXT, -- Medical device registration
  
  gia_tham_chieu NUMERIC(15,2),
  ton_kho_toi_thieu INTEGER DEFAULT 0,
  ton_kho_toi_da INTEGER,
  
  ap_dung_cho_thiet_bi_ids INTEGER[],
  
  mo_ta TEXT,
  ghi_chu TEXT,
  barcode TEXT UNIQUE,
  image_url TEXT,
  
  don_vi BIGINT NOT NULL REFERENCES don_vi(id),
  active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now(),
  
  CONSTRAINT valid_min_max_stock CHECK (
    ton_kho_toi_da IS NULL OR ton_kho_toi_da >= ton_kho_toi_thieu
  )
);

-- Indexes
CREATE INDEX idx_vat_tu_don_vi ON vat_tu_phu_tung(don_vi);
CREATE INDEX idx_vat_tu_loai ON vat_tu_phu_tung(loai_vat_tu);
CREATE INDEX idx_vat_tu_barcode ON vat_tu_phu_tung(barcode) 
  WHERE barcode IS NOT NULL;
CREATE INDEX idx_vat_tu_search ON vat_tu_phu_tung 
  USING gin(to_tsvector('simple', ten_vat_tu || ' ' || COALESCE(ma_vat_tu, '')));
```

### Stock-In Transaction Tables
```sql
-- Header
CREATE TABLE phieu_nhap_kho (
  id BIGSERIAL PRIMARY KEY,
  so_phieu TEXT UNIQUE NOT NULL,
  ngay_nhap TIMESTAMPTZ NOT NULL DEFAULT now(),
  kho_id BIGINT NOT NULL REFERENCES kho_vat_tu(id),
  nha_cung_cap TEXT,
  so_hoa_don TEXT,
  ngay_hoa_don DATE,
  nguoi_nhap_id BIGINT REFERENCES nhan_vien(id),
  nguoi_duyet_id BIGINT REFERENCES nhan_vien(id),
  trang_thai TEXT DEFAULT 'draft' CHECK (trang_thai IN ('draft', 'approved', 'completed')),
  tong_gia_tri NUMERIC(15,2),
  ghi_chu TEXT,
  don_vi BIGINT NOT NULL REFERENCES don_vi(id),
  created_at TIMESTAMPTZ DEFAULT now(),
  updated_at TIMESTAMPTZ DEFAULT now()
);

-- Line items
CREATE TABLE chi_tiet_nhap_kho (
  id BIGSERIAL PRIMARY KEY,
  phieu_nhap_id BIGINT NOT NULL REFERENCES phieu_nhap_kho(id) ON DELETE CASCADE,
  vat_tu_id BIGINT NOT NULL REFERENCES vat_tu_phu_tung(id),
  so_luong INTEGER NOT NULL CHECK (so_luong > 0),
  don_gia NUMERIC(15,2) NOT NULL CHECK (don_gia >= 0),
  thanh_tien NUMERIC(15,2) GENERATED ALWAYS AS (so_luong * don_gia) STORED,
  so_lo TEXT,
  han_su_dung DATE,
  ghi_chu TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

-- Sequence for receipt numbers
CREATE SEQUENCE seq_phieu_nhap START 1;

-- Indexes
CREATE INDEX idx_phieu_nhap_don_vi ON phieu_nhap_kho(don_vi);
CREATE INDEX idx_phieu_nhap_ngay ON phieu_nhap_kho(ngay_nhap DESC);
CREATE INDEX idx_phieu_nhap_trang_thai ON phieu_nhap_kho(trang_thai);
CREATE INDEX idx_chi_tiet_nhap_phieu ON chi_tiet_nhap_kho(phieu_nhap_id);
CREATE INDEX idx_chi_tiet_nhap_vat_tu ON chi_tiet_nhap_kho(vat_tu_id);
```

---

## RPC Function Examples

### List Parts with Pagination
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
  barcode TEXT,
  active BOOLEAN,
  total_count BIGINT
)
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = public
AS $$
DECLARE
  v_user_role TEXT;
  v_user_don_vi BIGINT;
  v_total_count BIGINT;
BEGIN
  -- Get JWT claims
  v_user_role := current_setting('request.jwt.claims', true)::json->>'role';
  v_user_don_vi := (current_setting('request.jwt.claims', true)::json->>'don_vi')::BIGINT;
  
  -- Tenant isolation
  IF v_user_role != 'global' THEN
    p_don_vi := v_user_don_vi;
  END IF;
  
  -- Permission check
  IF v_user_role NOT IN ('global', 'admin', 'to_qltb', 'technician', 'qltb_khoa') THEN
    RAISE EXCEPTION 'Insufficient permissions';
  END IF;
  
  -- Get total count
  SELECT COUNT(*) INTO v_total_count
  FROM vat_tu_phu_tung vt
  WHERE vt.don_vi = COALESCE(p_don_vi, vt.don_vi)
    AND (p_loai_vat_tu IS NULL OR vt.loai_vat_tu = p_loai_vat_tu)
    AND (p_search IS NULL OR 
         vt.ten_vat_tu ILIKE '%' || p_search || '%' OR
         vt.ma_vat_tu ILIKE '%' || p_search || '%' OR
         vt.barcode ILIKE '%' || p_search || '%')
    AND vt.active = TRUE;
  
  -- Return paginated results
  RETURN QUERY
  SELECT 
    vt.id,
    vt.ma_vat_tu,
    vt.ten_vat_tu,
    vt.loai_vat_tu,
    vt.don_vi_tinh,
    vt.ton_kho_toi_thieu,
    vt.gia_tham_chieu,
    vt.barcode,
    vt.active,
    v_total_count
  FROM vat_tu_phu_tung vt
  WHERE vt.don_vi = COALESCE(p_don_vi, vt.don_vi)
    AND (p_loai_vat_tu IS NULL OR vt.loai_vat_tu = p_loai_vat_tu)
    AND (p_search IS NULL OR 
         vt.ten_vat_tu ILIKE '%' || p_search || '%' OR
         vt.ma_vat_tu ILIKE '%' || p_search || '%' OR
         vt.barcode ILIKE '%' || p_search || '%')
    AND vt.active = TRUE
  ORDER BY vt.ten_vat_tu
  LIMIT p_page_size
  OFFSET p_page * p_page_size;
END;
$$;

GRANT EXECUTE ON FUNCTION inventory_part_list TO authenticated;
```

### Create Stock-In Receipt
```sql
CREATE OR REPLACE FUNCTION inventory_stock_in_create(
  p_kho_id BIGINT,
  p_nha_cung_cap TEXT,
  p_ngay_nhap TIMESTAMPTZ DEFAULT now(),
  p_line_items JSONB,
  p_ghi_chu TEXT DEFAULT NULL
)
RETURNS JSONB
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
  -- Get JWT claims
  v_user_role := current_setting('request.jwt.claims', true)::json->>'role';
  v_user_don_vi := (current_setting('request.jwt.claims', true)::json->>'don_vi')::BIGINT;
  v_user_id := (current_setting('request.jwt.claims', true)::json->>'user_id')::BIGINT;
  
  -- Permission check
  IF v_user_role NOT IN ('global', 'admin', 'to_qltb') THEN
    RAISE EXCEPTION 'Insufficient permissions to create stock-in';
  END IF;
  
  -- Validate warehouse
  SELECT k.don_vi INTO v_kho_don_vi
  FROM kho_vat_tu k
  WHERE k.id = p_kho_id AND k.active = TRUE;
  
  IF v_kho_don_vi IS NULL THEN
    RAISE EXCEPTION 'Warehouse not found or inactive';
  END IF;
  
  -- Tenant check
  IF v_user_role != 'global' AND v_kho_don_vi != v_user_don_vi THEN
    RAISE EXCEPTION 'Access denied to warehouse';
  END IF;
  
  -- Generate receipt number
  v_so_phieu := 'NK-' || TO_CHAR(p_ngay_nhap, 'YYYYMMDD') || '-' || 
                LPAD(nextval('seq_phieu_nhap')::TEXT, 4, '0');
  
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
  
  -- Insert line items
  FOR v_line_item IN SELECT * FROM jsonb_array_elements(p_line_items)
  LOOP
    INSERT INTO chi_tiet_nhap_kho (
      phieu_nhap_id, vat_tu_id, so_luong, don_gia, so_lo, han_su_dung, ghi_chu
    )
    VALUES (
      v_phieu_id,
      (v_line_item->>'vat_tu_id')::BIGINT,
      (v_line_item->>'so_luong')::INTEGER,
      (v_line_item->>'don_gia')::NUMERIC,
      v_line_item->>'so_lo',
      (v_line_item->>'han_su_dung')::DATE,
      v_line_item->>'ghi_chu'
    );
    
    v_tong_gia_tri := v_tong_gia_tri + 
      ((v_line_item->>'so_luong')::INTEGER * (v_line_item->>'don_gia')::NUMERIC);
  END LOOP;
  
  -- Update total value
  UPDATE phieu_nhap_kho
  SET tong_gia_tri = v_tong_gia_tri
  WHERE id = v_phieu_id;
  
  -- Return success
  RETURN jsonb_build_object(
    'success', true,
    'phieu_id', v_phieu_id,
    'so_phieu', v_so_phieu,
    'tong_gia_tri', v_tong_gia_tri,
    'message', 'Stock-in receipt created successfully'
  );
  
EXCEPTION
  WHEN OTHERS THEN
    RETURN jsonb_build_object(
      'success', false,
      'error', SQLERRM,
      'message', 'Failed to create stock-in receipt'
    );
END;
$$;

GRANT EXECUTE ON FUNCTION inventory_stock_in_create TO authenticated;
```

### Get Stock Levels with Low Stock Alert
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
  don_vi_tinh TEXT,
  kho_id BIGINT,
  ten_kho TEXT,
  ton_kho BIGINT,
  ton_kho_toi_thieu INTEGER,
  trang_thai_ton TEXT,
  gia_tham_chieu NUMERIC
)
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = public
AS $$
DECLARE
  v_user_role TEXT;
  v_user_don_vi BIGINT;
BEGIN
  v_user_role := current_setting('request.jwt.claims', true)::json->>'role';
  v_user_don_vi := (current_setting('request.jwt.claims', true)::json->>'don_vi')::BIGINT;
  
  IF v_user_role != 'global' THEN
    p_don_vi := v_user_don_vi;
  END IF;
  
  -- Refresh materialized view (could be done by cron instead)
  -- REFRESH MATERIALIZED VIEW CONCURRENTLY ton_kho_hien_tai;
  
  RETURN QUERY
  SELECT 
    vt.id,
    vt.ma_vat_tu,
    vt.ten_vat_tu,
    vt.don_vi_tinh,
    k.id,
    k.ten_kho,
    -- Calculate current stock
    COALESCE(
      (SELECT SUM(ctn.so_luong) 
       FROM chi_tiet_nhap_kho ctn
       JOIN phieu_nhap_kho pn ON ctn.phieu_nhap_id = pn.id
       WHERE ctn.vat_tu_id = vt.id 
         AND pn.kho_id = k.id
         AND pn.trang_thai = 'completed'),
      0
    ) - COALESCE(
      (SELECT SUM(ctx.so_luong) 
       FROM chi_tiet_xuat_kho ctx
       JOIN phieu_xuat_kho px ON ctx.phieu_xuat_id = px.id
       WHERE ctx.vat_tu_id = vt.id 
         AND px.kho_id = k.id
         AND px.trang_thai = 'completed'),
      0
    ),
    vt.ton_kho_toi_thieu,
    CASE 
      WHEN (
        COALESCE(
          (SELECT SUM(ctn.so_luong) 
           FROM chi_tiet_nhap_kho ctn
           JOIN phieu_nhap_kho pn ON ctn.phieu_nhap_id = pn.id
           WHERE ctn.vat_tu_id = vt.id 
             AND pn.kho_id = k.id
             AND pn.trang_thai = 'completed'),
          0
        ) - COALESCE(
          (SELECT SUM(ctx.so_luong) 
           FROM chi_tiet_xuat_kho ctx
           JOIN phieu_xuat_kho px ON ctx.phieu_xuat_id = px.id
           WHERE ctx.vat_tu_id = vt.id 
             AND px.kho_id = k.id
             AND px.trang_thai = 'completed'),
          0
        )
      ) <= vt.ton_kho_toi_thieu THEN 'low_stock'
      ELSE 'ok'
    END,
    vt.gia_tham_chieu
  FROM vat_tu_phu_tung vt
  CROSS JOIN kho_vat_tu k
  WHERE vt.don_vi = COALESCE(p_don_vi, vt.don_vi)
    AND k.don_vi = vt.don_vi
    AND (p_kho_id IS NULL OR k.id = p_kho_id)
    AND vt.active = TRUE
    AND k.active = TRUE
    AND (NOT p_show_low_stock_only OR 
         (
           COALESCE(
             (SELECT SUM(ctn.so_luong) 
              FROM chi_tiet_nhap_kho ctn
              JOIN phieu_nhap_kho pn ON ctn.phieu_nhap_id = pn.id
              WHERE ctn.vat_tu_id = vt.id 
                AND pn.kho_id = k.id
                AND pn.trang_thai = 'completed'),
             0
           ) - COALESCE(
             (SELECT SUM(ctx.so_luong) 
              FROM chi_tiet_xuat_kho ctx
              JOIN phieu_xuat_kho px ON ctx.phieu_xuat_id = px.id
              WHERE ctx.vat_tu_id = vt.id 
                AND px.kho_id = k.id
                AND px.trang_thai = 'completed'),
             0
           )
         ) <= vt.ton_kho_toi_thieu
        )
  ORDER BY 
    CASE 
      WHEN (
        COALESCE(
          (SELECT SUM(ctn.so_luong) 
           FROM chi_tiet_nhap_kho ctn
           JOIN phieu_nhap_kho pn ON ctn.phieu_nhap_id = pn.id
           WHERE ctn.vat_tu_id = vt.id 
             AND pn.kho_id = k.id
             AND pn.trang_thai = 'completed'),
          0
        ) - COALESCE(
          (SELECT SUM(ctx.so_luong) 
           FROM chi_tiet_xuat_kho ctx
           JOIN phieu_xuat_kho px ON ctx.phieu_xuat_id = px.id
           WHERE ctx.vat_tu_id = vt.id 
             AND px.kho_id = k.id
             AND px.trang_thai = 'completed'),
          0
        )
      ) <= vt.ton_kho_toi_thieu THEN 0 
      ELSE 1 
    END,
    vt.ten_vat_tu;
END;
$$;

GRANT EXECUTE ON FUNCTION inventory_stock_levels TO authenticated;
```

---

## TypeScript Types

```typescript
// src/app/(app)/inventory/types.ts

export interface InventoryPart {
  id: number;
  ma_vat_tu: string;
  ten_vat_tu: string;
  loai_vat_tu?: string | null;
  nhom_vat_tu?: string | null;
  quy_cach?: string | null;
  don_vi_tinh: string;
  hang_san_xuat?: string | null;
  noi_san_xuat?: string | null;
  so_dang_ky?: string | null;
  gia_tham_chieu?: number | null;
  ton_kho_toi_thieu: number;
  ton_kho_toi_da?: number | null;
  ap_dung_cho_thiet_bi_ids?: number[] | null;
  mo_ta?: string | null;
  ghi_chu?: string | null;
  barcode?: string | null;
  image_url?: string | null;
  don_vi: number;
  active: boolean;
  created_at?: string;
  updated_at?: string;
}

export interface Warehouse {
  id: number;
  ma_kho: string;
  ten_kho: string;
  loai_kho?: 'tong_kho' | 'kho_khoa' | 'kho_phong' | null;
  khoa_phong_id?: number | null;
  don_vi: number;
  nguoi_quan_ly?: string | null;
  ghi_chu?: string | null;
  active: boolean;
  created_at?: string;
  updated_at?: string;
}

export interface StockInReceipt {
  id: number;
  so_phieu: string;
  ngay_nhap: string;
  kho_id: number;
  nha_cung_cap?: string | null;
  so_hoa_don?: string | null;
  ngay_hoa_don?: string | null;
  nguoi_nhap_id?: number | null;
  nguoi_duyet_id?: number | null;
  trang_thai: 'draft' | 'approved' | 'completed';
  tong_gia_tri?: number | null;
  ghi_chu?: string | null;
  don_vi: number;
  created_at?: string;
  updated_at?: string;
  
  // Relations
  kho?: Warehouse;
  nguoi_nhap?: { id: number; full_name: string };
  chi_tiet?: StockInLineItem[];
}

export interface StockInLineItem {
  id: number;
  phieu_nhap_id: number;
  vat_tu_id: number;
  so_luong: number;
  don_gia: number;
  thanh_tien: number;
  so_lo?: string | null;
  han_su_dung?: string | null;
  ghi_chu?: string | null;
  created_at?: string;
  
  // Relations
  vat_tu?: InventoryPart;
}

export interface StockOutReceipt {
  id: number;
  so_phieu: string;
  ngay_xuat: string;
  kho_id: number;
  loai_xuat: 'sua_chua' | 'bao_tri' | 'thay_the' | 'khac';
  yeu_cau_sua_chua_id?: number | null;
  thiet_bi_id?: number | null;
  nguoi_nhan_id?: number | null;
  khoa_phong_nhan?: string | null;
  nguoi_xuat_id?: number | null;
  nguoi_duyet_id?: number | null;
  trang_thai: 'draft' | 'approved' | 'completed';
  tong_gia_tri?: number | null;
  ghi_chu?: string | null;
  don_vi: number;
  created_at?: string;
  updated_at?: string;
  
  // Relations
  kho?: Warehouse;
  yeu_cau_sua_chua?: { id: number; ma_yeu_cau: string };
  chi_tiet?: StockOutLineItem[];
}

export interface StockOutLineItem {
  id: number;
  phieu_xuat_id: number;
  vat_tu_id: number;
  so_luong: number;
  don_gia: number;
  thanh_tien: number;
  so_lo?: string | null;
  ghi_chu?: string | null;
  created_at?: string;
  
  // Relations
  vat_tu?: InventoryPart;
}

export interface StockLevel {
  vat_tu_id: number;
  ma_vat_tu: string;
  ten_vat_tu: string;
  don_vi_tinh: string;
  kho_id: number;
  ten_kho: string;
  ton_kho: number;
  ton_kho_toi_thieu: number;
  trang_thai_ton: 'ok' | 'low_stock';
  gia_tham_chieu?: number | null;
}

export interface InventoryDashboardKPI {
  total_parts: number;
  low_stock_count: number;
  total_stock_value: number;
  monthly_consumption: number;
  monthly_stock_in_value: number;
  top_used_parts: Array<{
    vat_tu_id: number;
    ten_vat_tu: string;
    so_luong: number;
    gia_tri: number;
  }>;
}

// Form types
export interface PartFormData {
  ma_vat_tu: string;
  ten_vat_tu: string;
  loai_vat_tu?: string;
  nhom_vat_tu?: string;
  quy_cach?: string;
  don_vi_tinh: string;
  hang_san_xuat?: string;
  noi_san_xuat?: string;
  so_dang_ky?: string;
  gia_tham_chieu?: number;
  ton_kho_toi_thieu?: number;
  ton_kho_toi_da?: number;
  mo_ta?: string;
  ghi_chu?: string;
  barcode?: string;
}

export interface StockInFormData {
  kho_id: number;
  nha_cung_cap: string;
  ngay_nhap: string;
  so_hoa_don?: string;
  ngay_hoa_don?: string;
  ghi_chu?: string;
  line_items: Array<{
    vat_tu_id: number;
    so_luong: number;
    don_gia: number;
    so_lo?: string;
    han_su_dung?: string;
    ghi_chu?: string;
  }>;
}

export interface StockOutFormData {
  kho_id: number;
  loai_xuat: 'sua_chua' | 'bao_tri' | 'thay_the' | 'khac';
  ngay_xuat: string;
  yeu_cau_sua_chua_id?: number;
  thiet_bi_id?: number;
  nguoi_nhan_id?: number;
  khoa_phong_nhan?: string;
  ghi_chu?: string;
  line_items: Array<{
    vat_tu_id: number;
    so_luong: number;
    don_gia: number;
    so_lo?: string;
    ghi_chu?: string;
  }>;
}
```

---

## React Components Examples

### Parts List with TanStack Query
```typescript
// src/app/(app)/inventory/_components/InventoryPartsTable.tsx

'use client';

import { useQuery } from '@tanstack/react-query';
import { callRpc } from '@/lib/rpc-client';
import { InventoryPart } from '../types';
import { useState } from 'react';

export function InventoryPartsTable({ donVi }: { donVi?: number }) {
  const [page, setPage] = useState(0);
  const [search, setSearch] = useState('');
  
  const { data, isLoading, error } = useQuery({
    queryKey: ['inventory-parts', { donVi, page, search }],
    queryFn: async () => {
      const result = await callRpc<InventoryPart[]>({
        fn: 'inventory_part_list',
        args: {
          p_don_vi: donVi,
          p_search: search || null,
          p_page: page,
          p_page_size: 50
        }
      });
      return result;
    },
    enabled: !!donVi
  });
  
  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error loading parts</div>;
  
  return (
    <div>
      <input 
        type="text"
        placeholder="Search parts..."
        value={search}
        onChange={(e) => setSearch(e.target.value)}
        className="mb-4 px-4 py-2 border rounded"
      />
      
      <table className="w-full">
        <thead>
          <tr>
            <th>Mã vật tư</th>
            <th>Tên vật tư</th>
            <th>Đơn vị tính</th>
            <th>Tồn kho tối thiểu</th>
            <th>Giá tham chiếu</th>
          </tr>
        </thead>
        <tbody>
          {data?.map(part => (
            <tr key={part.id}>
              <td>{part.ma_vat_tu}</td>
              <td>{part.ten_vat_tu}</td>
              <td>{part.don_vi_tinh}</td>
              <td>{part.ton_kho_toi_thieu}</td>
              <td>{part.gia_tham_chieu?.toLocaleString()} VNĐ</td>
            </tr>
          ))}
        </tbody>
      </table>
      
      <div className="mt-4 flex justify-between">
        <button 
          onClick={() => setPage(p => Math.max(0, p - 1))}
          disabled={page === 0}
        >
          Previous
        </button>
        <span>Page {page + 1}</span>
        <button onClick={() => setPage(p => p + 1)}>
          Next
        </button>
      </div>
    </div>
  );
}
```

### Stock-In Dialog
```typescript
// src/app/(app)/inventory/_components/InventoryStockInDialog.tsx

'use client';

import { useState } from 'react';
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { callRpc } from '@/lib/rpc-client';
import { StockInFormData } from '../types';
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog';
import { Button } from '@/components/ui/button';
import { toast } from 'sonner';

export function InventoryStockInDialog({ 
  open, 
  onClose,
  warehouses 
}: {
  open: boolean;
  onClose: () => void;
  warehouses: Array<{ id: number; ten_kho: string }>;
}) {
  const queryClient = useQueryClient();
  const [formData, setFormData] = useState<StockInFormData>({
    kho_id: 0,
    nha_cung_cap: '',
    ngay_nhap: new Date().toISOString(),
    line_items: []
  });
  
  const mutation = useMutation({
    mutationFn: async (data: StockInFormData) => {
      return await callRpc({
        fn: 'inventory_stock_in_create',
        args: {
          p_kho_id: data.kho_id,
          p_nha_cung_cap: data.nha_cung_cap,
          p_ngay_nhap: data.ngay_nhap,
          p_line_items: data.line_items,
          p_ghi_chu: data.ghi_chu
        }
      });
    },
    onSuccess: () => {
      toast.success('Tạo phiếu nhập kho thành công');
      queryClient.invalidateQueries({ queryKey: ['inventory-stock-in'] });
      queryClient.invalidateQueries({ queryKey: ['inventory-stock-levels'] });
      onClose();
    },
    onError: (error: any) => {
      toast.error(error.message || 'Có lỗi xảy ra');
    }
  });
  
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (formData.line_items.length === 0) {
      toast.error('Vui lòng thêm ít nhất 1 vật tư');
      return;
    }
    mutation.mutate(formData);
  };
  
  return (
    <Dialog open={open} onOpenChange={onClose}>
      <DialogContent className="max-w-4xl">
        <DialogHeader>
          <DialogTitle>Tạo phiếu nhập kho</DialogTitle>
        </DialogHeader>
        
        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <label>Kho</label>
            <select 
              value={formData.kho_id}
              onChange={(e) => setFormData({...formData, kho_id: Number(e.target.value)})}
              className="w-full px-3 py-2 border rounded"
              required
            >
              <option value="">-- Chọn kho --</option>
              {warehouses.map(w => (
                <option key={w.id} value={w.id}>{w.ten_kho}</option>
              ))}
            </select>
          </div>
          
          <div>
            <label>Nhà cung cấp</label>
            <input 
              type="text"
              value={formData.nha_cung_cap}
              onChange={(e) => setFormData({...formData, nha_cung_cap: e.target.value})}
              className="w-full px-3 py-2 border rounded"
              required
            />
          </div>
          
          <div>
            <label>Ngày nhập</label>
            <input 
              type="datetime-local"
              value={formData.ngay_nhap.slice(0, 16)}
              onChange={(e) => setFormData({...formData, ngay_nhap: new Date(e.target.value).toISOString()})}
              className="w-full px-3 py-2 border rounded"
            />
          </div>
          
          {/* Line items table would go here */}
          <div className="border rounded p-4">
            <h3 className="font-semibold mb-2">Chi tiết vật tư</h3>
            {/* Add line item UI */}
          </div>
          
          <div className="flex justify-end gap-2">
            <Button type="button" variant="outline" onClick={onClose}>
              Hủy
            </Button>
            <Button type="submit" disabled={mutation.isPending}>
              {mutation.isPending ? 'Đang lưu...' : 'Lưu phiếu nhập'}
            </Button>
          </div>
        </form>
      </DialogContent>
    </Dialog>
  );
}
```

---

## TanStack Query Hooks

### Custom Hooks for Inventory
```typescript
// src/app/(app)/inventory/_hooks/useInventoryQueries.ts

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { callRpc } from '@/lib/rpc-client';
import { 
  InventoryPart, 
  StockLevel, 
  StockInFormData,
  StockOutFormData,
  InventoryDashboardKPI 
} from '../types';
import { toast } from 'sonner';

export function useInventoryParts(donVi?: number, search?: string) {
  return useQuery({
    queryKey: ['inventory-parts', { donVi, search }],
    queryFn: async () => {
      return await callRpc<InventoryPart[]>({
        fn: 'inventory_part_list',
        args: { p_don_vi: donVi, p_search: search }
      });
    },
    enabled: !!donVi
  });
}

export function useStockLevels(donVi?: number, khoId?: number, lowStockOnly = false) {
  return useQuery({
    queryKey: ['inventory-stock-levels', { donVi, khoId, lowStockOnly }],
    queryFn: async () => {
      return await callRpc<StockLevel[]>({
        fn: 'inventory_stock_levels',
        args: { 
          p_don_vi: donVi, 
          p_kho_id: khoId,
          p_show_low_stock_only: lowStockOnly
        }
      });
    },
    enabled: !!donVi,
    refetchInterval: 60000 // Refresh every minute
  });
}

export function useInventoryDashboard(donVi?: number) {
  return useQuery({
    queryKey: ['inventory-dashboard', { donVi }],
    queryFn: async () => {
      return await callRpc<InventoryDashboardKPI>({
        fn: 'inventory_dashboard_kpis',
        args: { p_don_vi: donVi }
      });
    },
    enabled: !!donVi
  });
}

export function useCreateStockIn() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: async (data: StockInFormData) => {
      return await callRpc({
        fn: 'inventory_stock_in_create',
        args: {
          p_kho_id: data.kho_id,
          p_nha_cung_cap: data.nha_cung_cap,
          p_ngay_nhap: data.ngay_nhap,
          p_line_items: data.line_items,
          p_ghi_chu: data.ghi_chu
        }
      });
    },
    onSuccess: () => {
      toast.success('Tạo phiếu nhập kho thành công');
      queryClient.invalidateQueries({ queryKey: ['inventory-stock-in'] });
      queryClient.invalidateQueries({ queryKey: ['inventory-stock-levels'] });
      queryClient.invalidateQueries({ queryKey: ['inventory-dashboard'] });
    },
    onError: (error: any) => {
      toast.error(error.message || 'Có lỗi xảy ra khi tạo phiếu nhập');
    }
  });
}

export function useCreateStockOut() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: async (data: StockOutFormData) => {
      return await callRpc({
        fn: 'inventory_stock_out_create',
        args: {
          p_kho_id: data.kho_id,
          p_loai_xuat: data.loai_xuat,
          p_ngay_xuat: data.ngay_xuat,
          p_yeu_cau_sua_chua_id: data.yeu_cau_sua_chua_id,
          p_line_items: data.line_items,
          p_ghi_chu: data.ghi_chu
        }
      });
    },
    onSuccess: () => {
      toast.success('Tạo phiếu xuất kho thành công');
      queryClient.invalidateQueries({ queryKey: ['inventory-stock-out'] });
      queryClient.invalidateQueries({ queryKey: ['inventory-stock-levels'] });
      queryClient.invalidateQueries({ queryKey: ['inventory-dashboard'] });
    },
    onError: (error: any) => {
      toast.error(error.message || 'Có lỗi xảy ra khi tạo phiếu xuất');
    }
  });
}
```

---

## Integration with Repair Requests

```typescript
// src/app/(app)/repair-requests/_components/RepairRequestPartsUsage.tsx

import { useCreateStockOut } from '@/app/(app)/inventory/_hooks/useInventoryQueries';
import { StockOutFormData } from '@/app/(app)/inventory/types';

export function RepairRequestPartsUsage({ 
  requestId, 
  onComplete 
}: { 
  requestId: number;
  onComplete: () => void;
}) {
  const createStockOut = useCreateStockOut();
  const [selectedParts, setSelectedParts] = useState<Array<{
    vat_tu_id: number;
    so_luong: number;
    don_gia: number;
  }>>([]);
  
  const handleCompleteWithParts = async () => {
    if (selectedParts.length > 0) {
      const stockOutData: StockOutFormData = {
        kho_id: selectedWarehouseId, // from context
        loai_xuat: 'sua_chua',
        ngay_xuat: new Date().toISOString(),
        yeu_cau_sua_chua_id: requestId,
        line_items: selectedParts
      };
      
      await createStockOut.mutateAsync(stockOutData);
    }
    
    // Then complete the repair request
    await callRpc({
      fn: 'repair_request_update_status',
      args: { p_id: requestId, p_status: 'completed' }
    });
    
    onComplete();
  };
  
  return (
    <div>
      {/* Part selection UI */}
      <button onClick={handleCompleteWithParts}>
        Hoàn thành & Xuất kho
      </button>
    </div>
  );
}
```

---

## Validation Schemas (Zod)

```typescript
// src/app/(app)/inventory/_validations/schemas.ts

import { z } from 'zod';

export const partSchema = z.object({
  ma_vat_tu: z.string().min(1, 'Mã vật tư là bắt buộc'),
  ten_vat_tu: z.string().min(1, 'Tên vật tư là bắt buộc'),
  loai_vat_tu: z.string().optional(),
  don_vi_tinh: z.string().min(1, 'Đơn vị tính là bắt buộc'),
  gia_tham_chieu: z.number().min(0).optional(),
  ton_kho_toi_thieu: z.number().int().min(0).default(0),
  ton_kho_toi_da: z.number().int().min(0).optional(),
  barcode: z.string().optional()
});

export const stockInLineItemSchema = z.object({
  vat_tu_id: z.number().int().positive('Vui lòng chọn vật tư'),
  so_luong: z.number().int().positive('Số lượng phải > 0'),
  don_gia: z.number().min(0, 'Đơn giá không hợp lệ'),
  so_lo: z.string().optional(),
  han_su_dung: z.string().optional(),
  ghi_chu: z.string().optional()
});

export const stockInSchema = z.object({
  kho_id: z.number().int().positive('Vui lòng chọn kho'),
  nha_cung_cap: z.string().min(1, 'Nhà cung cấp là bắt buộc'),
  ngay_nhap: z.string(),
  so_hoa_don: z.string().optional(),
  ngay_hoa_don: z.string().optional(),
  ghi_chu: z.string().optional(),
  line_items: z.array(stockInLineItemSchema).min(1, 'Vui lòng thêm ít nhất 1 vật tư')
});

export const stockOutSchema = z.object({
  kho_id: z.number().int().positive('Vui lòng chọn kho'),
  loai_xuat: z.enum(['sua_chua', 'bao_tri', 'thay_the', 'khac']),
  ngay_xuat: z.string(),
  yeu_cau_sua_chua_id: z.number().int().positive().optional(),
  thiet_bi_id: z.number().int().positive().optional(),
  nguoi_nhan_id: z.number().int().positive().optional(),
  khoa_phong_nhan: z.string().optional(),
  ghi_chu: z.string().optional(),
  line_items: z.array(stockInLineItemSchema).min(1, 'Vui lòng thêm ít nhất 1 vật tư')
});
```

---

**End of Quick Reference**

Tài liệu này cung cấp code examples cụ thể để tham khảo khi implement inventory management system. Tất cả code đều tuân theo conventions của project QLTBYT Nam Phong.
