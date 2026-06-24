# CLAUDE.md - DIJ MES System (Manufacturing Execution System)

## Aturan Wajib untuk Claude/AI Assistant

### 1. Style & Design Consistency

Setiap perubahan kode, penambahan halaman baru, atau penambahan menu baru **WAJIB** mengikuti style dan design yang sudah ada di template/kode project ini. Tidak perlu dijelaskan ulang — langsung ikuti pola yang sudah ada:

- **Layout:** Gunakan `Views/Shared/_Layout.cshtml` untuk semua halaman authenticated (Dashboard, Layout/Andon Board, Timeline, Schedule, Report, NewHire, UserManagement, MachineDetail). Halaman `Views/Account/Login.cshtml` standalone (`Layout = null`) karena pakai CSS/JS mentah sendiri, bukan dari `_Layout`.
- **Sidebar menu:** STATIS, didefinisikan langsung di `_Layout.cshtml` lewat array `foreach` di Razor (bukan dinamis dari database). Urutan: Overview (Dashboard, Andon Board, Timeline) → Planning (Schedule, Reports) → Admin (New Hire, User Mgmt — User Mgmt hanya muncul untuk role Admin).
- **Role check di Controller:** Semua controller WAJIB inherit `BaseController` dan panggil `RequireLogin()` di awal setiap action. Gunakan property `IsAdmin`, `IsSupervisor`, `IsOperator`, `IsMaintenance` dari `BaseController` untuk cek role bertingkat (role lebih tinggi otomatis punya akses role di bawahnya).
- **Tabel data:** Gunakan pattern HTML table manual dengan class custom per halaman (`table.q-table` di Machine Detail, tabel polos dengan style inline di Report/NewHire/UserManagement). TIDAK pakai DataTables atau library tabel pihak ketiga — semua render server-side via Razor `@foreach`, filter dan pagination dihandle manual via JavaScript `fetch()` ke endpoint JSON.
- **Header tabel:** Gunakan style inline manual (`background:#f6f3f5` light / override `html.dark thead th` di dark mode) — bukan Bootstrap table classes.
- **Modal:** Custom HTML/CSS modal (`md-modal-bg`, `md-modal`), BUKAN Bootstrap modal. Trigger via `onclick="showModal('id')"` / `closeModal('id')`, render manual show/hide via `style.display`.
- **Notifikasi:** Toast custom (`#toast` / `#dijmesToast`) via JavaScript `showToast(msg, success, duration)` — BUKAN Toastr atau SweetAlert. Style inline, posisi fixed bottom-right.
- **Form validation:** Server-side via cek manual di Controller/Service (`if (string.IsNullOrWhiteSpace(...))`), pesan error dikembalikan via `ApiResponse<T>.Fail(message)` dan ditampilkan via toast atau `ViewBag.Error`.
- **Aksi dropdown:** TIDAK pakai dropdown 3 titik. Aksi ditampilkan langsung sebagai tombol kecil per row (`action-btn`, `nh-action-btn`) di kolom paling kanan tabel.
- **Real-time:** SignalR (`AndonHub`) untuk update status mesin dan breakdown alert. Event: `MachineStatusChanged` (refresh data tanpa reload) dan `BreakdownAlert` (popup + Web Audio API beep, hanya untuk status `Call Mechanic`/`Operational Downtime`).
- **Font & Icon:** Google Fonts `Inter` (body) + `Material Symbols Outlined` (icon, class `.material-symbols-outlined`). JANGAN pakai Font Awesome atau icon library lain.
- **Chart:** Chart.js (line untuk OEE Trend, bar+line untuk Reject Pareto).
- **CSS framework:** TIDAK pakai Tailwind CDN (karna sering menyebabkan error `tailwind is not defined`). Semua styling manual via CSS variable terpusat di `_Layout.cshtml` (`--sb-bg`, `--tb-bg`, `--c-text-1`, dst) dengan 2 set nilai (`:root` untuk light, `html.dark` override untuk dark).

**PENTING — Checklist sebelum buat menu/halaman baru:**

Sebelum membuat halaman/menu baru, CEK menu yang sudah ada sebagai referensi. Ikuti pattern persis:

1. **Layout halaman:** `@{ ViewData["Title"] = "Nama Halaman"; }` di baris pertama, TANPA `Layout = "..."` eksplisit (sudah otomatis dari `_ViewStart.cshtml`)
2. **CSS halaman:** Taruh di dalam `<style>` block langsung di view (lihat `Dashboard/Index.cshtml`), prefix class spesifik per halaman (`kpi-*` Dashboard, `md-*` MachineDetail, `sch-*` Schedule, `rpt-*` Report, `nh-*` NewHire, `um-*` UserManagement, `tl-*` Timeline)
3. **Stat/summary cards:** Pattern grid card dengan border-top 3px warna + value besar (lihat `kpi-card` Dashboard atau `*-stat` di NewHire/UserManagement) — SEMUA varian warna (ongoing/queue/admin/dst) HARUS punya pasangan light + dark mode di `_Layout.cshtml`, JANGAN definisikan dark mode lokal di file view
4. **Script halaman:** TIDAK pakai `@section Scripts` lagi (karna akan konflik dengan rencana HTMX/partial reload). Taruh `<script>` langsung di bawah HTML, dibungkus IIFE `(function(){ ... })()` dengan guard `window.__xxxInitialized` untuk cegah double-init
5. **Helper JS:** Pakai fungsi dari `wwwroot/js/dijmes-common.js` (`escapeHtml`, `renderRankList`, `showToast`, `pct`, `colorForPct`) — JANGAN duplikat fungsi ini di tiap view
6. **Empty state:** Pattern icon besar + judul + sub-text + CTA button (lihat `.md-empty` di MachineDetail)
7. **Permission:** Cek role di Controller (`RequireLogin()` + `IsAdmin`/dst), BUKAN di level View — View hanya render `@if (roleCode == "Admin") { ... }` untuk sembunyikan elemen UI
8. **Responsive:** Pakai `clamp()` CSS untuk font-size yang scale dengan viewport (lihat `.kpi-value { font-size: clamp(22px, 2.6vw, 36px); }`) — bukan media query breakpoint manual

#### Format Komponen WAJIB Seragam (Jangan Buat Variasi Custom)

Semua **stat card / KPI card** di halaman authenticated **wajib mengikuti format seragam** berikut. Aturan ini berlaku untuk SEMUA menu — existing dan menu baru yang akan ditambahkan.

```html
<div class="kpi-card kpi-card-{warna}" style="border-top: 3px solid #{hex};">
    <div class="kpi-card-inner">
        <div class="kpi-label">{LABEL UPPERCASE}</div>
        <div class="kpi-value" id="{id-unik}" style="color:#{hex};">—</div>
        <div class="kpi-sub" id="{id-unik}-sub">{deskripsi kecil}</div>
        <div class="kpi-bar-wrap"><div class="kpi-bar-fill" id="bar-{id}" style="background:#{hex};width:0%"></div></div>
    </div>
</div>
```

**Larangan:**
- JANGAN pakai tabel/card dari library CSS pihak ketiga (Bootstrap card, Tailwind card component, dll)
- JANGAN ganti pattern modal jadi Bootstrap modal — semua modal harus custom (`.md-modal-bg` + `.md-modal`)
- JANGAN tambah dark mode CSS di file view individual — SEMUA dark mode override harus pindah ke `_Layout.cshtml` (technical debt yang sedang diperbaiki: sempat terduplikasi di `Report/Index.cshtml`, `NewHire/Index.cshtml`, `UserManagement/Index.cshtml`)
- JANGAN buat 2 SignalR connection di halaman yang sama (karna pernah terjadi bug di `Layout/Index.cshtml` — `connection` dan `connection2` subscribe event yang sama)
- JANGAN wrap `window.fetch` lebih dari 1 kali per halaman (chain interceptor CSRF + loading + markLastUpdated harus jadi 1 fungsi gabungan)

**Responsive — wajib test:**
- Desktop besar (>1600px, monitor produksi/Andon Board): tampilan utama, semua grid harus pas tanpa scroll
- Laptop (1366px): KPI card dan board card tetap proporsional via `clamp()`
- Dark mode HARUS dites di SETIAP halaman setelah toggle — pastikan tidak ada teks gelap di atas background gelap

Referensi pattern: [`Views/Dashboard/Index.cshtml`](Views/Dashboard/Index.cshtml) untuk KPI cards + chart, [`Views/MachineDetail/Index.cshtml`](Views/MachineDetail/Index.cshtml) untuk modal + keyboard shortcut + real-time update. Kalau ragu, SALIN struktur dari salah satunya dan adjust kolom — jangan start from scratch.

### 2. Auto-Update Dokumentasi

Setiap kali ada perubahan signifikan (tambah fitur, ubah struktur, tambah migration SQL, ubah role/permission, dll), **WAJIB otomatis update**:
- `CLAUDE.md` — untuk referensi teknis AI/developer
- `README.md` — untuk dokumentasi GitHub/anggota baru
- `DIJMES_PROJECT_GUIDE.md` — panduan lengkap proyek (setup, testing, deployment, analisa)
- Dokumen `docs/` terkait (`07_Data_Dictionary_DIJ_MES.html` kalau ada DTO/endpoint baru, `02_SOP_Operasional_DIJ_MES.html` kalau ada prosedur baru)

Jangan tunggu diminta. Langsung update setelah implementasi selesai.

### 3. Security Rules

- Semua action POST WAJIB terlindungi `AutoValidateAntiforgeryTokenAttribute` (global di `Program.cs`). Endpoint JSON read-only (GET) yang dipanggil via `fetch()` polling pakai `[IgnoreAntiforgeryToken]`.
- Password WAJIB di-hash via `PasswordHelper` (BCrypt, workFactor 12). JANGAN simpan atau bandingkan plain text di mana pun.
- Semua output dari API ke DOM JavaScript WAJIB lewat `escapeHtml()` (dari `dijmes-common.js`) sebelum di-assign ke `innerHTML`. Boleh pakai `textContent` langsung tanpa escape.
- Query database WAJIB lewat Entity Framework Core (parameterized otomatis). JANGAN pernah raw SQL string concatenation.
- Operasi yang mengubah data kritis (UpdateQty, FinishWO, ImportExcel, ResetPassword) sebaiknya dicatat ke `log_AuditTrail` via `AuditLogger`.
- Update data yang rawan race condition (qty produksi, status mesin) WAJIB pakai optimistic concurrency (`RowVersion` di `WorkOrder`, cek `DbUpdateConcurrencyException`).
- Rate limiting login: 5x gagal → lockout 10 menit, key gabungan `username_ip` (lihat `LoginRateLimiter`).

### 4. Nama Role (Standar)

Role names di database/session menggunakan **PascalCase**, bukan underscore atau lowercase:

```
Admin, Supervisor, Operator, Maintenance
```

Role custom belum didukung di v1.0 (4 role ini fixed, hardcoded di `BaseController` sebagai property bertingkat: `IsAdmin` → `IsSupervisor` → `IsOperator`/`IsMaintenance`).

Semua kode (controller, view, seeder SQL) harus konsisten menggunakan PascalCase ini, dibandingkan via `Context.Session.GetString("RoleCode")`.

### 5. Razor View Rules

- `@{ ViewData["Title"] = "..."; }` HARUS di baris pertama file (sebelum HTML apapun).
- `_ViewStart.cshtml` set `Layout = "_Layout"` secara global — JANGAN override `Layout = ...` di view individual kecuali memang halaman standalone (seperti `Login.cshtml` yang set `Layout = null`).
- **`Login.cshtml` standalone:** Pakai CSS/JS mentah sendiri di dalam file (tidak load `_Layout.cshtml`). Ini karena desain login page (dark blueprint theme) berbeda total dari tema authenticated.
- **Halaman authenticated:** Wajib load `wwwroot/js/dijmes-common.js` (sudah otomatis via `_Layout.cshtml`, jangan load manual lagi di view).
- **jQuery:** TIDAK dipakai sama sekali di project ini — semua DOM manipulation pakai vanilla JavaScript (`document.getElementById`, `fetch()`, dst).
- **SignalR JS & Chart.js:** Di-load dari `wwwroot/lib/signalr/signalr.min.js` dan `wwwroot/lib/chartjs/chart.umd.min.js` (LOKAL, bukan CDN — sempat 404 saat masih pakai CDN cloudflare).
- **Jangan pakai `@section Scripts`** untuk halaman yang berpotensi di-load ulang via partial reload (HTMX) — taruh script langsung di body view, dibungkus IIFE dengan guard inisialisasi.

### 6. Arsitektur — Single Plant, Single Area (Belum Multi-Tenant)

- Project ini **BUKAN multi-tenant**. Satu instalasi = satu database (`DIJMES_DB`) = satu plant (PT Mattel Indonesia West Plant) = satu area (DIJ — Direct Ink Jet).
- **Tidak ada** middleware resolusi tenant seperti `ResolveVendor, etc.`. Semua koneksi langsung ke 1 connection string di `appsettings.json`.
- **Rencana v2.0 (belum diimplementasikan):** Tambah kolom `AreaCode` di `mst_Machines`, `trn_WorkOrders`, `log_MachineStatus` untuk dukungan multi-area dalam 1 plant (bukan multi-tenant antar perusahaan). Filter query nantinya `WHERE AreaCode = 'DIJ'`.
- **JANGAN** asumsikan ada isolasi data antar "tenant" — sistem ini didesain untuk 1 organisasi.

### 7. Pola Penamaan Database (WAJIB Diikuti)

Semua tabel mengikuti prefix berdasarkan jenis data:

```
mst_   → Master data (mst_Machines, mst_Users, mst_DowntimeReasons)
trn_   → Transactional (trn_WorkOrders)
log_   → Log/history (log_MachineStatus, log_Rejects, log_AuditTrail, log_LoginAttempts)
tmp_   → Temporary/staging (tmp_NewHires)
```

**DbSet property di `AppDbContext.cs` HARUS mengikuti nama tabel persis** (contoh: `_db.trn_WorkOrders`, BUKAN `_db.WorkOrders`) — kesalahan paling sering terjadi saat menulis kode baru adalah memakai nama DbSet generik tanpa prefix, menyebabkan build error `does not contain a definition`.

Pengecualian: tabel yang ditambahkan lewat fix teknis terbaru (`log_LoginAttempts`) memetakan ke DbSet bernama `LoginAttempts` (tanpa prefix) via attribute `[Table("log_LoginAttempts")]` di Model — pola baru ini SEBAIKNYA tidak diperluas, ikuti pola asli (`trn_`/`log_`/`mst_`/`tmp_` sebagai nama DbSet) untuk konsistensi ke depan.

### 8. Modul Andon Board, Dashboard OEE, Work Order, Timeline, Report

**Menu "Andon Board"** (`Layout/Index.cshtml`) — grid real-time 20 kartu mesin.
- URL: `/Layout/Index`
- Controller: `LayoutController` — endpoint `GetMachinesJson` (polling tiap beberapa detik + push SignalR)
- Warna kartu berdasarkan `CurrentStatus`: Running=hijau, Call Mechanic=merah berkedip, Changeover=oranye, Machine Off=abu-abu
- SignalR: SATU connection saja (`AndonHub`), subscribe `MachineStatusChanged` + `BreakdownAlert`

**Menu "Dashboard"** (`Dashboard/Index.cshtml`) — OEE real-time + 9 board card analitik.
- Controller: `DashboardController` — `GetOeeData`, `GetTopLosses`, `GetRejectPareto`, `GetOeeTrend`
- OEE formula: `Availability × Performance × Quality`, Planned Time = 450 menit/shift (hardcoded, kandidat pindah ke `appsettings.json` di v1.1)
- Caching: `IMemoryCache` 30 detik untuk data OEE, invalidate saat `SetDowntime`/`FinishWO`
- `GetOeeTrend` dioptimasi cache per-jam yang sudah lewat (jam selesai tidak dihitung ulang setiap refresh)
- Chart canvas ID WAJIB unik per halaman (`dashOeeChart`, `dashParetoChart`) — JANGAN pakai ID generik `oeeChart` yang rawan re-declare error saat partial reload

**Menu "Schedule"** (`Schedule/Index.cshtml`) — Kanban board Work Order per mesin.
- Service: `WorkOrderService` (`IWorkOrderService`) — `CreateWorkOrderAsync`, `StartWorkOrderAsync`, `FinishWorkOrderAsync`, `UpdateActualQtyAsync` (dengan optimistic locking via `RowVersion`), `MoveToMachineAsync`, `ReorderQueueAsync`
- WO lifecycle: `Scheduled` → `Ongoing` → `Finished`. FIFO auto-pull: saat `FinishWorkOrderAsync`, WO `Scheduled` berikutnya (by `SequenceNo`) otomatis jadi `Ongoing`
- DTO: `WorkOrderDto` (di `DTOs/MachineDto.cs` — bukan file terpisah `WorkOrderDto.cs`, semua DTO digabung 1 file)

**Menu "Timeline"** (`Timeline/Index.cshtml`) — Gantt chart aktivitas mesin per shift.
- Bar status per mesin per jam, "NO DATA" state pakai class `.tl-nodata-bar` (bukan inline style putih — fix dark mode)

**Menu "Reports"** (`Report/Index.cshtml`) — filter + tabel + export.
- Export: ClosedXML (Excel), QuestPDF (PDF) — keduanya server-side
- Pagination server-side, 50 record/halaman

**Machine Detail** (`MachineDetail/Index.cshtml`) — halaman kerja utama Operator.
- Keyboard shortcut: `F1` Downtime, `F2` Reject, `F3` Finish WO, `Space` Resume Running, `Esc` tutup modal
- Update qty WAJIB kirim `rowVersion` (base64 dari `byte[]`) untuk optimistic locking — kalau conflict, tampilkan toast + auto-refresh 2 detik

### 9. SignalR — AndonHub

**Hub:** `Hubs/AndonHub.cs`, route `/andonHub`.

**Events yang dikirim server → client:**
- `MachineStatusChanged` — broadcast ke semua client, trigger refresh data (Andon Board, Dashboard)
- `BreakdownAlert(machineCode, statusCode, remarks)` — HANYA dikirim untuk `StatusCode == "Call Mechanic"` atau `"Operational Downtime"` (lihat `MachineDetailController.SetDowntime`). JANGAN broadcast alert untuk status non-kritis (Changeover, Break, dst)

**Transport fallback (WAJIB, jaringan LAN pabrik tidak selalu stabil):**
```javascript
transport: signalR.HttpTransportType.WebSockets
         | signalR.HttpTransportType.ServerSentEvents
         | signalR.HttpTransportType.LongPolling
```
Auto-reconnect: `[0, 2000, 5000, 10000, 15000, 30000]` (ms).

**Library SignalR JS:** WAJIB lokal di `wwwroot/lib/signalr/signalr.min.js`, JANGAN CDN (riwayat error 404 saat masih CDN).

### 10. Modul Keamanan — LoginRateLimiter, AuditLogger

**LoginRateLimiter** (`Helpers/LoginRateLimiter.cs`) — **Scoped** lifetime (BUKAN Singleton — riwayat error `Cannot consume scoped service AppDbContext from singleton`).

**Pattern pemanggilan dari `AccountController`:**
```csharp
var rateLimitKey = $"{username.ToLower()}_{ip}";   // 1 key gabungan, bukan 2 parameter
_rateLimiter.IsLockedOut(rateLimitKey);              // synchronous, bukan async
_rateLimiter.GetRemainingLockout(rateLimitKey);
_rateLimiter.RecordFailure(rateLimitKey);
_rateLimiter.GetFailCount(rateLimitKey);
_rateLimiter.RecordSuccess(rateLimitKey);
```
Storage: tabel `log_LoginAttempts` (DbSet `LoginAttempts`), bukan in-memory lagi (riwayat: in-memory reset saat IIS Application Pool recycle, jadi celah keamanan).

**AuditLogger** (`Helpers/AuditLogger.cs`) — tulis ke `log_AuditTrail` (Model `AuditLog`, field: `Username`, `Action`, `TableName`, `RecordID`, `OldValue`, `NewValue`, `IPAddress`, `Timestamp`). JANGAN pakai nama field `TargetTable`/`TargetID`/`Details` (nama yang salah, sempat menyebabkan build error — field aslinya `TableName`/`RecordID`/`NewValue`).

**Permissions / Role check pattern:**
```csharp
// Di Controller (inherit BaseController):
var redirect = RequireLogin();
if (redirect != null) return redirect;          // untuk halaman View
if (redirect != null) return Json(new {...});   // untuk endpoint JSON

if (!IsAdmin) return Json(new { success = false, message = "Akses ditolak." });
```

### 11. Modul Optimistic Locking (RowVersion)

**Kolom:** `trn_WorkOrders.RowVersion` (SQL type `ROWVERSION`, C# type `byte[]?` dengan `[Timestamp]` attribute).

**Flow:**
1. Server kirim `RowVersion` (base64 string) setiap kali load data WO ke client
2. Client simpan di variabel JS (`currentRowVersion`), kirim balik saat `UpdateActualQty`
3. Service cek manual (`expectedRowVersion.SequenceEqual(wo.RowVersion)`) DAN biarkan EF Core juga cek otomatis lewat `catch (DbUpdateConcurrencyException)` — DUA layer proteksi
4. Kalau conflict: response `{ success: false, data: { conflict: true, currentQty } }`, client tampilkan toast 6 detik lalu reload halaman

**WAJIB urutan implementasi kalau menambah field serupa di tabel lain:**
```
1. Jalankan SQL ALTER TABLE dulu di SSMS, verifikasi kolom benar ada
2. Tambah property di Model C# (TANPA Migration EF Core — project ini pakai SQL manual, bukan `dotnet ef migrations`)
3. Build, pastikan 0 error
4. Tambah mapping di Service (DTO mapping function)
5. Tambah property di DTO
6. Baru sentuh Controller dan JavaScript
```
Riwayat: kebalik urutan (Model duluan, SQL belum jalan) → error `Invalid column name 'RowVersion'`.

---

## Deskripsi Proyek

**DIJ MES System** adalah Manufacturing Execution System (MES) berbasis web untuk memonitor dan mengelola operasional **20 mesin Direct Ink Jet (DIJ)** secara real-time di **PT Mattel Indonesia West Plant**. Sistem menggantikan pencatatan produksi manual (kertas + rekap Excel mingguan) dengan monitoring digital real-time, kalkulasi OEE otomatis, dan alert breakdown instan.

**Arsitektur:** Monolithic MVC (bukan microservices) — pilihan disengaja karena tim 1 developer, deployment 1 server lokal, target 10-15 concurrent users.

**Environment:** Development/staging di localhost (Visual Studio, port dinamis seperti `https://localhost:44381`). Production belum live — masih dalam proses hardening keamanan sebelum go-live.

---

## Tech Stack

| Layer | Teknologi |
|-------|-----------|
| **Backend** | ASP.NET Core 8 MVC, C# |
| **Database** | SQL Server 2022 Express, Entity Framework Core 8 (Code First via SQL manual, bukan `dotnet ef migrations`) |
| **Real-time** | SignalR (WebSocket + SSE + LongPolling fallback) |
| **Frontend JS** | Vanilla JavaScript (TIDAK ada jQuery/React/Vue), Chart.js 4.4.1 |
| **Frontend CSS** | CSS murni dengan CSS Variables (TIDAK ada Tailwind/Bootstrap aktif) |
| **Font & Icon** | Google Fonts (Inter), Material Symbols Outlined |
| **Password Hashing** | BCrypt.Net-Next (workFactor 12) |
| **Excel** | ClosedXML (import & export) |
| **PDF** | QuestPDF (Community License) |
| **Logging** | Serilog (rolling file harian, retensi 30 hari) |
| **API Docs (rencana)** | Swashbuckle.AspNetCore (Swagger/OpenAPI) — belum stabil, ada error `Microsoft.OpenApi.Models` yang masih ditelusuri |
| **Testing** | xUnit, FluentAssertions, EF Core InMemory provider |
| **Web Server** | IIS (rencana production) |

---

## Struktur Direktori

```
DIJMES/
├── Controllers/
│   ├── BaseController.cs           # Session guard + role helper terpusat
│   ├── AccountController.cs        # Login, logout, rate limiting
│   ├── DashboardController.cs      # OEE, trend, pareto, top losses
│   ├── LayoutController.cs         # Andon Board JSON endpoint
│   ├── MachineDetailController.cs  # Downtime, reject, qty update, finish WO
│   ├── ScheduleController.cs       # Kanban, WO CRUD, import Excel
│   ├── TimelineController.cs      # Data timeline per shift
│   ├── ReportController.cs        # Filter, export Excel/PDF, handover
│   ├── NewHireController.cs       # CRUD new hire
│   └── UserManagementController.cs # CRUD user, reset password
├── Data/
│   └── AppDbContext.cs             # DbSet mengikuti nama tabel (trn_/log_/mst_/tmp_)
├── DTOs/
│   └── MachineDto.cs               # SEMUA DTO digabung 1 file: MachineDto, WorkOrderDto,
│                                    #   OeeDto, DowntimeInputDto, RejectInputDto, ApiResponse<T>
├── Helpers/
│   ├── PasswordHelper.cs           # BCrypt wrapper
│   ├── ShiftHelper.cs              # Kalkulasi range shift (1/2/3), cross-midnight shift 3
│   ├── StatusColorHelper.cs        # Mapping status mesin → warna
│   ├── LoginRateLimiter.cs         # Scoped, key gabungan username_ip, storage DB
│   ├── AuditLogger.cs              # Tulis ke log_AuditTrail
│   ├── WOLabelGenerator.cs         # QuestPDF — print label WO A5
│   ├── WOImportHelper.cs           # ClosedXML — import WO dari Excel
│   └── ReportPdfGenerator.cs       # QuestPDF — laporan PDF
├── Hubs/
│   └── AndonHub.cs                 # SignalR hub — 1 connection per halaman
├── Models/
│   ├── Machine.cs, WorkOrder.cs (+RowVersion), MachineStatusLog.cs,
│   ├── RejectLog.cs, AppUser.cs, AuditLog.cs, LoginAttemptLog.cs,
│   └── NewHire.cs, DowntimeReason.cs
├── Services/
│   ├── IAuthService.cs / AuthService.cs
│   ├── IMachineService.cs / MachineService.cs
│   ├── IWorkOrderService.cs / WorkOrderService.cs   # interface + implementasi 1 file
│   ├── IOeeService.cs / OeeService.cs               # + IMemoryCache invalidation
│   ├── IRejectService.cs / RejectService.cs
│   └── INewHireService.cs / NewHireService.cs
├── Views/
│   ├── Account/Login.cshtml        # STANDALONE — Layout = null
│   ├── Dashboard/Index.cshtml
│   ├── Layout/Index.cshtml         # Andon Board
│   ├── MachineDetail/Index.cshtml
│   ├── Timeline/Index.cshtml
│   ├── Schedule/Index.cshtml
│   ├── Report/Index.cshtml
│   ├── NewHire/Index.cshtml
│   ├── UserManagement/Index.cshtml
│   └── Shared/_Layout.cshtml       # SEMUA dark mode CSS terpusat di sini
├── wwwroot/
│   ├── lib/signalr/signalr.min.js  # LOKAL, bukan CDN
│   ├── lib/chartjs/chart.umd.min.js # LOKAL, bukan CDN
│   └── js/dijmes-common.js         # Helper JS shared (escapeHtml, renderRankList, dst)
├── logs/                            # Serilog output, auto-created
│   └── errors/
├── appsettings.json
└── Program.cs

DIJMES.Tests/
├── Helpers/         (PasswordHelperTests, ShiftHelperTests)
├── Services/        (OeeServiceTests, WorkOrderServiceTests)
└── Integration/     (ApiEndpointTests — HTTP status code level)

database/
├── 01_create_tables.sql
├── 02_seed_master_data.sql
├── 03_create_indexes.sql
├── 05_add_rowversion.sql           # ALTER TABLE trn_WorkOrders ADD RowVersion
├── 06_add_area_support.sql         # (rencana v2.0, belum dijalankan)
└── 07_login_attempts.sql           # CREATE TABLE log_LoginAttempts

docs/                                # 11 dokumen profesional + 2 form pelengkap
├── 00-10_*.html                     # Index, User Manual, SOP, Technical Doc, Training,
│                                     #   Project Charter, QRC, Data Dictionary, Change Mgmt,
│                                     #   Maintenance Guide, UAT Sign-Off
├── BLUEPRINT_DIJ_MES_System.md
├── FRM_Permintaan_Koreksi_Data.docx
└── FRM_Buku_Catatan_Handover_Shift.docx
```

---

## Database — Skema Aktual

### Koneksi

Satu connection string saja (bukan multi-tenant):

```json
"DefaultConnection": "Server=DESKTOP-THVU1IE\\SQLEXPRESS;Database=DIJMES_DB;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true;"
```

### Tabel Master (`mst_`)

#### `mst_Machines`
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `MachineID` | INT PK IDENTITY | |
| `MachineCode` | NVARCHAR(20) UNIQUE | "DIJ001"–"DIJ020" |
| `MachineName` | NVARCHAR(100) | |
| `CurrentStatus` | NVARCHAR(50) | Running/Call Mechanic/Changeover/dst |
| `CurrentWOID` | INT NULL | FK ke `trn_WorkOrders` |
| `IsActive` | BIT | |

#### `mst_Users`
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `UserID` | INT PK IDENTITY | |
| `Username` | NVARCHAR(50) UNIQUE | |
| `PasswordHash` | NVARCHAR(255) | BCrypt, workFactor 12 |
| `FullName` | NVARCHAR(100) | |
| `RoleCode` | NVARCHAR(20) | Admin/Supervisor/Operator/Maintenance (PascalCase) |
| `ShiftCode` | NVARCHAR(5) NULL | "1"/"2"/"3" |
| `IsActive` | BIT | |

#### `mst_DowntimeReasons`
18 baris seed: `StatusCode` (kategori) + `SubReason` (alasan spesifik).

### Tabel Transaksional (`trn_`)

#### `trn_WorkOrders`
| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `WOID` | INT PK IDENTITY | |
| `WONumber` | NVARCHAR(30) UNIQUE | Format: `WO-{yyyyMMdd}-{6 char random}` |
| `MachineID` | INT FK | |
| `ToyNo`, `PartNumber` | NVARCHAR | |
| `TargetQty`, `ActualQty`, `RejectQty` | INT | Validasi: `ActualQty` maks 110% `TargetQty` |
| `StatusWO` | NVARCHAR(20) | Scheduled → Ongoing → Finished |
| `SequenceNo` | INT | Urutan FIFO per mesin |
| `StdCycleTime` | DECIMAL(10,2) | Detik/unit |
| `RowVersion` | ROWVERSION | **Optimistic locking** — ditambahkan via fix terbaru |
| `CreatedBy` | NVARCHAR | |

### Tabel Log (`log_`)

- `log_MachineStatus` — histori status mesin (`StartTime`, `EndTime`, `DurationMinutes`)
- `log_Rejects` — histori reject per WO
- `log_AuditTrail` — `Username`, `Action`, `TableName`, `RecordID`, `OldValue`, `NewValue`, `IPAddress`, `Timestamp`
- `log_LoginAttempts` — `UsernameIP` (key gabungan), `AttemptCount`, `LockedUntil`, `LastAttempt` (DbSet: `LoginAttempts`, mapping via `[Table("log_LoginAttempts")]`)

### Tabel Temporary (`tmp_`)

- `tmp_NewHires` — staging operator baru sebelum sync ke HRMS (`IsSynced` flag)

### Indexes (`03_create_indexes.sql`)

```sql
IX_MachineStatus_StartTime, IX_MachineStatus_MachineID_Status,
IX_WorkOrders_MachineID_Status, IX_Rejects_Timestamp,
IX_WorkOrders_StartDate, IX_AuditTrail_Timestamp,
IX_LoginAttempts_UsernameIP
```

---

## Sistem Role & Permission

### 4 Role (PascalCase, bertingkat)

| Role | Hak Akses |
|------|-----------|
| `Admin` | Akses penuh ke semua fitur, termasuk User Management |
| `Supervisor` | Schedule, Andon Board, Dashboard, Timeline, Report, New Hire (TIDAK ada User Management) |
| `Operator` | Machine Detail (input qty/downtime/reject/finish), lihat Andon Board |
| `Maintenance` | Andon Board, Timeline (fokus analisa downtime), input status selesai perbaikan |

### Implementasi (di `BaseController`)

```csharp
protected bool IsAdmin => CurrentRole == "Admin";
protected bool IsSupervisor => CurrentRole is "Admin" or "Supervisor";
protected bool IsOperator => CurrentRole is "Admin" or "Supervisor" or "Operator";
protected bool IsMaintenance => CurrentRole is "Admin" or "Maintenance";
```

Role lebih tinggi otomatis include akses role di bawahnya (Admin bisa semua, Supervisor bisa semua Operator).

---

## Routing (Pattern Aktual)

### Halaman (View)

| Route | Controller@Action | Role Minimum |
|-------|-------------------|---------------|
| `GET /Account/Login` | `AccountController@Login` | Publik |
| `POST /Account/Login` | `AccountController@Login` | Publik (rate limited) |
| `GET /Account/Logout` | `AccountController@Logout` | Authenticated |
| `GET /Dashboard/Index` | `DashboardController@Index` | Operator+ |
| `GET /Layout/Index` | `LayoutController@Index` | Operator+ |
| `GET /MachineDetail/Index?id={machineId}` | `MachineDetailController@Index` | Operator+ |
| `GET /Timeline/Index` | `TimelineController@Index` | Operator+ |
| `GET /Schedule/Index` | `ScheduleController@Index` | Supervisor+ |
| `GET /Report/Index` | `ReportController@Index` | Supervisor+ |
| `GET /NewHire/Index` | `NewHireController@Index` | Supervisor+ |
| `GET /UserManagement/Index` | `UserManagementController@Index` | Admin only |

### API/JSON Endpoint (dipanggil via `fetch()`)

| Route | Fungsi |
|-------|--------|
| `GET /Dashboard/GetOeeData` | OEE real-time shift ini |
| `GET /Dashboard/GetOeeTrend` | Trend per jam (cached per jam selesai) |
| `GET /Dashboard/GetTopLosses` | Top downtime reason |
| `GET /Dashboard/GetRejectPareto` | Pareto reject |
| `GET /Layout/GetMachinesJson` | Status 20 mesin (polling Andon Board) |
| `POST /MachineDetail/UpdateActualQty` | Update qty + RowVersion check |
| `POST /MachineDetail/SetDowntime` | Set status mesin + trigger SignalR alert |
| `POST /MachineDetail/LogReject` | Catat reject |
| `POST /MachineDetail/FinishWO` | Selesaikan WO + FIFO auto-pull |
| `GET /MachineDetail/GetDowntimeReasons?statusCode=` | Sub-reason dinamis per kategori |
| `GET /MachineDetail/GetMachineHistory?machineId=&days=7` | Histori 7 hari per mesin |
| `GET /MachineDetail/PrintWOLabel?woid=` | PDF label WO |
| `GET /health` | Health check (rencana: pecah jadi `/health/db`, `/health/signalr`, `/health/cache`) |

---

## Business Logic Kunci

### OeeService — Kalkulasi OEE

```
OEE = Availability × Performance × Quality

Availability = (PlannedTime - DowntimeLoss) / PlannedTime
Performance  = min(100%, (TotalParts × StdCycleTime) / Runtime)
Quality      = GoodParts / TotalParts

PlannedTime = 450 menit/shift (hardcoded — kandidat config v1.1)

DowntimeLoss (mengurangi Availability):
  Call Mechanic, Operational Downtime, Connectivity, External Constraints

BUKAN Loss (tidak mengurangi Availability):
  Break, Planned Maintenance, Plan Downtime, Machine Off
```

Caching: `IMemoryCache` 30 detik, invalidate manual saat ada perubahan data (`_oeeService.InvalidateCache()` dipanggil di `MachineDetailController.SetDowntime`).

### WorkOrderService — Lifecycle WO

```
CreateWorkOrderAsync  → StatusWO = "Scheduled", SequenceNo = max+1 per mesin
StartWorkOrderAsync   → Scheduled → Ongoing (cek tidak ada WO Ongoing lain di mesin sama)
FinishWorkOrderAsync  → Ongoing → Finished, lalu cari WO Scheduled berikutnya (FIFO by SequenceNo)
                         → kalau ada: auto-start, machine.CurrentStatus = "Running"
                         → kalau tidak ada: machine.CurrentStatus = "Machine Off"
UpdateActualQtyAsync  → validasi maks 110% target + cek RowVersion + catch DbUpdateConcurrencyException
MoveToMachineAsync    → pindah WO antar mesin (hanya kalau bukan status Ongoing)
ReorderQueueAsync     → drag-drop re-sequence di Kanban
```

### ShiftHelper — Range Shift

```
Shift 1: 07:00–15:00
Shift 2: 15:00–23:00
Shift 3: 23:00–07:00 (CROSS MIDNIGHT — start hari ini, end hari berikutnya)
```

---

## Environment (appsettings.json)

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=DESKTOP-THVU1IE\\SQLEXPRESS;Database=DIJMES_DB;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=true;"
  },
  "AppSettings": {
    "ApplicationName": "DIJ MES System",
    "PlantName": "PT Mattel Indonesia West Plant",
    "AreaName": "INKJET 1",
    "SessionTimeoutMinutes": 480
  }
}
```

Rencana v1.1: tambah section `ProductionSettings` (ShiftDurationMinutes, TotalActiveMachines, OeeTargetPercent, dst) dan `SecuritySettings` (LoginMaxAttempts, LoginLockoutMinutes) — saat ini masih hardcoded di kode.

---

## Panduan Instalasi (Anggota Baru / Developer Baru)

### Prasyarat

- .NET 8.0 SDK
- SQL Server 2022 Express
- SQL Server Management Studio (SSMS)
- Visual Studio 2022 atau VS Code

### Langkah 1: Clone & Restore

```bash
git clone <repository-url>
cd DIJMES
dotnet restore
```

### Langkah 2: Setup Database

Jalankan SQL di SSMS **berurutan**:
```sql
-- 1. database/01_create_tables.sql
-- 2. database/02_seed_master_data.sql
-- 3. database/03_create_indexes.sql
-- 4. database/05_add_rowversion.sql
-- 5. database/07_login_attempts.sql
```

Verifikasi:
```sql
SELECT COUNT(*) FROM mst_Machines;     -- harus: 20
SELECT COUNT(*) FROM mst_Users;        -- harus: 6
SELECT COUNT(*) FROM mst_DowntimeReasons; -- harus: 18
```

### Langkah 3: Konfigurasi Connection String

Edit `appsettings.json`, sesuaikan `Server=` dengan hostname PC (`hostname` di PowerShell).

### Langkah 4: Jalankan

```bash
dotnet run --launch-profile http
```

Login: `admin` / `Admin@123` ⚠️ **WAJIB ganti setelah login pertama.**

### Langkah 5: Jalankan Test

```bash
dotnet test --verbosity normal
# Expected: Passed! - Failed: 0, Passed: 46+, Total: 46+
```

---

## Status Pengerjaan & Technical Debt Aktif

### Sudah Selesai (Sprint A–D)

- ✅ Login, session, BCrypt, role-based access (Sprint A)
- ✅ SignalR real-time, OEE engine, chart Dashboard (Sprint B)
- ✅ Dark mode penuh, keyboard shortcut, machine history (Sprint C)
- ✅ Print label, import Excel, export laporan, Serilog (Sprint D)
- ✅ Optimistic locking (`RowVersion`) di `UpdateActualQtyAsync`
- ✅ Rate limiter dipindah dari in-memory ke database (`log_LoginAttempts`)
- ✅ Helper JS disatukan ke `dijmes-common.js`
- ✅ CDN signalr.min.js dan Tailwind dihapus, diganti lokal/CSS manual

### Belum Selesai / Sedang Berjalan (WAJIB ditangani sebelum lanjut fitur baru)

| Item | Status | Catatan |
|------|--------|---------|
| Audit trail di `UpdateActualQty` & `ImportExcel` | 🔶 Parsial | `AuditLogger` sudah ada, belum semua titik panggil terpasang |
| Swagger/OpenAPI | 🔶 Error | `Microsoft.OpenApi.Models` namespace tidak ditemukan — kemungkinan versi package Swashbuckle tidak cocok .NET 8, perlu reinstall versi spesifik atau matikan dulu |
| Health check granular (`/health/db`, `/health/signalr`, `/health/cache`) | ❌ Belum dimulai | |
| Config hardcoded → `appsettings.json` (450 menit, 20 mesin, OEE threshold) | ❌ Belum dimulai | |
| AreaCode multi-area | ❌ Belum dimulai | v2.0 |
| Unit test untuk `AndonHub` SignalR | ❌ Belum dimulai | |
| Password default 6 user masih `Admin@123` | 🔴 **WAJIB sebelum go-live** | |
| HTTPS production | 🔴 **WAJIB sebelum go-live** | |
| QuestPDF `Background()` obsolete warning | 🟡 Cosmetic | Ganti ke `PageColor()`, tidak menghalangi build |

### Pola Error yang Sudah Pernah Terjadi (Hindari Mengulang)

1. **SQL sebelum Model, bukan sebaliknya** — selalu jalankan `ALTER TABLE` dulu, verifikasi, baru ubah `Models/*.cs`
2. **Nama DbSet harus persis nama tabel** — `_db.trn_WorkOrders`, bukan `_db.WorkOrders`
3. **Service lifetime harus kompatibel** — Scoped tidak boleh consume dari Singleton (`AppDbContext` selalu Scoped)
4. **Field model harus dicek dulu sebelum dipakai di Helper baru** — jangan asumsikan nama field (`TargetTable` vs `TableName`) tanpa lihat kode asli
5. **Signature method Interface dan Implementasi harus identik** — termasuk urutan parameter (`username` sebelum `expectedRowVersion`, bukan sebaliknya)
6. **DTO dan Model itu terpisah** — `WorkOrderDto.RowVersion` (string base64) ≠ `WorkOrder.RowVersion` (byte[]). WAJIB ada mapping eksplisit di `MapToDto()`

---

## Catatan Penting

1. **Bukan multi-tenant**: Satu plant, satu area, satu database. Berbeda dari sistem multi-gereja/multi-perusahaan.
2. **DTO digabung 1 file**: `DTOs/MachineDto.cs` berisi SEMUA DTO (`MachineDto`, `WorkOrderDto`, `OeeDto`, `DowntimeInputDto`, `RejectInputDto`, `ApiResponse<T>`) — jangan cari file `WorkOrderDto.cs` terpisah, tidak ada.
3. **Interface + Implementasi 1 file**: `IWorkOrderService` didefinisikan di file yang sama dengan `WorkOrderService` (`Services/WorkOrderService.cs`), bukan file `Interfaces/IWorkOrderService.cs` terpisah.
4. **SQL manual, bukan EF Migrations**: Project ini TIDAK pakai `dotnet ef migrations add`. Semua perubahan skema lewat script `.sql` manual yang dijalankan di SSMS, lalu Model C# disesuaikan menyusul.
5. **FIFO otomatis**: Setelah WO Finished, WO Scheduled berikutnya (`SequenceNo` terendah) di mesin yang sama otomatis jadi Ongoing — tidak perlu intervensi Supervisor.
6. **Shift 3 cross-midnight**: Kalkulasi range shift 3 (23:00–07:00) harus hati-hati menambah hari pada `end`, bukan exception khusus terpisah.
7. **Optimistic locking baru sebagian jalan**: `RowVersion` sudah diimplementasi penuh di `UpdateActualQtyAsync`, belum diterapkan ke operasi lain yang berpotensi race condition (misal `SetDowntime` dari 2 sumber bersamaan).
8. **Login page beda total dari halaman lain**: Tema dark blueprint dengan animasi, demo quick-login cards (klik → auto-fill + typewriter effect), TIDAK memuat `_Layout.cshtml` sama sekali.
9. **Tidak ada Migration EF Core berarti tidak ada rollback otomatis**: Hapus kolom/tabel harus manual via SQL juga, hati-hati saat develop fitur yang sering bongkar-pasang skema.
10. **Material Symbols butuh `font-variation-settings`**: Icon kadang tidak terisi (outline kosong) kalau CSS `font-variation-settings: 'FILL' 0` tidak diset — sudah ada di `_Layout.cshtml`, jangan dihapus saat refactor CSS.
