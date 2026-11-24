# TransCopy — Konteks Arsitektur

## Prinsip Arsitektur

- Pertahankan pemrosesan dokumen tetap lokal di aplikasi desktop Windows.
- Pisahkan UI, orkestrasi aplikasi, aturan domain, dan adapter infrastruktur.
- Perlakukan translation provider sebagai adapter yang dapat dipertukarkan melalui satu antarmuka provider.
- Batasi tanggung jawab backend proxy: autentikasi, otorisasi, pengelolaan kredensial provider, penerusan request, dan metadata operasional.
- Jangan pernah menyimpan teks sumber, teks hasil ekstraksi, teks terjemahan, atau file dokumen di backend TransCopy.
- Simpan History dan kredensial desktop secara lokal; jangan sinkronkan History.
- Pertahankan file asli dan tulis hasil terjemahan sebagai file baru.
- Jika terjadi kesalahan penerjemahan/provider, hentikan proses segera; jangan melakukan retry atau berpindah provider secara diam-diam.
- Gunakan I/O asynchronous dan jangan menjalankan pekerjaan panjang di UI thread.
- Keputusan produk berada di `project-overview.md`; perbarui file ini ketika batas sistem atau keputusan penyimpanan berubah.

## Teknologi

| Lapisan | Teknologi | Peran |
|---|---|---|
| Framework desktop | C# / .NET | Runtime aplikasi desktop Windows |
| UI desktop | Avalonia UI | Framework UI; target rilis awal Windows |
| Arsitektur desktop | MVVM; CommunityToolkit.Mvvm direkomendasikan | Pemisahan state dan command UI |
| Dependency injection/konfigurasi | Microsoft.Extensions.DependencyInjection / Configuration / Logging | Komposisi aplikasi dan konfigurasi |
| Pemrosesan DOCX | Open XML SDK | Membaca, memeriksa, dan mengubah struktur paket DOCX |
| Ekstraksi teks PDF | PdfPig | Mengekstrak teks dan informasi posisi dari PDF berbasis teks |
| Rendering PDF | Binding PDFium | Merender halaman PDF secara lokal untuk analisis/rekonstruksi |
| Pembuatan/manipulasi PDF | PDFsharp | Membuat dan memanipulasi output PDF |
| OCR | Tesseract, dibundel secara lokal | OCR untuk PDF hasil pemindaian; data Inggris dan Indonesia dibundel |
| Database lokal desktop | SQLite | History penerjemahan dan metadata lokal non-rahasia |
| Penyimpanan rahasia | Windows Credential Manager | Menyimpan API Key BYOK pengguna |
| Translation provider | Google Cloud Translation, DeepL, Gemini | Engine penerjemahan cloud |
| Backend API | ASP.NET Core Web API | Layanan akun dan Developer API proxy |
| Database backend | PostgreSQL | Akun, status persetujuan, konfigurasi provider, dan metadata operasional |
| Autentikasi | Google Sign-In dengan validasi server; OAuth/OIDC Authorization Code + PKCE direkomendasikan untuk desktop | Identitas pengguna dan akses akun |
| Admin UI | Aplikasi web ASP.NET Core terpisah; Blazor Web App direkomendasikan | Persetujuan dan pengelolaan akun admin |
| Installer | Installer Windows dengan Tesseract dan data bahasa dasar yang dibundel | Memasang/memperbarui aplikasi desktop dan aset OCR |

Versi library, pilihan binding PDFium, teknologi installer, dan versi SDK provider harus dipilih serta dikunci saat implementasi setelah pemeriksaan lisensi dan kompatibilitas.

## Batas Sistem

### Desktop

- `TransCopy.Desktop` — view Avalonia, view model, siklus hidup aplikasi, integrasi system tray, radial-menu window, floating progress window, dan interaksi pengguna.
- `TransCopy.Application` — use case dan orkestrasi: menerima file, memeriksa format, mengekstrak konten, melindungi elemen, melakukan chunking, memanggil penerjemah, merekonstruksi output, memperbarui progress, menulis History, dan membersihkan file sementara.
- `TransCopy.Domain` — model dan aturan inti: document job, pemilihan provider, ketersediaan bahasa, protected span, penamaan output, catatan History, dan status job.
- `TransCopy.Infrastructure` — adapter Open XML/PDF/OCR, client provider, repository SQLite, adapter Windows Credential Manager, akses filesystem, dan logging.
- `TransCopy.Contracts` — DTO yang dibagikan antar-batas desktop/backend hanya jika stabil dan diperlukan; hindari berbagi entity persistence.

### Backend

- `TransCopy.Backend.Api` — endpoint ASP.NET Core, middleware autentikasi, otorisasi, validasi, dan komposisi dependency.
- `TransCopy.Backend.Application` — use case persetujuan akun, orkestrasi proxy provider, dan use case metadata operasional.
- `TransCopy.Backend.Domain` — status akun, state persetujuan, role, dan invariant backend.
- `TransCopy.Backend.Infrastructure` — persistence PostgreSQL, validasi identitas Google, kredensial provider developer, adapter provider, dan logging operasional.
- `TransCopy.Admin` — Admin Dashboard berbasis web yang terpisah. Implementasi yang direkomendasikan: Blazor Web App menggunakan application service backend atau endpoint admin yang diamankan.
- `TransCopy.Tests` — unit test, integration test, dan contract test; pisahkan sesuai kebutuhan desktop dan backend.

Desktop dan backend dapat berada dalam satu repository/solution, tetapi harus tetap menjadi proses yang dapat dijalankan dan di-deploy secara terpisah. Jangan membuat project backend bergantung pada project UI Avalonia.

## Model Penyimpanan

### SQLite Desktop

Hanya menyimpan metadata aplikasi lokal, termasuk:
- Field History penerjemahan: nama file sumber, timestamp, bahasa tujuan, provider, status berhasil/gagal, lokasi output, durasi, dan ukuran file sumber.
- Preferensi lokal yang bukan rahasia, jika diperlukan.
- Status persetujuan dan preferensi bahasa/radial jika sesuai untuk profil pengguna lokal.

History disimpan tanpa batas waktu sampai pengguna menghapusnya. History tidak disinkronkan ke backend.

### Windows Credential Manager

Menyimpan API Key BYOK pengguna per provider. Jangan menyimpan key sebagai teks biasa di SQLite, JSON settings, log, crash report, atau source control.

### Filesystem Lokal

- File input asli tidak berubah.
- Output terjemahan yang selesai disimpan sesuai aturan lokasi output hybrid.
- Teks hasil ekstraksi sementara, halaman hasil render, hasil OCR sementara, dan artefak rekonstruksi yang belum selesai dihapus setelah proses berhasil atau gagal.
- Paket bahasa OCR tambahan diunduh ke direktori data aplikasi lokal yang dikelola.

### PostgreSQL

Menyimpan:
- Identitas akun pengguna dan Google subject identifier.
- Status akun dan metadata persetujuan.
- Role dan metadata otorisasi admin.
- Metadata konfigurasi akses provider (bukan rahasia BYOK pengguna).
- Metadata operasional minimum yang diperlukan untuk keamanan, pencegahan penyalahgunaan, dan operasi layanan.

Tidak menyimpan:
- Dokumen sumber.
- Teks hasil ekstraksi.
- Teks terjemahan.
- Konten halaman OCR.
- History pengguna.
- API Key BYOK pengguna.

### Kredensial Provider Backend

Kredensial Developer API disimpan di sisi server menggunakan secret store terkelola atau konfigurasi environment yang dilindungi. Kredensial tersebut tidak boleh ditanam di aplikasi desktop atau dikirim kembali ke client.

## Model Autentikasi dan Akses

- Akun Google apa pun boleh mendaftar/login.
- Backend memvalidasi identitas Google di sisi server; jangan mempercayai klaim email/profil yang dikirim client tanpa validasi.
- Gunakan alur OAuth/OIDC yang aman untuk desktop melalui system browser dan PKCE jika didukung. Backend menerbitkan application access token berumur pendek dan mengelola refresh credential secara aman.
- Akun baru berstatus `Pending Approval`.
- Akun pending dapat menggunakan BYOK tetapi tidak dapat menggunakan Developer API proxy.
- Akun approved dapat menggunakan BYOK atau Developer API proxy.
- Akun rejected dan Disabled tidak dapat menggunakan layanan penerjemahan melalui TransCopy.
- Akses Admin Dashboard memerlukan role admin secara eksplisit; persetujuan akun pengguna tidak otomatis memberikan hak admin.
- Setiap request Developer API proxy harus mengautentikasi pengguna dan memeriksa status akun serta hak akses provider terbaru.
- Request BYOK dikirim dari desktop langsung ke provider yang dipilih; key diambil dari Windows Credential Manager saat runtime.
- Request Developer API dikirim melalui backend proxy yang terautentikasi. Kredensial provider tetap berada di backend.
- Persetujuan cloud pertama kali harus tercatat secara lokal dan diperiksa sebelum teks penerjemahan dikirim. Pengguna dapat meninjau/mencabut/mengubah persetujuan melalui Settings.

## Alur Data Dokumen dan Penerjemahan

1. Desktop menerima satu file yang di-drop dan mengidentifikasi DOCX atau PDF.
2. Adapter ekstraksi lokal membaca struktur dan teks dokumen.
3. Untuk halaman PDF hasil pemindaian, OCR Tesseract lokal menghasilkan teks dan informasi bounding sesuai dukungan library.
4. Tahap perlindungan mengidentifikasi references, DOI, URL, rumus matematika, dan source code. Protected span dikeluarkan dari penerjemahan dan dikembalikan tanpa perubahan.
5. Semua elemen teks lain yang dapat diekstrak dipetakan ke lokasi stabil dalam dokumen.
6. Paragraph-aware chunking mengelompokkan paragraf sesuai batas provider. Paragraf yang terlalu besar dipecah berdasarkan batas kalimat lalu disusun kembali.
7. Setiap chunk diterjemahkan dengan satu paragraf sebelumnya dan satu paragraf sesudahnya sebagai konteks jika tersedia; teks yang hanya berfungsi sebagai konteks tidak dimasukkan ke output.
8. Provider terpilih dipanggil melalui mode BYOK langsung atau mode Developer API proxy.
9. Desktop memetakan teks terjemahan kembali ke struktur asli dan merekonstruksi DOCX/PDF secara lokal.
10. Output PDF diberi lapisan teks yang dapat dicari/dipilih.
11. Output disimpan dengan suffix penamaan dan penambahan nomor jika terjadi konflik nama.
12. Catatan History lokal ditulis dan file sementara dihapus.

## Invariant

1. Dokumen input asli tidak pernah diubah atau ditimpa.
2. Konten dokumen diproses secara lokal kecuali teks yang memang dikirim ke provider cloud pilihan pengguna.
3. Backend TransCopy tidak menyimpan konten dokumen.
4. API Key BYOK tidak pernah masuk ke SQLite, file settings biasa, log, atau backend.
5. Developer API Key tidak pernah masuk ke binary desktop atau konfigurasi client.
6. References, DOI, URL, rumus matematika, dan source code selalu dilindungi dari penerjemahan.
7. Teks yang tertanam di gambar/diagram/screenshot dibiarkan tidak berubah.
8. Provider yang dipilih tetap sama selama satu job; tidak ada fallback provider otomatis.
9. Kesalahan provider/penerjemahan langsung menghentikan job; tidak ada retry otomatis.
10. UI tidak menyediakan pembatalan setelah penerjemahan dimulai, dan aplikasi mencegah Exit normal selama job aktif.
11. Output yang berhasil mempertahankan format sumber; jangan diam-diam mengonversi format sebagai jalan pintas pemulihan.
12. Artefak sementara dihapus setelah berhasil atau gagal; file asli dan output yang selesai tetap disimpan.
13. History desktop tetap lokal dan tidak disinkronkan ke PostgreSQL.
14. Operasi khusus admin memerlukan otorisasi admin di sisi server secara eksplisit.

## Rekomendasi Permukaan Backend API

Jaga endpoint tetap sempit dan memiliki versi. Route dan DTO yang tepat ditentukan saat penyusunan API contract.

- Endpoint autentikasi/sesi untuk penyelesaian Google Sign-In dan siklus hidup token.
- Endpoint profil/status akun.
- Endpoint Developer Translation Proxy dengan kontrak request yang tidak bergantung pada UI provider tertentu.
- Endpoint admin untuk daftar akun, persetujuan, penolakan, aktivasi/nonaktivasi.
- Endpoint health/readiness yang tidak mengekspos rahasia atau data pribadi.

Jangan membuat endpoint upload dokumen. Request penerjemahan hanya membawa potongan teks dan konteks minimum yang diperlukan provider. Hindari logging body request/response.

## Kegagalan dan Siklus Hidup Job

Status job lokal yang direkomendasikan:
- `Queued` (hanya state internal sementara; tidak ada UI antrean batch)
- `Inspecting`
- `Extracting`
- `Protecting`
- `Chunking`
- `Translating`
- `Reconstructing`
- `Saving`
- `Succeeded`
- `Failed`

Progress window untuk pengguna hanya menampilkan indikator lingkaran dan persentase. Tahap internal boleh digunakan untuk perhitungan progress dan diagnostik, tetapi tidak ditampilkan.

Jika terjadi kesalahan provider, ekstraksi, OCR, atau rekonstruksi:
- Hentikan segera.
- Jangan melakukan retry.
- Jangan berpindah provider.
- Hapus artefak sementara yang belum selesai.
- Catat History dengan status gagal.
- Tutup progress UI dan tampilkan pesan kesalahan sederhana.

## Rekomendasi Struktur Solution

```text
TransCopy.sln
src/
  TransCopy.Desktop/
  TransCopy.Application/
  TransCopy.Domain/
  TransCopy.Infrastructure/
  TransCopy.Contracts/
  TransCopy.Backend.Api/
  TransCopy.Backend.Application/
  TransCopy.Backend.Domain/
  TransCopy.Backend.Infrastructure/
  TransCopy.Admin/
tests/
  TransCopy.Desktop.Tests/
  TransCopy.Application.Tests/
  TransCopy.Backend.Tests/
  TransCopy.IntegrationTests/
docs/
  project-overview.md
  architecture.md
  code-standards.md
  ui-context.md
  ai-workflow-rules.md
  progress-tracker.md
```

Struktur ini merupakan titik awal yang direkomendasikan, bukan pernyataan bahwa implementasi sudah tersedia.
