# 劉皇發中學 · 學校行政系統

獨立的學校行政系統（**與** [lwfss-timetable](https://tlc-cmyk.github.io/lwfss-timetable/) **分開**）。

- **雲端資料庫**：Supabase 免費專案 `lwfss-school-admin`（Postgres）
- **本機備份**：SQLite `db/school.db`（離線備份／匯入快取，**不要刪除**）
- **網站**：靜態 HTML/CSS/JS，GitHub Pages（`docs/`）
- **登入**：Supabase Auth 的 Google provider，只接受 `@g.lwfss.edu.hk`
- **模組**：主頁 sticky 頂卡＋功能欄；個人備忘錄；**ICT 題庫**（登入後練習官方樣本／練習卷選擇題）；約開會（共同空堂）；搵課室（空課室）；會員付費（stub／coming Zoom）；下方面板跟 tab 轉（預設時間表）；教師時間表查詢；**班主任**（1A–6D 網格＋撳開課表；非班主任）；座位表；文件遞交清單及校務會議（教職員）

學校：世界龍岡學校劉皇發中學（LWFSS）  
維護：IT Coordinator（曹立翔 / TLC）  
組織：LWFSS

Pages：<https://tlc-cmyk.github.io/lwfss-school-admin/>

---

## Supabase 專案

| 項目 | 值 |
|------|----|
| 名稱 | `lwfss-school-admin` |
| Project ref | `edausixxdclhonkrdzqg` |
| API URL | `https://edausixxdclhonkrdzqg.supabase.co` |
| 區域 | `ap-southeast-1` |
| 資料表 | `teachers`（65）、`lessons`（1920）、`meta`、`staff`（75）、`staff_deadlines`（92）、`cycle_days`（67）、`calendar_events`（~290）、`assembly_by_day`（10）、`duty_roster`（187）、`weekly_assemblies`（16）、`morning_assemblies`、`morning_assembly_items`、`gate_attendance`、`students`（755）、`student_groups`（2542）、`class_teachers`（49）、`seating_charts`、`personal_memos`、`ict_quiz_papers`／`ict_quiz_questions`／`ict_quiz_assets`、`subject_choice_subjects`／`subject_choice_rounds`／`subject_choice_submissions` |

前端只用 **anon key**（寫在 `docs/js/config.js`）。這把鑰匙是公開的。  
真正的限制是 **RLS**，不是把 anon key 藏起來。

### RLS（只限學校網域讀取）

三張表都已啟用 RLS。現有政策只有 SELECT（`polcmd = r`），角色 `authenticated`：

- `school_read_teachers`
- `school_read_lessons`
- `school_read_meta`
- `school_read_staff`
- `school_read_cycle_days` / `school_read_calendar_events` / `school_read_assembly_by_day` / `school_read_duty_roster` / `school_read_weekly_assemblies` / `school_read_morning_assemblies`／`school_read_morning_assembly_items`（本校 `@g.lwfss.edu.hk`）；`morning_assemblies` 寫入：`staff_insert/update/delete_morning_assemblies`（`is_staff()`）；`gate_attendance`（今日拍卡／eClass 閘口）：本校讀、`is_staff()` 寫（與 `class_attendance` 課堂點名分開）
- `staff_deadlines`：教職員（`public.staff` 名單）可 SELECT；另有 INSERT／UPDATE／DELETE（見 `db/staff_deadlines_write.sql`），主頁「文件／會議」表單寫入後會刷新頂卡今日事項／日曆
- `staff_deadlines` Sheet 同步：Google Sheet「文件期限」係 source of truth；定時／手動同步見 `scripts/sync_staff_deadlines_from_sheet.md`
- `duty_roster` Sheet 同步：Google Sheet「老師當值／值日表」係 source of truth；定時／手動同步見 `scripts/sync_duty_roster_from_sheet.md`
- `weekly_assemblies` Sheet 同步：Google Sheet「2627年度週會編排總表」係 source of truth；定時／手動同步見 `scripts/sync_weekly_assemblies_from_sheet.md`（唔好同 `assembly_by_day` 早會撈亂；時段＝Day 8 · P6–P7）
- `school_read_students` / `school_read_student_groups` / `school_read_class_teachers`（本校 `@g.lwfss.edu.hk`）
- `staff_read_staff_deadlines`（**僅** `staff` 表內電郵可 SELECT）
- `seating_charts_*`（教職員：INSERT／UPDATE 僅 `owner_email`＝自己 **且** 任教該 `scope`（整班／科目分組／合班 token）；layout 學生必須屬該範圍；DELETE 僅 owner；SELECT 自己或任教同 scope）
- `personal_memos_*`（任何已登入 `@g.lwfss.edu.hk`：SELECT／INSERT／UPDATE／DELETE **僅** `owner_email`＝JWT email；複合鍵 `owner_email`＋`memo_date`，每日一列）
- `ict_quiz_papers_select`／`ict_quiz_questions_select`／`ict_quiz_assets_select`（任何已登入 `@g.lwfss.edu.hk`：**只** SELECT；anon 無授權。官方試題、答案、附圖同 Paper 1 PDF 只放喺資料庫，唔寫入公開嘅 `docs/`）

- `subject_choice_subjects_select`／`subject_choice_rounds_select`（本校 `@g.lwfss.edu.hk` 可讀科目目錄同回合設定）；`subject_choice_rounds` 寫入僅 `is_staff()`（改選限期、關閉表格）
- `subject_choice_submissions_*`：學生只可 SELECT／INSERT／UPDATE **自己**嘅提交（`owner_email`＝JWT email），而且只有回合未關閉、未過限期先可以寫入；教職員可 SELECT 全部提交、刪除錯誤提交，並設定限期／鎖定。學生互不可見其他人嘅優次。anon 無授權

條件（約）：

```sql
COALESCE(auth.jwt() ->> 'email', '') ILIKE '%@g.lwfss.edu.hk'
```

時間表／學生等讀取表只有 SELECT 政策；`seating_charts` 另有教職員 INSERT／UPDATE／DELETE（僅 owner）；`personal_memos` 有本校帳戶 CRUD（僅自己）。未登入或非本校電郵讀唔到列（實測 anon key 查 `teachers` 回傳 `[]`）。  
**不要**把 `service_role` key 或 Google Client Secret 放進這個倉庫。

### 主頁（登入後 · sticky 頂卡＋功能欄，唔顯示校網）

設計原則：**頂部資訊卡同功能欄永遠保留**（sticky），唔顯示校徽／校名／「學校行政系統」品牌 header；mobile-first，視窗 ≥ 900px（或頂欄「電腦版」）自動切換桌上電腦佈局（左側功能選單＋右側內容，同一 URL／同一 Supabase，無第二個資料庫）。**只有下方面板**跟住功能欄 tab 轉，唔 remount 頂卡／功能欄。電腦版解決手機橫向功能欄隱藏捲軸、同事用滑鼠撳唔到後面分頁嘅問題。

1. **單一頂卡（sticky）**：日期＋香港即時時間＋Day N＋狀態 chip＋姓名（＋短碼）＋今日事項＋改日期／登出；第三行＝**個人備忘**（只顯示目前瀏覽日期嘅自己備忘，無編輯）。唔再堆疊校網 header、今日卡、事項卡三層。
2. **早會**：按當日 `cycle_days.cycle_day` 對應 `assembly_by_day`；顯示「早會：…」；升國旗日（DAY2／DAY7）加「· 升國旗」。頂欄只顯示此循環日預設，不受當日 `morning_assembly_items` 預約或 `morning_assemblies` 場地更改影響。無循環日（因而無預設主題）則隱藏。教職員功能欄「早會」每日可加多項宣布（輸入＋「增加」），可拖拉排序；資料在 `morning_assembly_items`（`docs/js/morning-assemblies.js`）。頂欄：無循環日時若 `calendar_events.event_type=exam`／標題含「統測」則顯示「統測」並用一般藍（非假期紅）；真正 `holiday`（公眾假期、聖誕、農曆新年、復活節、旅行翌日假期等）才用假期樣式。OLE `ole_fridays` special／off 只取消 P8，不驅動假期 chrome。
3. **值日**：按瀏覽日期讀 `duty_roster`；頂欄顯示「值日：T1 · T2」；無當日值日則隱藏；登入短碼若為值日老師會輕微標示。
3b. **周會**：按瀏覽日期讀 `weekly_assemblies`（有日期嘅全校周會）；頂欄顯示「周會：主題 · P6–P7」；若當日係循環日 Day 8 但 Sheet 無該日，仍提示「Day 8 時段 · P6–P7」。今日事項會加入周會列。功能欄「Day8 周會」以按月時間軸卡片顯示全年編排（下次／今日摘要、合併同級活動、可按級別篩選）。與頂欄「早會」（`assembly_by_day`）分開。
3. **今日事項**：優先當日 `calendar_events`（校曆備註／活動／假期／考試，含「關愛月」等；種子見 `db/seed_calendar_events.sql`），再補最多合共 3 條今日 `staff_deadlines`；頂卡內白底 inset、**單行省略**。當日**未有真 DB 資料就唔顯示**。
4. **功能欄（sticky tabs）**：時間表（預設）／**選科**／班別／課室／**班主任**／**座位表**／文件／會議／即時空堂／**搵課室**／**備忘**／**ICT 題庫**／約開會／**今日拍卡**／**會員付費**（stub）。切換只換下方面板。本系統只供教職員使用；學生會在登入網關被拒絕並引導至學生app。
5. **下方面板**：預設＝D1–D10 選擇器＋教師下拉＋節卡（P1…；其間插入一般／BF 鐘聲嘅緊湊 早會／小息／午膳列；時間、現正節／休息 highlight、細倒數依選取／今日循環日揀 BF 或一般）；鐘聲類型已喺頂卡 Day N 顯示，唔再喺面板重複標「一般／BF上課時間」或教師姓名塊。**班別／課室** tab＝同一套 D1–D10（與教師時間表共用 `selectedDay`）＋班別（1A–6D）或課室選擇，按 `lessons` 過濾當日課節（教職員可用；學生稍後）。**文件／會議** tab 嵌入 `staff_deadlines` 清單（即將到期／全年、按月分組；教職員專用，學生見友善提示）；**班主任** tab＝按 `class_teachers`（2026-2027）顯示 1A–6D 班主任網格（代碼＋中文名）；撳有時間表嘅老師會切去時間表 tab（代碼別名 LTTJ→LTTT、WWKF→WWK、GG→NET、CKHC→CKH）；底部列教學職中嘅非班主任（`docs/js/form-teachers.js`）；**Day8 周會** tab＝按月時間軸卡片（下次／今日摘要、合併同級活動、可篩中一至中六；`docs/js/weekly-assemblies.js`）；**今日拍卡** tab＝上載 eClass「完整拍卡紀錄」原始數據（UTF-16／UTF-8 TSV），顯示今日已到／未拍卡（對照 `students` 名單）；資料存 `gate_attendance` 供教職員共享（`docs/js/attendance.js`＋`gate-attendance.js`）；**我的課堂** 只按 `class_code|class_no` 顯示閘口拍卡狀態（拍 HH:MM／遲拍≥08:15／未拍），無老師手動點名；**座位表** tab＝教職員為任教／班主任班編座位格（拖曳或點選學生入座）、儲存至 `seating_charts`、瀏覽器列印／另存 PDF（`docs/js/seating.js`）；**即時空堂** tab＝按香港時間＋今日循環日＋一般／BF 鐘聲（Day 5／10＝BF）判斷現正節，列出該節 `lessons` 無課之教師（`short_name`＋`name`；教職員專用）；**備忘** tab＝揀日期、編輯／儲存／刪除當日個人備忘（`personal_memos`）；**搵課室** tab＝揀循環日 D1–D10＋**多選節次**（可同時揀 P1…P7／P8；「全部」＝全選／清除），搵各選節皆空嘅課室（連續可用＝交集；優先普通課室如 301；略過操場；課室名單由時間表推導，無獨立 rooms 表；`docs/js/find-room.js`）；**約開會** tab＝揀 2–8 位同事（`teachers`），按 `lessons`／時間表計 **共同空堂**（單日 D1–D10 或全日週），每節建議可用課室（該節無人用；優先普通課室如 301；`docs/js/meet.js`）。Day 5／10 用 BF 鐘聲，其餘循環日用一般。

Auth 繼續喺 `document` 派 `schooladmin:authed`；只有教職員先會進入系統；前端只用 anon key，**唔用** `service_role`。

### 身分：只準教職員登入

只有 `@g.lwfss.edu.hk` Google 帳戶可以嘗試登入。登入後前端以電郵查 `staff` 表：

- **在職員名單，且 `is_teaching_staff` 不是 false** → 進入教職員介面
- **不在名單，或 `is_teaching_staff` 為 false** → 登出，並在網關提示「此系統只供教職員使用。學生請使用學生app。」（連結至 [學生app](https://tlc-cmyk.github.io/lwfss-student-app/)）
- **查詢職員名單失敗（網絡／API 錯誤）** → 不進入系統，亦不誤判為非教職員；提示「無法確認教職員身分，請稍後再試。」
- **外網域帳戶** → 拒絕登入

結構見 `db/staff.sql`；種子資料來自「2627職員名單」Google Sheet（另加 IT 主任 `tlc@g.lwfss.edu.hk`）。學生填選科請用學生app；本系統不接受學生提交。

以下四個分頁只供 IT 主任 `tlc@g.lwfss.edu.hk` 使用（電郵全小寫比對）：**選科**、**ICT 題庫**、**今日拍卡**、**日曆**（功能欄的通勝日曆分頁，不是頂欄的日曆事項／天氣／早會／值日）。其他教職員登入後看不到這些分頁，直接開啟 `#subject-choice`、`#ict-quiz`、`#gate-att`、`#almanac` 亦會被帶回時間表。「我的課堂」仍可讀 `gate_attendance` 顯示閘口拍卡狀態。

### 學生資料庫（2026-2027）

| 表 | 列數 | 說明 |
|----|------|------|
| `students` | 755 | 班別 `class_code`＋學號 `class_no`；英／中文姓名、性別、社；`email` 可空 |
| `student_groups` | 2542 | S2–S6 科目分組（含教師 shortcode）；S4 兩份 xls 已去重 |
| `class_teachers` | 49 | 各班班主任 shortcode（來自 `staff.class_teacher`） |

結構／RLS：`db/students.sql`；種子：`db/seed_students.sql`（由 `scripts/parse_students.py` 從班名單 xlsx＋分組 xls 產生）。

### 座位表（2026-2027）

| 表 | 說明 |
|----|------|
| `seating_charts` | 教師自有座位表：`scope_kind`（`class`／`group`／`split`）、`class_code`、`form`／`subject`／`group_name`、`owner_email`、`title`、`rows`／`cols`、JSON `layout` |

DDL／RLS：`db/seating_charts.sql`（只可為自己任教班／分組建表；layout 學生必須屬該範圍）。前端：功能欄「座位表」→ **若老師喺 `student_groups`（Excel 分組名單）有列，只顯示嗰啲分組**（例如 TLC：S4 ICT／S5 MATH／S6 MATH）；班主任先另加整班；冇分組先用時間表整班／合班 → 編格 → 儲存；「匯出 PDF」列印預覽。

### 個人備忘錄

| 表 | 說明 |
|----|------|
| `personal_memos` | 每人每日一列：`owner_email`＋`memo_date`（複合 PK）、`body`、`updated_at` |

DDL／RLS：`db/personal_memos.sql`（SELECT／INSERT／UPDATE／DELETE 僅 `owner_email`＝JWT email；本校 `@g.lwfss.edu.hk`）。前端：sticky 頂卡第三行**只顯示**目前瀏覽日期嘅備忘摘要；功能欄「備忘」面板揀日期編輯／儲存，下方「已寫備忘」清單列每則右側有**更新**（載入編輯）／**刪除**（`docs/js/personal-memo.js`）。此功能僅供已登入教職員使用。

### ICT 題庫（HKDSE 選擇題練習）

登入後，只有 IT 主任（`tlc@g.lwfss.edu.hk`）可以喺功能欄開「ICT 題庫」，練習考評局《資訊及通訊科技》樣本試卷 Paper 1 甲部（20 題）同練習卷 Paper 1 甲部（40 題，2012）。撳 A–D 後即時標示對錯，正確選項綠色、錯誤紅色；可用上一題／下一題同跳題。作答進度存在該帳戶喺呢部裝置嘅瀏覽器。

題幹、選項、官方答案、附圖同兩份中文試卷一 PDF **只存放喺 Supabase**（`ict_quiz_papers`／`ict_quiz_questions`／`ict_quiz_assets`），前端 `docs/js/ict-quiz.js` 要以 `tlc@g.lwfss.edu.hk` 登入先會向資料庫取題（RLS 亦只准此帳戶 SELECT）。公開倉庫唔包含試題內容，亦唔好把官方 PDF 放到 `docs/papers/` 或公開 GitHub Pages。

結構見 `db/ict_quiz.sql`。若要重新匯入，用本機私人題庫目錄（含 `js/data.js`、`images/`、`papers/`）跑 `scripts/seed_ict_quiz.py`（需 `SUPABASE_SERVICE_ROLE_KEY`，唔好把 key 或試題檔提交到呢個倉庫）。試題及評卷參考版權屬香港考試及評核局，僅供本校已登入師生校本練習。


### 中三選科系統（中三升中四）

學生填表已改為獨立的 [學生app](https://tlc-cmyk.github.io/lwfss-student-app/)（倉庫：`tlc-cmyk/lwfss-student-app`）。學校行政系統只負責教職員管理，避免兩邊重複提交。

2026-2027 學年中三學生用學校 Google 帳戶（`@g.lwfss.edu.hk`）登入**學生app**後，為 X1／X2／X3 共 23 科填上不重複的優次 1–23，並必須選擇「希望中四修讀數學科必修部份的語言」（中文修讀／英文修讀）。IT 主任在本系統功能欄「選科」查看已提交／未提交名單、各科第一志願人數、匯出 CSV，以及設定改選限期（香港時間）或關閉表格；頁面亦顯示學生app連結以便轉發。學生若開啟本行政系統並登入，會被拒絕進入並引導至學生app。限期過後或老師關閉表格後，學生在學生app仍可查看已提交選擇，但不能再更改。

| 表 | 說明 |
|----|------|
| `subject_choice_subjects` | 23 個選修科目目錄（代碼、組別 X1/X2/X3，其中 X3 9 科；顯示名稱、是否 ApL、中／英文班標註） |
| `subject_choice_rounds` | 每年一列：標題、是否關閉、改選限期 `deadline`（timestamptz，畫面以香港時間顯示） |
| `subject_choice_submissions` | 每名學生每年一列：登入電郵、班別／學號、數學科必修部份修讀語言、`ranks` JSON（23 個不重複優次；1–21 循環 X1/X2/X3，22–23 為 X3） |

DDL／RLS：`db/subject_choice.sql`（兩套前端共用同一專案）。本系統前端：`docs/js/subject-choice.js`（教職員管理）。學生填表前端在學生app。寫入另有資料庫觸發器核對 1–23 不重複及組別循環規則、必須選數學科必修部份修讀語言、班別學號必須對得上 2026-2027 中三名單，並在限期過後或鎖定後拒絕學生更新。

學生名單的學校 Google 電郵已補上 `students.email`（2026-2027）。學生登入學生app後，若電郵與名單相符，會自動確認班別與姓名，無需再選班別／學號；沒有對應電郵時仍可手動選擇並確認。提交列以登入電郵＋班別＋學號保存。

Supabase Authentication → URL Configuration 的 Redirect URLs 須同時允許學生app，例如 `https://tlc-cmyk.github.io/lwfss-student-app/**`（以及本機預覽 `http://localhost:8080/**`），否則學生登入後無法導回。

### 約開會（共同空堂）

教職員功能欄「約開會」：揀 **2–8** 位同事（`teachers` 短碼＋中文名），計出大家在選定 **單日（D1–D10）** 或 **全日週** 的 **共同空堂**（各人該節皆無 `lessons`／時間表課）。每節另建議 **可用課室**（該 Day＋節在 `lessons` 無人使用；優先普通課室如 301／506，其次其他室內室，略過操場；每節最多約 4 個）。節次時間跟一般／BF 鐘聲（Day 5／10＝BF，含第 8 節）。純前端計算，無新資料表。實作：`docs/js/meet.js`。

### 搵課室（空課室）

教職員功能欄「搵課室」：揀 **循環日 D1–D10** 同 **多選節次**（P1…；Day 5／10 另有 P8；「全部」一掣全選／清除），睇邊間課室喺**已選每一節**都 **無人使用**（交集＝連續可用；方便設備壞咗要調／連堂）。課室宇宙由時間表 `lessons`／教師 schedule 推導（唔另建 rooms 表）；優先普通數字課室（301、506…），其次特別室，略過操場／室外。單節時可切換「顯示使用中」；兩節或以上顯示「連續空課室」清單同可連續使用間數（已選節次非連續時仍計交集並輕提示）。預設 Day＝今日循環日（若知），節次＝若正睇今日且現正上課節則該節，否則全日各節已選。純前端、只讀。實作：`docs/js/find-room.js`。

---

## 目錄結構

```
school-admin/
├── db/
│   ├── schema.sql          # 本機 SQLite 結構（與雲端欄位對應）
│   ├── staff.sql           # 雲端 staff 允許名單 DDL
│   ├── seed_staff.sql      # staff upsert 種子
│   ├── calendar_staff_deadlines.sql  # calendar_events / cycle_days / staff_deadlines
│   ├── seed_staff_deadlines.sql
│   ├── seed_cycle_days.sql
│   ├── assembly_by_day.sql # 早會日程（Day 1–10）
│   ├── seed_assembly_by_day.sql
│   ├── duty_roster.sql     # 值日老師（按日期）
│   ├── seed_duty_roster.sql
│   ├── weekly_assemblies.sql # 周會編排（按日期；Day 8 · P6–P7）
│   ├── seed_weekly_assemblies.sql
│   ├── morning_assemblies.sql # 早會日期列（場地等）
│   ├── morning_assembly_items.sql # 早會宣布事項（每日多項）
│   ├── gate_attendance.sql # 今日拍卡（eClass 閘口紀錄）
│   ├── students.sql        # students / student_groups / class_teachers DDL+RLS
│   ├── seed_students.sql   # 2026-2027 學生＋分組種子
│   ├── seating_charts.sql  # seating_charts DDL+RLS
│   ├── personal_memos.sql  # personal_memos DDL+RLS
│   ├── ict_quiz.sql        # ict_quiz_papers / questions / assets DDL+RLS（無試題種子）
│   ├── subject_choice.sql  # 中三選科科目／回合／提交 DDL+RLS＋2026-2027 種子
│   └── school.db           # 離線備份／匯入快取（保留）
├── scripts/
│   ├── import_timetable.py # 從 Sheet 匯出重建 SQLite + 本地 JSON
│   ├── parse_students.py   # 從班名單／分組 Excel 產生 seed_students.sql
│   ├── sync_staff_deadlines_from_sheet.md  # 文件期限 Sheet→DB 同步說明
│   ├── sync_staff_deadlines_checklist.md
│   ├── duty_roster_sheet.md               # 值日表 Sheet ops note
│   ├── sync_duty_roster_from_sheet.md     # 值日 Sheet→DB 同步說明
│   ├── sync_duty_roster_checklist.md
│   ├── sync_weekly_assemblies_from_sheet.md # 周會 Sheet→DB 同步說明
│   ├── sync_weekly_assemblies_checklist.md
│   └── seed_ict_quiz.py    # 從私人題庫目錄重新匯入 ICT 題庫（需 service role）
├── docs/                   # GitHub Pages 網站根目錄
│   ├── index.html
│   ├── timetable.html
│   ├── staff-deadlines.html
│   ├── assets/校曆表-2026-2027.pdf
│   ├── css/app.css
│   ├── js/config.js        # Supabase URL、anon key、allowedDomain
│   ├── js/auth.js          # Supabase Google 登入
│   ├── js/home.js          # 主頁精簡：今日條、今日事項、模組 pill、課表
│   ├── js/timetable.js     # 雲端時間表 + 今日循環日
│   ├── js/seating.js       # 座位表編輯／儲存／PDF
│   ├── js/personal-memo.js # 個人備忘錄（sticky 顯示；面板編輯／按日）
│   ├── js/ict-quiz.js      # ICT 題庫：登入後由 Supabase 取題，即時對錯
│   ├── js/subject-choice.js  # 中三選科（學生表格＋教職員管理）
│   ├── js/meet.js          # 約開會：共同空堂＋建議課室（2–8 人）
│   ├── js/find-room.js     # 搵課室：按 Day／多選節次列連續空課室
│   ├── js/staff-deadlines.js
│   └── data/
│       ├── timetable.json  # 本地備份
│       └── timetable.js
└── README.md
```

---

## 網站怎樣讀時間表

登入成功且工作階段來自 Supabase 時，`timetable.js` 會分頁讀取 `teachers`、`lessons`、`meta`（PostgREST 預設每頁最多 1000 列，課節約 1920，所以會讀兩頁），再組成跟 `window.TIMETABLE_DATA` 一樣的形狀：

```text
{ meta, teachers: [{ code, eng, chi, lessonCount, schedule: { day: { period: { class, classShort, subject, subjectShort, teacher, room } } } }] }
```

雲端失敗、傳回空表，或只是緊急通行碼／舊 GIS 備援時，改用 `docs/data/timetable.js`，並顯示：

「雲端暫不可用，使用本地備份」

### 分組／合班／選修課格合併

`lessons` 沒有獨立 group id。前端用以下規則把平行課合成**一格**：

1. **同分組／合班（同科目）**：同一循環日 `day` + 節 `period` + 科目 + 班組（`class_short`／`class_name`，例如 `2A,2B`、`4B-D`、或單班 `5A` 雙教師）→ 一格，chips 如 `AYWS · 402` `NET · 401`
2. **高中選修 block（不同科目）**：同一 `day` + `period` + 全級班組（`4A-D`／`5A-D`／`6A-D`）+ 同一選修組 `B1`／`B2`／`B3`（從 `subject_short` 的 `-Bn-` 解析；裸 `ICT` 視為 B1）→ 一格標題「選修 B1」，chips 如 `GEO · CCC · GEOGRAPHY ROOM` `ICT · TLC · COMPUTER ROOM` …
3. **不合併**：MATH 等非選修、不同 block、或無關班組
4. **教師時間表過濾**：合併後只保留 `teacher_code ===` 檢視中教師的 chip。同分組唔顯示其他教師；選修 block 只顯示自己任教的 option（subject·room）；該節無自己的課則維持空堂。**班別／課室**面板仍顯示完整合併列表。

實作：`docs/js/home.js`、`docs/js/timetable.js`（`ownMergedSlots`）。

---

## 啟用 Google 登入（你現在要做的）

按鈕「使用學校 Google 帳戶登入」會呼叫：

```js
supabase.auth.signInWithOAuth({
  provider: "google",
  options: {
    queryParams: {
      hd: "g.lwfss.edu.hk",
      access_type: "online",
      prompt: "select_account"
    },
    redirectTo: window.location.origin + window.location.pathname
  }
})
```

`hd` 只是 Google 帳戶選擇器的提示。真正擋非本校帳戶的是：前端檢查電郵網域後 `signOut()`，以及上面的 RLS。

### 1. Google Cloud OAuth 用戶端

1. 打開 [Google Cloud Console](https://console.cloud.google.com/)
2. 建立或選擇專案（例如 `lwfss-school-admin`）
3. **API 和服務 → OAuth 同意畫面**
   - 若學校 Workspace 允許，User type 選 **Internal**
   - 應用程式名稱：`劉皇發中學學校行政系統`
4. **API 和服務 → 憑證 → 建立憑證 → OAuth 用戶端 ID**
   - 類型：**網頁應用程式**
   - **已授權的 JavaScript 來源**加入：
     - `https://tlc-cmyk.github.io`
     - 本機預覽可加 `http://localhost:8080`
   - **已授權的重新導向 URI**（Supabase 代收，必須完全一致）：
     - `https://edausixxdclhonkrdzqg.supabase.co/auth/v1/callback`
5. 複製 **用戶端 ID** 與 **用戶端密鑰（Client Secret）**  
   Secret 只貼進 Supabase，不要 commit。

### 2. Supabase 啟用 Google provider

Dashboard：<https://supabase.com/dashboard/project/edausixxdclhonkrdzqg/auth/providers>

1. **Authentication → Providers → Google** → 啟用
2. 貼上 Google Cloud 的 **Client ID** 與 **Client Secret**
3. 儲存

### 3. Supabase 允許本站導回

**Authentication → URL Configuration**

- Site URL：`https://tlc-cmyk.github.io/lwfss-school-admin/`
- Redirect URLs 加入（PKCE 會回到目前頁面）：
  - `https://tlc-cmyk.github.io/lwfss-school-admin/**`
  - `https://tlc-cmyk.github.io/lwfss-student-app/**`（學生app）
  - `http://localhost:8080/**`（本機預覽）

未列入允許清單時，Google 登入完成後 Supabase 會拒絕導回。

### 4. 確認

用 `tlc@g.lwfss.edu.hk` 登入後，時間表應顯示「Supabase 雲端」，查 `TLC` 應見到曹立翔 / TSAO LAP CHEUNG。  
用其他網域（例如 `@gmail.com`）應被登出，並看到只允許 `@g.lwfss.edu.hk` 的錯誤。

`docs/js/config.js` 的 `googleClientId` 可以保持空白。那是舊的 Google Identity Services 按鈕，只有之後填了才會出現，而且**沒有** Supabase 工作階段，時間表只會用本地備份。主路徑是 Supabase。

`emergencyPassword` 請保持 `""`。

---

## 重新匯入時間表

來源 Sheet：`timetablegrok`（tab `MailMergeDB`）  
fileId：`14UPpVtyrCCzM_uExw7hsfKxKk-5F_kzZMy00j1RYFoM`

### 本機 SQLite 與 JSON 備份（現在就能做）

```bash
python3 scripts/import_timetable.py /path/to/export.json
```

或：

```bash
export TIMETABLE_SRC=/path/to/export.json
python3 scripts/import_timetable.py
```

腳本會重建 `db/school.db`，並覆寫 `docs/data/timetable.json` 與 `docs/data/timetable.js`。  
SQLite 是離線備份和匯入快取，不要刪。

### 雲端（Supabase SQL／MCP，稍後做腳本也可以）

雲端欄位與 SQLite 對應：

| SQLite | Postgres |
|--------|----------|
| `teachers.code / eng_name / chi_name / lesson_count` | 同名，`code` 為主鍵 |
| `lessons`（`teacher_code, day, period, class_name, class_short, subject, subject_short, teachers_field, room`） | 同名；`id` 為 identity |
| `meta(key, value)` | 同名 |

更新雲端時：

1. 用上面的 Python 先更新本機 SQLite（當備份）
2. 在 Supabase SQL Editor，或透過已連接的 Supabase MCP `execute_sql`（專案 `edausixxdclhonkrdzqg`）以具備寫入權限的身分執行：
   - `DELETE FROM lessons;`
   - `DELETE FROM teachers;`
   - `DELETE FROM meta;`
   - 再 `INSERT` 新列（`lessons.id` 不用自己填）
3. 不要用瀏覽器裡的 anon key 寫入；RLS 沒有寫入政策
4. 之後若要自動化，可另寫腳本用 **service role**（只放在本機環境變數，不進 git）從 `school.db` upsert 上雲

匯入後抽查：`teachers` 約 65 列、`lessons` 約 1920 列、`meta` 有 `generated_at`。

---

## 本機預覽

```bash
cd docs
python3 -m http.server 8080
# http://localhost:8080/
```

OAuth 導回必須先把 `http://localhost:8080/**` 加進 Supabase Redirect URLs。  
未啟用 Google provider 時，登入按鈕會失敗，頁面會提示到 Dashboard 啟用。

---

## 部署至 GitHub Pages

倉庫以 `docs/` 為網站根目錄（已設定）。

```bash
git add -A && git commit -m "Update site"
git push origin main
```

網址：<https://tlc-cmyk.github.io/lwfss-school-admin/>

---

## 未來模組

主頁已預留：**當值**、**代堂**（有真 DB 先顯示）；文件遞交清單嵌喺主頁「文件／會議」面板（同 `staff-deadlines.html` 邏輯）。  
新模組可沿用同一 Supabase 專案加表（並加上同樣的學校網域 SELECT 政策）、共用 `js/auth.js`。

---

## 授權與用途

供劉皇發中學校內行政使用。  
anon key 可以留在前端；Client Secret 與 service role key 不可以。

ICT 題庫內的試題、圖表、評卷參考及官方 PDF 版權屬香港考試及評核局，僅供已登入的本校 `@g.lwfss.edu.hk` 帳戶作校本練習，不得公開轉載或作商業用途。
