# Independent Technical Evaluation Report

**Evaluated Submission:** `Bai_lam_De_test_thuc_tap_sinh_Truong_XANH.md`  
**Reference Specification:** `Đề test thực tập sinh lập trình - Trường XANH.docx`  
**Estimated Total Score:** **80 / 100**

| Section | Max Points | Estimated Score | Deduction |
| :--- | :---: | :---: | :---: |
| Part 1 – Requirements Analysis | 40 | 32 | -8 |
| Part 2 – Design Review | 35 | 28 | -7 |
| Part 3 – Verification of AI Results | 15 | 12 | -3 |
| Part 4 – Explanation of Decisions | 10 | 8 | -2 |
| **Total** | **100** | **80** | **-20** |

---

## PART 1 – REQUIREMENTS ANALYSIS (32 / 40)

### What the Submission Did Well
- Accurately attributes statements to Cô Hạnh, Anh Phúc, and Thầy Sơn without fabricating quotes.
- Distinguishes true operational conflicts (5 vs. 6 periods/day, 6:00 AM emergency notice vs. 1-day advance notice) from priority mismatches (auto-scheduling vs. weekly substitute handling) and boundary ambiguities (substitute pay calculation vs. monthly substitute count).
- States MVP assumptions explicitly.

### Critique & Deductions

1. **Overlooked Requirements & Contradictions (-2 pts)**
   - **Row 6 of Section 1.1 is a poorly constructed catch-all:** It bundles Thầy Sơn's *"đừng xếp giáo viên có tiết trống giữa buổi"* together with Cô Hạnh's *"Trường có cả tiểu học và THCS, tổng khoảng 25 lớp"* and *"Phụ huynh phải xem được lịch học của con trên điện thoại"*. These are unrelated concerns.
   - **Missed constraint conflict:** The submission fails to analyze how *"no gap periods"* (Thầy Sơn) directly conflicts with *"6 periods/day"* (Anh Phúc) and morning/afternoon splits (e.g., whether "giữa buổi" means gaps within a single morning/afternoon session or also idle gaps between morning and afternoon shifts, and how hard that is to satisfy when staff are already short).
   - **Missed operational structure difference:** Primary school (Tiểu học) typically uses homeroom teachers teaching multiple core subjects in one fixed classroom, whereas secondary school (THCS) uses rotating subject teachers. Highlighting this explains *why* 25 classes across two levels cannot share one naive scheduling rule.

2. **Violating the Spirit of "Maximum 4 Questions" (-3 pts)**
   - The assignment states: *"Tối đa 4 câu bạn cần hỏi lại, hỏi ai."* Every single one of the 4 items in Section 1.2 packs **2 to 3 distinct questions** into one bullet:
     - Q1 asks about (a) 5 periods/day hard vs. soft, (b) no-gap-periods hard vs. soft, AND (c) waiving 1-day advance notice for 6 AM absences.
     - Q2 bundles (a) MVP scope (auto-scheduler vs. Excel import + substitute workflow) WITH (b) permission to track monthly substitute counts.
     - Q3 bundles (a) visiting teacher's grade level, (b) morning-only math strictness, AND (c) shared slots/rooms/teachers between Tiểu học and THCS.
     - Q4 bundles (a) login vs. public parent view AND (b) automated push notifications.
   - That is effectively **10 questions disguised as 4**. Additionally, Q1 omits **Thầy Sơn**, even though two of the rules being waived in Q1 came directly from him.

3. **Unrealistic / Over-scoped 4-Week MVP & Internal Inconsistency (-3 pts)**
   - **Over-scoped for a 4-week intern MVP:** Delivering (1) multi-entity CRUD, (2) a reliable multi-sheet Excel importer for ~25 messy school sheets, (3) multi-period conflict & soft-constraint warning engine, (4) substitute finder & daily override workflow, (5) monthly substitute reporting, (6) a mobile-friendly parent portal with change highlights, AND (7) Web/Email notifications + Zalo summary generator in 4 weeks is unrealistic for one intern.
   - **Unnecessary complexity / unsupported dependency:** Building an Excel parser for Anh Phúc's 25-sheet workbook (which likely has merged cells and inconsistent layouts) is high-risk in week 1–2; a simple structured CSV/template import or minimal manual entry would be safer if Excel layouts vary.
   - **Cross-section contradiction:** Section 1.3 includes **Email notifications** for teachers, yet the supplied `GiaoVien(maGV, hoTen, sdt, monDay)` schema in Part 2 has **no `email` field** (only `sdt`). The submission never flags or resolves this missing field.

---

## PART 2 – DESIGN REVIEW (28 / 35)

### What the Submission Did Well
- Issues 1–4 are genuine, high-impact defects directly provable from the provided schema and Python code, ranked cleanly from Critical to High:
  1. Ignoring `soTiet` in both `kiem_tra_trung` and `PRIMARY KEY (maLop, thu, tietBatDau)`.
  2. `giao_vien_nghi` blindly reassigning all lessons without checking substitute conflicts and destructively overwriting the weekly schedule.
  3. The self-comparison bug in `doi_phong` -> `kiem_tra_trung` (always returning `"Trùng giáo viên"`, making `doi_phong` silently fail).
  4. Missing DB-level `UNIQUE` constraints on teacher and room time slots, plus free-text `phong VARCHAR(20)`.

### Critique & Deductions

1. **Conflating Bugs with Missing Requirements / Design Improvements (-3 pts)**
   - **Issue 5 (`GiaoVien.monDay` lacks FK to `MonHoc` and lacks subject-qualification validation):** While `monDay` as an unnormalized column is a real schema design weakness (especially for multi-subject primary teachers), treating *"không kiểm tra giáo viên có dạy được môn `maMon` hay không khi phân công dạy thay"* as a **code/design bug** leans heavily into a **missing requirement / hypothetical improvement**. The interviews never stated a strict rule that substitutes must match the exact subject (when short-staffed at 6 AM, schools frequently assign any free teacher to supervise or cover).
   - **Issue 4 (mixed bug vs. enhancement):** Missing DB uniqueness constraints for teacher/room is a genuine data-integrity defect, and free-text `phong` is a real bug vector for `==` comparisons. However, adding `sucChua` to compare against `Lop.siSo` is a speculative improvement—no stakeholder mentioned room capacity issues.

2. **Genuine Bugs Overlooked in the Supplied Code & Schema (-2 pts)**
   By spending Issue 5 on a missing-requirement critique, the submission missed genuine defects observable directly in the code and schema:
   - **Empty / `None` room false-positive bug:** In `kiem_tra_trung`, `elif t["phong"] == moi["phong"]: return "Trùng phòng"`. If a class has no room assigned yet (`""` or `None`) or uses a generic outdoor location (e.g., PE), `kiem_tra_trung` falsely blocks scheduling as `"Trùng phòng"`.
   - **Early-return conflict masking (`if / elif / elif`):** Because `kiem_tra_trung` returns on the first matching condition inside the loop, if an entry has both a teacher conflict and a room conflict (either on the same record `t` or across different records in `lich`), the second conflict is hidden.
   - **Schema-to-code identifier mismatch:** `ThoiKhoaBieu` has composite `PRIMARY KEY (maLop, thu, tietBatDau)` and **no `ma` column**, while the Python code relies on `ma` (`tim_theo_ma(lich, ma)`) and uses inconsistent field names (`lop` vs `maLop`, `ma_gv` vs `maGV`). Consequently, the candidate's proposed fix for Issue 3 (`if t["ma"] == moi["ma"]: continue`) will fail with `KeyError` or false-skip if `moi` is a newly created entry without `ma`, or if rows come directly from the SQL table.
   - **Missing domain `CHECK` constraints:** `ThoiKhoaBieu` has no constraints preventing `soTiet <= 0` or invalid `thu` / `tietBatDau`.

3. **Incomplete / Under-specified Solutions (-2 pts)**
   - **Issue 1 fix:** Proposing a per-period slot table `(thu, tiet)` solves overlap uniqueness, but the submission does not explain how to keep multi-period blocks (`soTiet > 1`) linked together when updating or moving a lesson (otherwise changing a room or teacher could affect only 1 period of a 2-period block).
   - **Issue 2 fix:** Suggesting an override table with `(maGVGoc, maGVThay)` does not address that **a single absent teacher's day usually cannot be covered by one substitute** (`giao_vien_nghi(lich, ma_gv, ma_gv_thay)` accepts only one substitute for all missed classes). The fix should explicitly assign substitutes **per individual missed lesson/slot**, not per absent teacher.

---

## PART 3 – VERIFY AI-GENERATED RESULTS (12 / 15)

### What the Submission Did Well
- Logical 4-step workflow clearly separating: (1) input/parsing audit, (2) manual verification of the 4 reported pairs against the original sheets, (3) independent conflict detection using a flattened table + `COUNTIFS`/PivotTable, and (4) edge-case testing.
- Accurately incorporates the multi-sheet Excel context ("mỗi lớp một sheet") from Part 1.
- Strong FP/FN table addressing missing data, morning/afternoon ambiguity, multi-period lessons, and string formatting mismatches.

### Critique & Deductions

1. **Flawed Logic in the Duplicate-Record FN Example (-1.5 pts)**
   - The final row of the FP/FN table claims: *"Giáo vụ lỡ copy cùng một tiết vào hai ngày/sheet hoặc tạo dòng ẩn, nhưng AI dùng `drop_duplicates()` làm mất dấu vết lỗi dữ liệu gốc."*
   - **Technical flaw:** If a lesson is copy-pasted onto **two different days** (`Thứ 2` and `Thứ 3`), the rows are NOT identical, so `drop_duplicates()` would not drop them. Conversely, if an identical row was duplicated at the *exact same* `(Lớp, Thứ, Tiết)` and `drop_duplicates()` removed it, that cleans an accidental duplicate input rather than hiding a conflict between two distinct classes/teachers—whereas *failing* to deduplicate identical accidental copies causes a **False Positive** (self-conflict), not a False Negative! (The only real FN case would be deduplicating across rows ignoring `Lớp` or `Sheet`, which wasn't what was described.)

2. **Missing Edge Cases (-1.5 pts)**
   - **Hidden, summary, or backup sheets (False Positive):** Real school Excel files often contain extra sheets like `"TongHop"`, `"PhanCong"`, `"6A_backup"`, or hidden sheets. An AI script iterating over all workbook sheets will double-count those rows and report false conflicts. (The submission only considered the FN case of reading just the first sheet.)
   - **N-way conflicts (3+ entries colliding in one slot):** If 3 classes are scheduled into the same room at the same time, there are 3 conflict pairs (or a 3-way collision). Checking whether AI only reports pairs greedily or misses the 3rd colliding class was overlooked.
   - **Co-teaching / split-group cells:** Cells containing two teachers (e.g., `"Cô A / Thầy B"` for split English/IT groups) break exact string matching and cause missed conflicts for both teachers.
   - **Manual flattening risk:** Manually copying/flattening 25 separate Excel sheets and splitting merged multi-period rows by hand to run `COUNTIFS` is tedious and error-prone (human copy-paste mistakes can invalidate the audit). Using Power Query or a simple independent verification formula/script should be noted as safer.

---

## PART 4 – EXPLAIN YOUR DECISIONS (8 / 10)

### What the Submission Did Well
- Realistic, domain-specific architectural trade-off directly tied to Parts 1 and 2 (rejecting pre-generated daily rows for the whole semester in favor of a weekly master template + daily `ThayDoiLich` override table).
- Concise, honest engineering rationale covering both operational maintenance (mid-semester permanent changes) and reporting (monthly substitute statistics).

### Critique & Deductions

1. **One-Sided Trade-Off Analysis (-2 pts)**
   - The explanation highlights why AI's materialized daily model struggles with permanent mid-semester updates, **but fails to recognize the reciprocal flaw in the candidate's own chosen model**:
     - If you keep a single unversioned weekly master template (`ThoiKhoaBieu`) and edit it permanently mid-semester, you **retroactively corrupt past weeks' schedules** (making historical substitute reports or past attendance audits inaccurate unless the template includes effective date ranges `tuNgay` / `denNgay` or versioning).
     - Querying teacher availability for a given day becomes **more complex**, because the system must merge the weekly template, subtract cancelled/reassigned sessions from `ThayDoiLich`, and add incoming substitute assignments on that date—missing any one of those steps produces false availability or phantom conflicts.
   - Acknowledging the trade-off you inherit (not just why the AI's approach was flawed) is what separates a strong engineering justification from a convenient defense.

---

## Summary of Priority Fixes Before Finalizing

1. **Part 1:** Unbundle the compound questions into 4 genuinely single-focus questions; separate gap-period conflicts cleanly from mobile parent access; trim Email notifications (no `email` column in schema) and reduce Excel-import risk in the 4-week MVP.
2. **Part 2:** Replace or supplement Issue 5 with actual bugs in the code (empty/null `phong` false conflict, `if/elif` masking, DB-vs-code `ma` key mismatch); note per-slot substitution in Issue 2's fix and multi-period grouping in Issue 1's fix.
3. **Part 3:** Fix the inaccurate `drop_duplicates()` FN explanation; add hidden/summary sheet FPs, 3-way collisions, and split-teacher cells (`GV A / GV B`).
4. **Part 4:** Explicitly acknowledge the complexity trade-offs of the Weekly Template + Override Table design (effective date versioning + two-source availability queries).
