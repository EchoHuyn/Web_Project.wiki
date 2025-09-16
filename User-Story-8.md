# Sprint Meeting 4:

# Chương 2 – Laravel Web App (Module 2: **Database**)
Nguồn: Coursera – *Laravel Framework and PHP (Khóa 1)*

---

## 0) Mục tiêu học
- Hiểu **kết nối DB**, **Migration** (quản lý schema như mã nguồn), **Seeder/Factory** (dữ liệu mẫu), **Eloquent ORM** (Model, Quan hệ, Truy vấn, Transaction, Soft Deletes, Casting).
- Biết **tránh lỗi thường gặp**: N+1, mass assignment, rollback trên production, thiếu index/khóa ngoại.

---

## 1) Cấu hình Database (trọng tâm)
- File `.env`: `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`.
- `config/database.php`: nhiều kết nối; mặc định `mysql`.
- **Lưu ý**
  - Không commit `.env` thật; dùng `.env.example`.
  - Dùng `php artisan config:cache` khi deploy.
  - Đồng bộ charset/collation (`utf8mb4_unicode_ci`) để lưu emoji, đa ngôn ngữ.
  - Sử dụng **timezone** thống nhất (DB và app) để tránh lệch `created_at/updated_at`.

---

## 2) Migration (2.4.1) – Trọng tâm & Lưu ý
- **Tư duy**: mỗi thay đổi schema = 1 migration; `up()` tạo/sửa, `down()` đảo ngược.
- **Lệnh cốt lõi**
  - `php artisan make:migration create_products_table`
  - `php artisan migrate` / `migrate:rollback` / `migrate:refresh` / `migrate:fresh --seed`
  - `php artisan migrate:status` (theo dõi trạng thái)
- **Khai báo bảng/cột phổ biến**
  - `id()` (bigint), `foreignId()->constrained()->cascadeOnDelete()`
  - `string`, `text`, `integer`, `boolean`, `decimal(10,2)`, `timestampTz`, `json`
  - `timestamps()`, `softDeletes()`
  - Index: `unique()`, `index()`, **composite index** qua `->index(['col1','col2'])`
- **Khóa ngoại & toàn vẹn dữ liệu**
  - Đặt **kiểu** cột FK trùng với PK (thường `unsignedBigInteger`/`foreignId`).
  - Chọn quy tắc `cascadeOnDelete`, `restrictOnDelete` phù hợp nghiệp vụ.
- **Đổi/sửa cột**
  - Cần gói `doctrine/dbal` cho `change()`; cân nhắc tạo migration mới **không phá hủy dữ liệu**.
- **Môi trường**
  - `migrate:fresh` chỉ dùng **dev/test** (xóa toàn bộ bảng).
  - Trên **production**: backup trước khi migrate; tránh rollback hàng loạt.
- **Thiết kế thực tiễn**
  - Đặt mặc định hợp lý (`default(0)`, `nullable()` khi cần).
  - Tạo **index** cho cột hay `WHERE/JOIN/ORDER BY` (giảm full scan).
  - Dùng `enum` cẩn trọng; có thể thay bằng `string` + **check constraint** hoặc bảng tra cứu.

---

## 3) Seeder & Factory (bổ trợ Migration)
- `php artisan make:seeder`, `make:factory`, chạy bằng `db:seed` hoặc `migrate --seed`.
- **Factory** sinh dữ liệu giả (Faker, có thể set locale `vi_VN`).
- **Lưu ý**: seed **độc lập môi trường**; không seed dữ liệu nhạy cảm trên production.

---

## 4) Eloquent ORM (2.4.2) – Trọng tâm lớn
### 4.1 Model cơ bản
- Thuộc tính quan trọng: `$table`, `$primaryKey`, `$incrementing`, `$keyType`, `$fillable`/`$guarded`, `$casts`, `$hidden`, `$appends`, `public $timestamps = true`.
- **Mass Assignment**: chỉ mở `fillable` những cột an toàn; dùng `request()->validate()` trước khi `Model::create($data)`.
- **Casting**: `boolean`, `datetime`, `json`, `encrypted` (khi cần bảo mật).

### 4.2 CRUD & Mẫu dùng hay gặp
- Tạo: `Model::create([...])`, hoặc `$m = new Model; $m->fill(...)->save();`
- Đọc: `Model::find($id)`, `firstOrFail()`, `where()->first()`
- Cập nhật: `$model->update([...])`, `updateOrCreate([...keys...],[...values...])`
- Xóa: `$model->delete()`, `forceDelete()` khi dùng soft deletes
- **Lưu ý**: phân biệt `update()` (trên query) vs `save()` (trên instance, có event).

### 4.3 Quan hệ (định nghĩa đúng là chìa khóa)
- Kiểu quan hệ: `hasOne/hasMany/belongsTo/belongsToMany`, đa hình `morphOne/morphMany/morphToMany`.
- **Đặt tên & khóa**
  - FK mặc định: `snake_case(model)_id` (có thể tuỳ biến).
  - Bảng pivot mặc định: số nhiều theo alpha, vd. `product_user`.
  - Pivot: dùng `withPivot('qty')`, `withTimestamps()`, thao tác `attach/sync/syncWithoutDetaching/toggle`.
- **Lưu ý hiệu năng**
  - Tránh **N+1**: luôn `->with(['relation', 'relation.nested'])`.
  - Lọc trong eager: `->with(['items' => fn($q) => $q->where('status', 'active')])`.

### 4.4 Truy vấn & Tối ưu
- Chọn cột cần thiết: `select('id','name')`.
- Phân trang: `paginate(15)` (đếm tổng) vs `simplePaginate(15)` (nhanh hơn).
- **Scope**
  - Local: `scopeActive($q)` ⇒ `Model::active()`
  - Global: áp vào mọi truy vấn (cẩn trọng khi filter admin).
- Chia nhỏ kết quả lớn: `chunk(1000, fn($rows) => ...)` hoặc `cursor()` (stream).
- Điều kiện quan hệ: `whereHas/doesntHave/whereRelation`.
- **Raw query** khi cần: `DB::raw`, nhưng tránh lạm dụng để giữ an toàn & testability.

### 4.5 Transaction & Khoá (an toàn dữ liệu)
- Dùng `DB::transaction(fn() => { ... })` cho thao tác nhiều bảng.
- Khóa bi quan: `->lockForUpdate()` trong transaction để tránh ghi cạnh tranh.
- **Lưu ý**: luôn xử lý ngoại lệ; transaction tự rollback khi throw.

### 4.6 Soft Deletes & Audit
- `use SoftDeletes;` + cột `deleted_at`.
- Truy vấn: `withTrashed()`, `onlyTrashed()`, `restore()`.
- **Lưu ý**: xác định nghiệp vụ xóa mềm hay xóa cứng; cân nhắc bảng **audit**/log khi cần.

### 4.7 Accessor/Mutator & Attribute Object
- Chuẩn mới: `protected function price(): Attribute { return Attribute::make(get: fn($v)=>..., set: fn($v)=>...); }`
- Dùng cho chuẩn hóa dữ liệu, format hiển thị, mã hóa/giải mã.

---

## 5) Những lỗi thường gặp & cách tránh
- **N+1**: quên `with()` trên list ⇒ tăng truy vấn; khắc phục bằng eager loading.
- **Mass assignment**: mở `$guarded = [];` vô tội vạ ⇒ rủi ro bảo mật; hãy dùng `$fillable`.
- **Thiếu index**: `WHERE`/`JOIN` chậm; thêm index & kiểm tra `EXPLAIN` (khi có quyền).
- **Rollback production**: có thể mất schema/data; luôn **backup** và dùng migration an toàn.
- **Sai kiểu FK**: `bigIncrements` ↔ `unsignedBigInteger` không khớp; dùng `foreignId()->constrained()`.
- **Đổi cột không DBAL**: thiếu `doctrine/dbal` ⇒ lỗi `change()`; cài bổ sung.
- **Timezone**: chênh lệch `created_at`; đồng bộ `app.timezone` & DB.

---

## 6) Trọng tâm ôn tập nhanh (phỏng vấn/thực chiến)
- **Migration**: viết đúng FK + index + chiến lược thay đổi schema an toàn.
- **Eloquent**: quan hệ, tránh N+1, `with()` nâng cao (ràng lọc, đếm `withCount()`).
- **Mass assignment & Validation**: `FormRequest` + `$fillable`.
- **Transaction**: khi ghi nhiều bảng; hiểu `lockForUpdate`.
- **Soft deletes**: quy trình `delete/restore/forceDelete`.
- **Pagination & hiệu năng**: `simplePaginate`, `select` có mục tiêu, `chunk/cursor`.

---

## 7) Bài tập thực hành gợi ý
- Tạo bảng `users`, `products`, `orders`, `order_items` (FK, index, `softDeletes`).
- Định nghĩa quan hệ: `User hasMany Order`, `Order belongsTo User`, `Order hasMany OrderItem`, `OrderItem belongsTo Product`, `Product belongsToMany Order through OrderItem`.
- Seed 100 `users`, 200 `products`, 500 `orders` + `order_items` ngẫu nhiên.
- Viết truy vấn:
  - Liệt kê 20 đơn mới nhất **kèm** user & items (`with('user','items.product')`) và `paginate`.
  - Top 10 sản phẩm bán chạy (`withCount('orders')` hoặc sum `order_items.qty`).
  - Đặt hàng trong `DB::transaction()`; giảm tồn kho `lockForUpdate()`.

---
