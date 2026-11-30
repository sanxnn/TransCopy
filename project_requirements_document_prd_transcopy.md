# Project Requirements Document (PRD)

**Nama Proyek:** TransCopy

**Versi Dokumen:** 1.1

**Status Proyek:** Siap Implementasi (Spesifikasi Final)

**Target Platform:** Windows Desktop (Client) & Cloud Web API (Backend & Admin)

## 1. Ringkasan Eksekutif & Tujuan Produk

### 1.1 Gambaran Umum

**TransCopy** adalah aplikasi penerjemah dokumen berbasis desktop Windows yang dirancang untuk memproses dokumen akademik, teknis, dan umum (format **DOCX** dan **PDF**) secara cepat tanpa merusak struktur dan integritas kontennya.

Interaksi utama aplikasi ini mengadopsi *radial menu* / **Donut Toolbar** (terinspirasi dari Filee) yang dipicu melalui *global shortcut* saat pengguna menyeret (*drag-and-drop*) satu dokumen. Pemrosesan ekstraksi teks, OCR (*Optical Character Recognition*), perlindungan elemen non-teks/teknis, hingga rekonstruksi file dilakukan sepenuhnya secara **lokal** di perangkat pengguna, sementara proses penerjemahan menggunakan layanan cloud pihak ketiga (**Google Cloud Translation**, **DeepL**, atau **Gemini**).

### 1.2 Tujuan Utama

1. **Kecepatan Interaksi:** Memungkinkan penerjemahan satu dokumen secara instan via *drag-and-drop* + *global shortcut* ke *Donut Toolbar* (radial menu).

2. **Integritas Konten (Adaptive Preservation):** Menerjemahkan teks yang dapat diekstrak sambil melindungi daftar pustaka, DOI, URL, rumus matematika, kode program, serta mempertahankan teks di dalam gambar tanpa mengubah tata letak secara destruktif.

3. **Dukungan Dokumen Komprehensif:** Mendukung DOCX yang dapat diedit, PDF berbasis teks, maupun PDF hasil pemindaian (*scanned PDF*) dengan hasil akhir PDF yang tetap dapat dicari (*searchable*).

4. **Privasi & Keamanan Lokal:** Menjaga riwayat (*History*), file sementara, dan *API Key* pengguna (BYOK) tetap lokal tanpa sinkronisasi konten dokumen ke server TransCopy (*No Content Retention*).

5. **Fleksibilitas Akses Provider:** Mendukung mode *Bring Your Own Key* (BYOK) maupun akses melalui *Developer API Proxy* terautentikasi.

### 1.3 Batasan Cakupan (Scope)

| Dalam Cakupan (In-Scope) | Di Luar Cakupan (Out-of-Scope) | 
| ----- | ----- | 
| Aplikasi Desktop Windows (C# / .NET + Avalonia UI) | Dukungan macOS dan Linux pada rilis awal | 
| Pemrosesan satu file per operasi (DOCX & PDF) | Pemrosesan *batch* / banyak file sekaligus | 
| OCR lokal (Tesseract) untuk PDF hasil scan | Menerjemahkan/mengedit teks di dalam gambar/diagram | 
| Provider: Google Cloud Translation, DeepL, Gemini | *Fallback* provider otomatis atau *auto-retry* saat error | 
| Mode API: BYOK & Developer API Proxy | Sistem *subscription*, *billing*, atau pembayaran | 
| Backend ASP.NET Core, PostgreSQL, & Admin Web UI | Penyimpanan dokumen atau *History* di cloud | 
| Navigasi Desktop: General Settings, Shortcuts Settings, Donut Toolbar, Theme | Fitur *glossary* / kamus istilah kustom, ekspor CSV History | 

## 2. Arsitektur Sistem & Tech Stack

### 2.1 Prinsip Arsitektur

* **Local-First Document Processing:** Ekstraksi, OCR, *chunking*, dan rekonstruksi dokumen berjalan di thread latar belakang (*asynchronous I/O*) pada aplikasi desktop.

* **Strict No Content Retention:** Backend TransCopy hanya bertindak sebagai gerbang autentikasi, otorisasi, dan *proxy* request teks; tidak pernah menyimpan file dokumen atau teks terjemahan.

* **Fail-Fast & No Silent Fallback:** Jika terjadi kegagalan pada provider atau pemrosesan dokumen, proses langsung dihentikan tanpa mencoba ulang otomatis atau berpindah provider.

* **Immutability of Source:** File asli pengguna tidak pernah diubah atau ditimpa.

### 2.2 Teknologi & Komponen Sistem

* **Desktop Client (`TransCopy.Desktop`, `Application`, `Domain`, `Infrastructure`):**

  * **Runtime & UI:** C# / .NET, Avalonia UI (pola MVVM dengan `CommunityToolkit.Mvvm`).

  * **Pemrosesan DOCX:** Open XML SDK.

  * **Pemrosesan PDF & OCR:** PdfPig (ekstraksi teks), PDFium binding (rendering lokal), PDFsharp (manipulasi/pembuatan output PDF), Tesseract OCR (dibundel dengan data bahasa Inggris & Indonesia).

  * **Penyimpanan Lokal:** SQLite (metadata & History), Windows Credential Manager (penyimpanan rahasia *API Key* BYOK).

* **Backend & Admin (`TransCopy.Backend.Api`, `Application`, `Domain`, `Infrastructure`, `TransCopy.Admin`):**

  * **Framework:** ASP.NET Core Web API & Blazor Web App (Admin Dashboard).

  * **Database:** PostgreSQL.

  * **Autentikasi:** Google Sign-In (OAuth 2.0 / OIDC Authorization Code + PKCE).

## 3. Persyaratan Fungsional (Functional Requirements)

### 3.1 Autentikasi, Akun, & Hak Akses (FR-AUTH)

* **FR-AUTH-01:** Pengguna masuk ke aplikasi desktop menggunakan akun Google apa pun melalui alur OAuth/OIDC di *system browser* dengan validasi sisi server.

* **FR-AUTH-02:** Akun yang baru mendaftar otomatis berstatus `pending_approval`.

* **FR-AUTH-03:** Matriks hak akses berdasarkan status akun:

  * `pending_approval`: Hanya dapat menggunakan mode **BYOK** (*My API Key*).

  * `approved`: Dapat menggunakan mode **BYOK** maupun **Developer API** (via backend proxy).

  * `rejected` / `disabled`: Tidak dapat menggunakan layanan penerjemahan apa pun melalui TransCopy.

* **FR-AUTH-04:** Hak akses *Admin Dashboard* dipisahkan menggunakan tabel `user_roles` (role `admin`). Menyetujui akun pengguna tidak otomatis menjadikannya admin.

* **FR-AUTH-05:** Sebelum pengiriman teks pertama kali ke cloud, aplikasi wajib meminta persetujuan eksplisit (*Cloud Translation Consent*) yang disimpan secara lokal dan dapat diubah di menu pengaturan.

### 3.2 Interaksi Donut Toolbar (Radial Menu) & Shortcut (FR-UI)

* **FR-UI-01:** Aplikasi berjalan di latar belakang (*System Tray*). Menekan tombol tutup (`X`) pada Main Window akan meminimalkan aplikasi ke *System Tray*, bukan menutup proses.

* **FR-UI-02:** Pengguna menahan *global shortcut* (default: `F8`, dapat dikonfigurasi pada menu **Shortcuts Settings**) sambil menyeret (*drag*) satu file DOCX atau PDF untuk memunculkan **Donut Toolbar** (Radial Menu) di dekat kursor.

* **FR-UI-03:** *Donut Toolbar* menampilkan maksimal **8 slot bahasa** yang dikonfigurasi pada menu **Donut Toolbar** dan didukung oleh provider default saat ini. Jika bahasa aktif kurang dari 8, slot kosong disembunyikan dan slot aktif didistribusikan secara seimbang.

* **FR-UI-04:** Pemilihan bahasa terjadi seketika saat tombol mouse dilepas di atas sektor bahasa target (tanpa *hover/dwell timer*). Melepaskan tombol mouse di luar sektor bahasa akan membatalkan aksi dan menutup menu.

### 3.3 Pemrosesan Dokumen & Perlindungan Konten (FR-DOC)

* **FR-DOC-01:** Sistem mengidentifikasi format dokumen (DOCX atau PDF) dan menolak format lain.

* **FR-DOC-02:** Untuk PDF hasil pemindaian (tidak memiliki lapisan teks), sistem menjalankan Tesseract OCR lokal untuk mengekstrak teks beserta koordinatnya.

* **FR-DOC-03 (Protected Spans):** Sistem mendeteksi dan mengecualikan elemen berikut dari proses penerjemahan (dikembalikan persis seperti aslinya):

  1. Daftar pustaka (*References* / *Bibliography*).

  2. Pengenal DOI (*Digital Object Identifier*).

  3. Tautan / URL.

  4. Rumus matematika.

  5. Blok atau potongan kode program (*Source Code*).

* **FR-DOC-04 (Image Preservation):** Teks yang tertanam di dalam gambar, diagram, bagan, atau *screenshot* dibiarkan utuh (tidak diedit/ditimpa). Teks caption di luar gambar tetap diterjemahkan.

* **FR-DOC-05 (Chunking & Konteks):** Teks yang dapat diterjemahkan dikelompokkan berdasarkan batas paragraf sesuai kapasitas provider. Paragraf yang melebihi batas dipecah berdasarkan batas kalimat. Setiap *chunk* dikirim bersama **1 paragraf sebelum** dan **1 paragraf sesudah** sebagai konteks (teks konteks tidak dimasukkan ke hasil akhir).

* **FR-DOC-06 (Adaptive Preservation):** Rekonstruksi output mempertahankan hierarki heading, style, tabel, dan posisi gambar, namun mengizinkan penyesuaian pembungkusan baris (*line wrapping*) dan *pagination* jika panjang teks terjemahan berubah. Output PDF wajib memiliki lapisan teks yang dapat diseleksi dan dicari.

### 3.4 Eksekusi Penerjemahan, Progress, & Penanganan Error (FR-TRANS)

* **FR-TRANS-01:** Setelah bahasa dipilih pada *Donut Toolbar*, penerjemahan langsung berjalan menggunakan provider default tanpa dialog konfirmasi tambahan.

* **FR-TRANS-02:** Menampilkan *Floating Progress Window* berbentuk ringkas dengan indikator lingkaran dan persentase angka di tengah (misal: `72%`). Tidak menampilkan nama tahapan maupun tombol *Cancel*.

* **FR-TRANS-03:** Selama penerjemahan aktif, upaya menutup aplikasi (*Exit*) dari menu tray dicegah dengan pesan: *"Translation is in progress. Please wait until it finishes."*

* **FR-TRANS-04:** Jika berhasil (100%), *progress window* tertutup otomatis tanpa notifikasi pop-up atau membuka folder secara otomatis.

* **FR-TRANS-05:** Jika gagal, proses berhenti seketika, file sementara dihapus, *progress window* tertutup, dan muncul pop-up sederhana: *"Translation failed. Please try again."*

### 3.5 Penyimpanan Output & Riwayat Lokal (FR-DATA)

* **FR-DATA-01 (Lokasi Output Hybrid):** Hasil disimpan di folder yang sama dengan file sumber jika memiliki izin tulis; jika tidak, disimpan di *Default Save Location* yang dikonfigurasi pada menu **General Settings**.

* **FR-DATA-02 (Penamaan File):** Format penamaan `{originalName}_translated_{targetLanguage}.{extension}`. Jika file sudah ada, tambahkan akhiran angka berurut (`_1`, `_2`, dst.).

* **FR-DATA-03 (Pembersihan Artefak):** Seluruh file ekstraksi, hasil render PDF, dan hasil OCR sementara wajib dihapus setelah proses selesai (baik berhasil maupun gagal).

* **FR-DATA-04 (History Lokal):** Menyimpan metadata riwayat di SQLite secara permanen sampai dihapus pengguna. Mendukung pencarian nama file, filter (bahasa, provider, status), hapus satu/semua catatan, klik item berhasil untuk membuka folder output di File Explorer, dan klik item gagal untuk melihat pesan error sederhana.

### 3.6 Navigasi & Antarmuka Manajemen Desktop & Admin (FR-MGMT)

* **FR-MGMT-01 (Main Window & Struktur Navigasi Desktop):**
  Main Window menggunakan bilah navigasi samping (*Sidebar*) dengan struktur menu berikut:
  1. **Home:** Menampilkan logo/status aplikasi (*Running*), *global shortcut* aktif, total statistik berhasil/gagal, aktivitas penerjemahan terakhir, dan provider default.
  2. **History:** Pengelolaan riwayat penerjemahan lokal lengkap (pencarian, filter, buka folder output, detail error, dan hapus riwayat).
  3. **General Settings:** Halaman pengaturan inti aplikasi yang mencakup:
     * *Application Language:* Pengaturan bahasa antarmuka aplikasi desktop.
     * *Default Save Location:* Pemilihan folder penyimpanan fallback untuk hasil terjemahan dan mode lokasi hybrid.
     * *Startup & System Behavior:* Pengaturan menjalankan aplikasi saat Windows dimulai (*Start with Windows*).
     * *Translation Provider & Credentials:* Pemilihan provider default (Google Cloud Translation, DeepL, Gemini), pengaturan mode API (Developer API vs BYOK), manajemen paket bahasa OCR, dan status persetujuan privasi cloud (*Cloud Consent*).
  4. **Shortcuts Settings:** Halaman khusus untuk melihat, mengonfigurasi, dan mengedit kombinasi tombol *global shortcut* yang digunakan untuk memicu *Donut Toolbar* saat menyeret file, lengkap dengan validasi bentrok tombol (*keybind conflict detection*) dan opsi reset ke default (`F8`).
  5. **Donut Toolbar:** Halaman kustomisasi khusus untuk mengatur tampilan dan isi *radial menu*, meliputi:
     * Pengaktifan/penonaktifan slot bahasa tujuan (maksimal 8 slot aktif).
     * Pengaturan urutan posisi bahasa (*reordering*) pada lingkaran radial.
     * Penyesuaian daftar bahasa yang tersedia berdasarkan dukungan provider default serta pratinjau visual tata letak *Donut Toolbar*.
  6. **Theme:** Halaman khusus untuk menyetel tampilan visual aplikasi secara langsung, mendukung pilihan **Light**, **Dark**, dan **Follow System** dengan pratinjau langsung token warna pada seluruh komponen UI (Main Window, Donut Toolbar, dan Floating Progress Window).
  7. **About:** Informasi versi aplikasi, build, lisensi komponen pihak ketiga, dan tautan dokumentasi proyek.

* **FR-MGMT-02 (Admin Web UI):** Dashboard terpisah bagi admin untuk melihat daftar pengguna, menyetujui (`approved`), menolak (`rejected`), atau menonaktifkan (`disabled`) akun pengguna, serta mencatat jejak audit (`account_status_events`).

## 4. Model Data & Skema Database

### 4.1 Database Lokal Desktop (SQLite)

Digunakan hanya untuk preferensi non-rahasia dan riwayat lokal (tidak disinkronkan):

* **`app_preferences`:** Menyimpan `app_language` (pengaturan bahasa UI di *General Settings*), `theme` (`light`, `dark`, `system` dari menu *Theme*), `start_with_windows`, `global_shortcut` (dari *Shortcuts Settings*), `output_directory` (*Default Save Location*), dan status `cloud_translation_consent`.

* **`provider_preferences`:** Menyimpan konfigurasi mode akses (`developer_api` atau `byok`) dan penanda `is_default` untuk `google_cloud_translation`, `deepl`, dan `gemini`.

* **`radial_language_slots`:** Menyimpan konfigurasi menu *Donut Toolbar* hingga 8 slot bahasa (`language_code`, `display_name`, `is_enabled`, `sort_order`).

* **`translation_history`:** Menyimpan `id`, `source_file_name`, `source_file_path`, `output_file_path`, `target_language_code`, `provider`, `status`, `source_file_size_bytes`, `started_at`, `completed_at`, dan `duration_ms`.

### 4.2 Database Backend Server (PostgreSQL)

Digunakan untuk manajemen identitas, otorisasi, dan telemetri operasional minimum:

* **`users`:** `id` (UUID), `google_subject` (unique), `email`, `display_name`, `status` (`pending_approval`, `approved`, `rejected`, `disabled`), `approved_at`, `approved_by`.

* **`roles` & `user_roles`:** Pemisahan hak akses (`admin`, `user`).

* **`auth_sessions`:** Menyimpan `refresh_token_hash`, `expires_at`, dan `revoked_at`.

* **`account_status_events`:** Log audit perubahan status akun oleh admin.

* **`api_usage_events`:** Metadata penggunaan proxy (`user_id`, `provider`, `target_language_code`, `input_character_count`, `outcome`, `duration_ms`, `correlation_id`). *Catatan: Dilarang keras menyimpan teks sumber maupun hasil terjemahan.*

## 5. Persyaratan Non-Fungsional (Non-Functional Requirements)

1. **Keamanan & Kredensial:**

   * *API Key* BYOK wajib disimpan di **Windows Credential Manager**, tidak boleh ada di SQLite, file JSON konfigurasi, atau log aplikasi.

   * *Developer API Key* disimpan hanya di *secret store* / *environment variable* server backend.

   * Seluruh komunikasi jaringan menggunakan HTTPS. *Logging* hanya mencatat metadata tanpa *payload* dokumen.

2. **Performa & Responsivitas:**

   * Seluruh operasi I/O (pembacaan dokumen, OCR, panggilan HTTP, rekonstruksi file) bersifat *asynchronous* dan tidak boleh memblokir *UI thread* Avalonia.

   * Respons kemunculan dan pemilihan pada *Donut Toolbar* harus instan tanpa penundaan animasi yang menghambat alur *drag-and-drop*.

3. **Reliabilitas & Integritas Data:**

   * Jika rekonstruksi dokumen gagal menghasilkan struktur file yang valid dan dapat dibaca, sistem wajib menggagalkan proses daripada menghasilkan file korup.

4. **Kepatuhan Desain UI:**

   * Mendukung penuh palet warna semantik untuk mode **Light**, **Dark**, dan **Follow System** pada menu **Theme** dengan tipografi standar Windows (*Segoe UI* & *Cascadia Code*).

## 6. Kriteria Penerimaan (Acceptance Criteria)

* \[ \] **AC-01:** Pengguna dapat membuka *Donut Toolbar* dengan menahan *global shortcut* (yang dikonfigurasi di *Shortcuts Settings*) sambil menyeret 1 file DOCX/PDF, dan melepaskan klik di atas slot bahasa langsung memulai penerjemahan.

* \[ \] **AC-02:** Melepas klik di luar slot bahasa menutup *Donut Toolbar* tanpa memulai proses apa pun.

* \[ \] **AC-03:** Elemen *References*, DOI, URL, rumus matematika, kode program, dan teks di dalam gambar tetap utuh 100% pada dokumen hasil terjemahan.

* \[ \] **AC-04:** PDF hasil pemindaian diproses dengan Tesseract OCR lokal dan menghasilkan file PDF baru yang teksnya dapat diseleksi dan dicari.

* \[ \] **AC-05:** Akun berstatus `pending_approval` ditolak oleh *Developer API Proxy* (HTTP 403), namun tetap dapat menerjemahkan menggunakan mode BYOK.

* \[ \] **AC-06:** Ketika terjadi error dari API provider, proses berhenti seketika tanpa *retry*, file sementara dibersihkan, catatan gagal masuk ke SQLite, dan pop-up error standar muncul.

* \[ \] **AC-07:** Inspeksi terhadap database PostgreSQL dan log server membuktikan tidak ada potongan teks dokumen atau kredensial pengguna yang tersimpan.

* \[ \] **AC-08:** Pengguna dapat mengakses menu navigasi **General Settings**, **Shortcuts Settings**, **Donut Toolbar**, dan **Theme** di aplikasi desktop, dan setiap perubahan langsung tersimpan di SQLite serta diterapkan secara konsisten.