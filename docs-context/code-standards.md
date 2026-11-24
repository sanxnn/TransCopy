# TransCopy — Standar Kode

## Umum

- Gunakan modul kecil dengan satu tanggung jawab yang jelas.
- Perbaiki akar masalah; jangan menambahkan lapisan workaround tanpa alasan yang terdokumentasi.
- Pisahkan UI, orkestrasi aplikasi, aturan domain, persistence, pemrosesan dokumen, dan integrasi provider.
- Jangan membuat perilaku yang bertentangan dengan `project-overview.md` atau `architecture.md`.
- Utamakan kode yang mudah dibaca dan diuji daripada abstraksi yang terlalu dini.
- Jangan mengubah kode internal library pihak ketiga.
- Gunakan dependency injection untuk adapter infrastruktur dan layanan eksternal.
- Gunakan I/O asynchronous untuk filesystem, database, dan operasi jaringan.
- Jangan memblokir UI thread Avalonia dengan parsing dokumen, OCR, penerjemahan, atau rekonstruksi.
- Gunakan structured logging, tetapi jangan pernah mencatat teks dokumen, API Key, access token, atau payload provider secara penuh.

## C# / .NET

- Aktifkan nullable reference types.
- Gunakan tipe eksplisit untuk kontrak publik dan model domain.
- Utamakan record/value object immutable untuk kontrak request/response jika sesuai.
- Gunakan `CancellationToken` untuk I/O internal dan pengelolaan shutdown aplikasi, tetapi jangan menyediakan tombol pembatalan untuk pengguna saat penerjemahan aktif. Siklus hidup aplikasi harus mencegah Exit normal selama job aktif.
- Validasi input eksternal pada batas sistem.
- Gunakan `IOptions<T>` atau konfigurasi bertipe yang setara untuk konfigurasi backend dan desktop.
- Jauhkan secret dari `appsettings.json`, source control, default installer, dan binary client.
- Gunakan analyzer dan, jika memungkinkan, perlakukan warning compiler/analyzer penting sebagai build failure.
- Kunci versi package dan periksa lisensi sebelum mengadopsi dependency.

## Avalonia UI

- Gunakan MVVM; CommunityToolkit.Mvvm direkomendasikan untuk command/property.
- View berisi markup presentasi; view model berisi state dan command UI; application service memiliki alur kerja bisnis.
- Daftarkan view model dan service melalui dependency injection.
- Gunakan compiled binding jika memungkinkan dan pastikan binding error terlihat selama pengembangan.
- Jalankan pekerjaan panjang di luar UI thread dan kirim progress melalui state yang dapat diamati.
- Gunakan window/surface terpisah untuk radial menu dan floating progress window.
- Implementasikan shortcut global dan interaksi drag melalui interaction service khusus, bukan langsung di dalam view.
- Aksi X pada Main Window meminimalkan aplikasi ke background/system tray.
- Theme harus mendukung Light, Dark, dan Follow System.
- Jangan masukkan secret provider atau konten dokumen ke debug output view model.

## Application dan Domain

- Modelkan penerjemahan sebagai satu job untuk satu file; jangan menambahkan pemrosesan batch.
- Provider yang dipilih harus eksplisit dan tetap sama selama satu job.
- Jangan melakukan retry otomatis atau berpindah provider setelah terjadi error.
- Pisahkan deteksi elemen yang dilindungi dari penerjemahan dan rekonstruksi.
- Pertahankan protected span secara persis; test harus memastikan references, DOI, URL, rumus, dan source code tidak berubah.
- Pertahankan objek gambar dan teks yang tertanam di gambar tanpa perubahan.
- Lakukan chunking pada batas paragraf; pecah paragraf yang terlalu besar pada batas kalimat dan susun kembali.
- Sertakan satu paragraf sebelumnya dan satu paragraf sesudahnya sebagai konteks jika tersedia; teks yang hanya menjadi konteks tidak boleh masuk ke output terjemahan.
- Jangan menambahkan fitur glossary pada cakupan awal.

## Pemrosesan Dokumen

- DOCX: gunakan Open XML SDK dan pertahankan package part serta relasi dokumen yang tidak secara eksplisit diubah.
- PDF: gunakan stack open-source terpilih (PdfPig, binding PDFium, PDFsharp) di balik interface agar masing-masing library dapat diganti jika diperlukan.
- OCR: jalankan Tesseract lokal yang dibundel; data bahasa OCR dipisahkan dari kode aplikasi.
- Perlakukan hasil OCR PDF hasil pemindaian sebagai lapisan teks untuk rekonstruksi/searchability, bukan sebagai izin untuk mengedit teks di dalam gambar.
- Pertahankan format sumber secara default.
- Terapkan Adaptive Preservation: pertahankan hierarki, style, tabel, gambar, dan tata letak sejauh praktis; izinkan penyesuaian tata letak ketika panjang terjemahan mengharuskannya.
- Jika rekonstruksi tidak dapat menghasilkan dokumen yang valid dan terbaca, gagalkan proses daripada diam-diam membuat output rusak.
- Selalu tulis ke path output baru; jangan pernah menimpa sumber.
- File ekstraksi, rendering, OCR, dan output parsial sementara harus dibersihkan setelah proses berhasil maupun gagal.

## Integrasi Provider

- Definisikan satu interface translation provider dan adapter khusus untuk Google Cloud Translation, DeepL, serta Gemini.
- Simpan batas request dan format request khusus provider di dalam adapter masing-masing.
- Pilih satu provider default melalui Settings; provider tidak berubah selama satu job.
- Buat chunk berdasarkan paragraf dengan tetap mematuhi batas provider.
- Jika paragraf terlalu besar, pecah berdasarkan batas kalimat.
- Kirim satu paragraf sebelum dan satu paragraf sesudah sebagai konteks jika tersedia, tanpa memasukkan paragraf konteks tersebut ke output terjemahan.
- Hentikan proses segera jika provider error; tidak ada retry otomatis dan tidak ada fallback provider.
- BYOK: ambil key pengguna dari Windows Credential Manager saat runtime dan kirim request langsung dari desktop ke provider.
- Developer API: panggil backend proxy yang terautentikasi; jangan menanam developer key di kode desktop.
- Jangan mencatat API Key, access token, teks sumber, teks terjemahan, atau body request provider ke log.

## Backend API

- Gunakan ASP.NET Core Web API dengan request/response DTO yang eksplisit.
- Validasi payload request sebelum logika aplikasi dijalankan.
- Terapkan autentikasi, status akun, hak akses provider, dan otorisasi sebelum proxy atau perubahan data dilakukan.
- Route admin memerlukan role admin; persetujuan akun tidak berarti pengguna memiliki hak admin.
- Validasi identitas Google di sisi server.
- Gunakan alur OAuth/OIDC desktop dengan PKCE jika didukung.
- Gunakan access token berumur pendek dan pengelolaan refresh token yang aman.
- Terapkan rate limiting dan batas ukuran request pada endpoint translation proxy.
- Hindari endpoint upload dokumen; terima hanya potongan teks dan konteks minimum yang dibutuhkan provider.
- Jangan menyimpan teks dokumen atau payload provider.
- Simpan kredensial provider developer di secret store server atau konfigurasi environment yang dilindungi.
- Kembalikan kontrak response yang konsisten, dapat diprediksi, dan memiliki versi; error untuk pengguna harus aman.
- Jangan mengekspos stack trace, secret, atau kredensial provider kepada client.

## Data dan Penyimpanan

- SQLite hanya untuk History desktop lokal dan metadata lokal non-rahasia.
- PostgreSQL untuk akun server, status persetujuan, role, dan metadata operasional yang diperlukan.
- Windows Credential Manager adalah satu-satunya lokasi penyimpanan yang disetujui untuk secret BYOK.
- History disimpan tanpa batas waktu sampai dihapus pengguna.
- Jangan sinkronkan History ke backend.
- Jangan menyimpan dokumen sumber, dokumen terjemahan, hasil OCR, atau potongan teks di PostgreSQL.
- Penamaan output: pola yang direkomendasikan `{originalName}_translated_{targetLanguage}.{extension}`.
- Jika nama output sudah ada, tambahkan nomor urut (`_1`, `_2`, ...); jangan menimpa.
- Lokasi output hybrid: folder sumber terlebih dahulu, folder output yang dikonfigurasi sebagai fallback.

## Keamanan dan Privasi

- Minta persetujuan pertama kali sebelum mengirim teks dokumen ke provider cloud.
- Izinkan pengguna meninjau/mengubah persetujuan melalui Settings.
- Jelaskan bahwa provider cloud memproses teks yang dikirim sesuai kebijakan mereka sendiri; No Content Retention TransCopy hanya berlaku untuk backend TransCopy.
- Gunakan log berbasis metadata saja dan minimalkan data pribadi.
- Lindungi kredensial lokal dengan Windows Credential Manager.
- Gunakan HTTPS untuk seluruh trafik backend/provider.
- Jangan menyatakan bahwa tidak ada data yang keluar dari perangkat: teks untuk penerjemahan dikirim ke provider cloud yang dipilih.

## Pengujian

- Buat unit test untuk deteksi elemen terlindungi dan preservasi round-trip.
- Buat unit test untuk chunking paragraf, pemecahan kalimat, dan pengecualian teks konteks dari output.
- Uji penamaan output, penambahan nomor ketika konflik, dan fallback lokasi output hybrid.
- Uji bahwa file sumber tidak berubah.
- Uji bahwa file sementara dihapus saat proses berhasil maupun gagal.
- Uji persistence History, pencarian, filter, penghapusan, dan retensi tanpa batas waktu.
- Uji adapter provider menggunakan mock HTTP response dan kasus error provider.
- Uji bahwa provider error tidak memicu retry atau fallback.
- Uji status akun dan matriks akses: Pending = BYOK saja; Approved = BYOK + Developer API; Rejected/Disabled = tidak ada akses penerjemahan.
- Uji bahwa log dan database backend tidak menerima konten dokumen.
- Uji perilaku UI: pemilihan saat mouse dilepas di radial menu, pembatalan saat dilepas di luar slot, tanpa hover timer, progress persentase lingkaran, sukses tanpa notifikasi, pop-up gagal sederhana, tanpa tombol cancel, dan pencegahan Exit selama proses aktif.

## Organisasi File

- `TransCopy.Desktop/` — view Avalonia, view model, siklus hidup aplikasi, system tray, radial menu, progress window.
- `TransCopy.Application/` — use case dan orkestrasi.
- `TransCopy.Domain/` — aturan bisnis dan model inti.
- `TransCopy.Infrastructure/` — persistence, library dokumen, OCR, client provider, integrasi OS.
- `TransCopy.Backend.Api/` — endpoint HTTP, middleware, autentikasi, composition root.
- `TransCopy.Backend.Application/` — use case backend.
- `TransCopy.Backend.Domain/` — domain akun dan akses.
- `TransCopy.Backend.Infrastructure/` — PostgreSQL, identitas Google, kredensial provider developer.
- `TransCopy.Admin/` — UI web admin.
- `tests/` — unit test, integration test, dan contract test.
- `docs/` — konteks proyek dan dokumentasi arsitektur.
