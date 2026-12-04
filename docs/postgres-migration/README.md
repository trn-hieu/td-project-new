# Chuyển td-project-be sang PostgreSQL 18

## Context
Backend `td-project-be` đang chạy trên MariaDB (prod); local và test dùng MySQL 8. Mục tiêu là chạy trên PostgreSQL 18. Ba subagent sonnet đã khảo sát entity, query và cấu hình. Các quyết định đã chốt:
- Hệ thống cũ đã ngưng, dữ liệu chuyển một lần.
- **Không sửa file nào trong `src/main/resources/db/migration`.** `flyway_schema_history` được chép sang Postgres cùng dữ liệu, nên Flyway coi 29 migration cũ là đã chạy. Migration mới từ nay viết bằng SQL Postgres.
- So sánh không phân biệt hoa thường và dấu dùng ICU nondeterministic collation.
- Cột thời gian dùng `timestamptz`. Java vẫn giữ `LocalDateTime` với nghĩa giờ UTC (phương án A).
- **Xóa mềm:** mọi cột `deleted` / `delete_flag` / `deleted_flag` thay bằng `deleted_at timestamptz` (NULL = còn hoạt động). Đã có tiền lệ: `LibraryDocument.deletedAt` + `findByDeletedAtIsNull…`.
- Mỗi task do một subagent **sonnet** làm trong worktree riêng (`isolation: "worktree"`). Mỗi task sở hữu một tập file không giao nhau.

### Quy mô xóa mềm (đã đếm)
- 55 entity: 16 cột `deleted`, 39 cột `delete_flag`. Kiểu Java: 29 `Integer deleteFlag`, 16 `Integer deleted`, 9 `String deleteFlag` (`"0"`).
- Khoảng 1.000 chỗ dùng trong 250 file main: model 59, service 92, repository 76, common 14, controller 3. Có 97 phương thức Spring Data suy ra từ tên có `DeleteFlag`/`Deleted`, và 179 file test liên quan.
- Index có cờ xóa (`idx_ap_request_deleted_status`, `idx_par_assignment_delete_flag`, `idx_aph_profile_status_deleted`) phải dựng lại ở bước chuyển dữ liệu.
- DTO **request** `FactorInput.deleted`, `SyntheticInput.deleted` là cờ hành động FE gửi lên ("đánh dấu xóa dòng này"). Đây là hợp đồng API với FE nên **giữ nguyên**, chỉ đổi phần lưu xuống DB.

## Hợp đồng chung (tài liệu này; mọi task tuân theo)
| Hạng mục | Quy ước |
|---|---|
| Xóa mềm: entity | Field `@Column(name = "deleted_at") private LocalDateTime deletedAt;`. Phương thức `isDeleted()`, `markDeleted(LocalDateTime now)` (gọi với `LocalDateTime.now(clock)`), `restore()`. Bỏ hằng `DELETE_FLAG_ACTIVE`, `NOT_DELETED`, `DELETED`… |
| Xóa mềm: `@SQLRestriction` | `"deleted_at IS NULL"` |
| Xóa mềm: Spring Data | `findByXAndDeleteFlag(x, ACTIVE)` / `…AndDeleted(…, NOT_DELETED)` / `…AndDeleteFlagOrDeleteFlagIsNull…` → `findByXAndDeletedAtIsNull(x)`: bỏ tham số cờ. Mọi task áp **đúng quy tắc đổi tên này**, nhờ vậy code gọi và repository khớp nhau khi gộp. Cờ bằng giá trị "đã xóa" → `…AndDeletedAtIsNotNull`. |
| Xóa mềm: JPQL / Criteria | `e.deleteFlag = :active` → `e.deletedAt IS NULL`; `cb.equal(root.get("deleteFlag"), 0)` → `cb.isNull(root.get("deletedAt"))`. Bỏ tham số tương ứng. |
| Xóa mềm: SQL native | `x.delete_flag = '0'`, `x.deleted = 0`, `(x.deleted = 0 OR x.deleted IS NULL)`, `x.delete_flag != 1`… → `x.deleted_at IS NULL`. Bỏ tham số `:notDeleted`/`:active`. Câu `UPDATE … SET delete_flag = 1` → `SET deleted_at = :now`. |
| Xóa mềm: test | Dữ liệu dựng bằng native INSERT dùng `deleted_at` (NULL hoặc `now()`). |
| Thời gian | `timestamptz`. Dữ liệu cũ là giờ UTC: `USING col AT TIME ZONE 'UTC'`. Đặt `hibernate.jdbc.time_zone=UTC` và session `TimeZone=UTC`. |
| `TINYINT(1)` ánh xạ Java Boolean | `boolean`; SQL dùng `TRUE`/`FALSE`. |
| Cờ chuỗi khác (`request_type`…) | `varchar`; SQL so với chuỗi (`'1'`). |
| 29 cột JSON: 11 cột gốc (`AppraisalReport` ×7, `AppraisalShipDescription` ×2, `AppraisalReportAsset.other_info`, `AppraisalAssetGroup.evaluation_result_json`) và 18 cột trước đây lưu `text` qua converter (`legal_documents` của `p_appraisal_request`/`m_appraisal_request`/`appraisal_certificate`/`appraisal_certificate_history`; 4 cột `*_details` của `compare_information` và `appraisal_group_compares`; `land_details_json`, `land_directions_json`, `actual_land_directions_json`, `land_price_json`; `control_compare_factor_labels.asset_types`; `audit_log.request_payload`) | `jsonb` + `@JdbcTypeCode(SqlTypes.JSON)`, ép trong `thanhdo.load`. SQL native đọc thành chuỗi phải `::text` (bắt buộc với `MAX`), ghi phải `CAST(? AS jsonb)`. JSON hỏng/chuỗi rỗng phải dọn trước (A8/A8b trong `verify.sql`). |
| Cột `text` lẫn JSON và chuỗi thường (`certificate_no`, `certificate_seri`) hoặc cần giữ nguyên từng ký tự (`appraisal_certificate_qr_code.json_data`) | Giữ `text`. Đọc trong SQL bằng `CASE WHEN col IS JSON THEN col::jsonb END`. |
| Collation | `vi_ci` (ICU `und-u-ks-level1`, nondeterministic). Chỉ gán cho cột văn bản người dùng tìm kiếm, **không** gán cho mã (`contract_id`, `branch`, `linked_branch`, token). |
| LIKE | Giữ `LIKE` + `LikePattern`, không thêm `ILIKE`/`lower()`. |
| Streaming | `org.hibernate.fetchSize` = `1000`, thay mọi `Integer.MIN_VALUE`. |
| Hàm | `GROUP_CONCAT` → `string_agg`; `DATE_FORMAT` → `to_char`; `IF` → `CASE`; `DATEDIFF` → hiệu hai `::date`; `REGEXP` → `~`; `SUBSTRING_INDEX` → `split_part`; `CAST AS CHAR/UNSIGNED/DECIMAL` → `::text/::bigint/::numeric` có `CASE` chặn; `JSON_*` → `jsonb_*`. `CONCAT` cần giữ NULL thì dùng `\|\|`. Tham số có thể null phải ép kiểu: `CAST(:x AS bigint) IS NULL`. |

## Các đợt và task

### Đợt 0: tôi làm, tuần tự
**T0. Chuẩn bị**
- Viết tài liệu này (repo chính `td-project-new`, `docs/postgres-migration/`).
- Sinh `docs/postgres-migration/ownership.md` bằng grep: liệt kê **mọi** file main/test có cấu trúc MySQL hoặc cờ xóa, và gán mỗi file cho đúng một task của đợt 2.
- Commit.

### Đợt 1: một subagent, tuần tự (mọi task sau dựa trên nó)
**T1. Entity và converter**
- **File sở hữu:** `model/entity/**`, `model/converter/**`, hai test H2 (`AppraisalAssignRepositoryH2Test`, `UpdateRequestRepositoryH2Test`).
- **Việc:**
  - 55 entity đổi sang `deletedAt` theo hợp đồng; 9 `@SQLRestriction` → `deleted_at IS NULL`.
  - Để code cũ vẫn compile trong đợt 2, giữ **shim tạm** `@Deprecated @Transient`: `getDeleteFlag()`/`getDeleted()` suy ra từ `deletedAt`, và `setDeleteFlag(v)`/`setDeleted(v)` (khác 0 → `markDeleted(now UTC)`, bằng 0 → `restore()`). Giữ cả các hằng cũ, cũng đánh dấu `@Deprecated`. Đợt 3 xóa toàn bộ shim.
  - Cột JSON → `jsonb` + `@JdbcTypeCode`; `LONGTEXT`/`MEDIUMTEXT` → `text`; bỏ `DATETIME(6)`.
  - Hai test H2 chuyển `MODE=PostgreSQL`.
- **Kiểm:** `./mvnw -q -DskipTests compile` xanh; chạy test H2 và test converter.

### Đợt 2: song song, mỗi task một subagent sonnet trong worktree riêng
Mỗi task: chỉ sửa file được gán trong `ownership.md`, kể cả test của các file đó. Áp hợp đồng chung, bao gồm bỏ mọi chỗ gọi shim xóa mềm trong file của mình. Không sửa `db/migration` và `model/entity`.

| Task | Phạm vi chính |
|---|---|
| **T2. Cấu hình** | `pom.xml` (driver `org.postgresql:postgresql`, `flyway-database-postgresql`), `application.properties` (URL `jdbc:postgresql://…/thanhdo?reWriteBatchedInserts=true&options=-c%20TimeZone=UTC%20-c%20lock_timeout=10s`, bỏ dialect, `hibernate.jdbc.time_zone=UTC`), `.env.example`, `deploy/README.md`, xóa `MySqlMariaDbDialect` và test của nó. |
| **T3. SQL VCB/TSSS/Định giá** | `VcbReportSql/Repository`, `TsssReportSql/Repository`, `ValuationReportSql/Repository` và service đọc chúng. Việc: `GROUP_CONCAT` (Vcb:63, 81 cần subquery), `JSON_*`, `DATE_FORMAT`, `COALESCE(rep.id::text, 'REQ_' \|\| r.id)`, `request_type = '2'`, fetch size, cờ xóa. |
| **T4. SQL công nợ/kế toán** | `Debt/Declaration/Business/ContractTracking/Surplus/CashCollector/AccountingReportSql`, `SurplusReportFilter`, các `*ReportRepository` và service tương ứng. Việc: `REGEXP`, `SUBSTRING_INDEX`, `CAST`, `JSON_ARRAYAGG/OBJECT`, `CONCAT` NULL, fetch size, cờ xóa. |
| **T5. SQL nghiệp vụ khác** | `DailyReportSql` (HAVING không dùng alias, `COUNT(*) FILTER`), `MonthlyReportRepository`, `MsbProfileRepository` (`CONVERT_TZ` → `now() AT TIME ZONE 'Asia/Ho_Chi_Minh'`, so chuỗi), `JuridicalReportRepository`, `AuditLogRepository` (`DELETE … LIMIT`), `AppraisalRequestViewHistoryRepository` (`ON CONFLICT DO NOTHING`), `CertificateReport`/`AppraisalProfileReport`/`BoardOfDirectorsReport`/`AppraisalAssetGroupRepository`, `RequestScopeSql`, `AppraisalRequestSpecs` và service tương ứng. |
| **T6. Tọa độ, tìm kiếm, audit** | `CoordinateSearchRepository`, `CompareInformationRepository` (haversine thay `ST_Distance_Sphere`), `EmployeeRepository` (bỏ `CONVERT(…, BINARY)`), `AppraisalCertificateRepository` (`JSON_SEARCH`), `AppraisalRecordRepository` (`split_part`), `AuditLogBatchWriter`, các test có `information_schema`/`DATABASE()`, cùng service tương ứng. |
| **T7a / T7b. Xóa mềm: repository JPQL và derived** | Các repository còn lại có cờ xóa (không thuộc T3–T6), cùng test. Phạm vi đúng theo danh sách trong `ownership.md`. |
| **T8a / T8b / T8c. Xóa mềm: service, common, controller, dto** | Các file `service/`, `common/`, `controller/`, `model/dto` còn lại có cờ xóa, chia ba theo danh sách trong `ownership.md` (70–78 file mỗi task, kể cả test). Gọi repository theo quy tắc đổi tên trong hợp đồng. |
| **T9. Script chuyển dữ liệu** | File mới `deploy/postgres/{README.md, thanhdo.load, post-load.sql, verify.sql}`, xem chi tiết bên dưới. |

**Chi tiết T9**
- pgloader chuyển MariaDB → Postgres, chép cả `flyway_schema_history`.
- Ép kiểu cột: `timestamptz` (`AT TIME ZONE 'UTC'`), `boolean`, `jsonb`/`text`. Ngày `0000-00-00` → NULL.
- **Xóa mềm:** với mọi cột `deleted`/`delete_flag`/`deleted_flag` trong `information_schema`, kể cả bảng không có entity:
  - `ADD deleted_at timestamptz`.
  - `UPDATE … SET deleted_at = <thời điểm cutover> WHERE flag IS NOT NULL AND flag::text <> '0'`.
  - `DROP COLUMN flag`.
  - Dựng lại các index/unique có cờ thành partial index `WHERE deleted_at IS NULL`.
- Collation `vi_ci` gán cho các cột tìm kiếm.
- Trigger thay `ON UPDATE CURRENT_TIMESTAMP`.
- Cột sinh `contract_seq/month/year` viết lại.
- UNIQUE cho `ON CONFLICT`.
- `setval` lại các identity.
- `verify.sql`:
  - đếm dòng từng bảng;
  - **trước khi chuyển**, liệt kê giá trị phân biệt của từng cột cờ để bắt giá trị lạ ngoài 0/1;
  - đối chiếu số dòng đang hoạt động trước và sau.
- Hàm `working_hours_accurate_8h`: chỉ viết khung PL/pgSQL kèm `TODO`. Mã nguồn nằm ở `td-project-legacy`, phiên này không truy cập được, cần bạn cung cấp.

### Đợt 3: tôi làm (có thể nhờ một subagent sửa lỗi), tuần tự
**T10. Gộp và dọn**
- Gộp các worktree vào nhánh backend.
- Xóa shim xóa mềm và hằng cũ trong entity; sửa lỗi compile còn lại.
- Rà còn sót, kết quả phải rỗng (trừ Javadoc):
  - `grep -rnE 'delete_flag|deleted_flag|DeleteFlag|deleteFlag|NOT_DELETED|DELETE_FLAG' src` — ngoại lệ: DTO request `FactorInput`/`SyntheticInput`.
  - `grep` các hàm MySQL đã liệt kê trong hợp đồng, cộng `MIN_VALUE`.
- Cập nhật `CLAUDE.md`:
  - PostgreSQL 18;
  - quy ước `vi_ci` thay quy ước `COLLATE`/MariaDB;
  - xóa mềm `deleted_at`;
  - fetch size 1000;
  - migration mới viết bằng SQL Postgres.
- Commit và push `claude/sweet-heisenberg-utm87r`, không tạo PR.

## Kiểm chứng
- **Mỗi task:**
  - `./mvnw -q -DskipTests compile` (shim giữ cho đợt 2 vẫn compile được);
  - test không cần DB của file mình sửa;
  - cú pháp SQL Postgres kiểm bằng `pglast` (script để trong scratchpad, không commit).
- **Đợt 3:**
  - compile sạch sau khi bỏ shim;
  - `./mvnw test` cho các test không cần DB;
  - grep rà còn sót như trên.
  - Lưu ý: phương thức Spring Data đặt sai tên chỉ báo lỗi lúc khởi động. Vì vậy chạy thêm một test `@DataJpaTest` H2 nạp toàn bộ repository để Spring Data kiểm tên.
- **Phần bạn làm trên máy có dữ liệu** (container này không có Docker hay DB thật):
  - chạy `deploy/postgres` lên một bản sao Postgres 18;
  - chạy `./mvnw test`, gồm 86 test `@MysqlDataJpaTest`;
  - so số liệu các báo cáo chính giữa MariaDB và Postgres.
