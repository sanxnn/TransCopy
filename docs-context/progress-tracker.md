# TransCopy — Pelacak Progres

## Fase Saat Ini

- **Konsolidasi spesifikasi selesai; implementasi belum dimulai.**
- Keputusan produk dari diskusi klarifikasi telah dimasukkan ke file konteks proyek.
- Dokumen starter yang diunggah telah diganti dengan dokumentasi khusus TransCopy pada paket output ini.
- Belum ada kode aplikasi yang dibuat atau diuji.

## Tujuan Saat Ini

- Memulai implementasi berdasarkan spesifikasi TransCopy yang telah didokumentasikan.
- Tujuan implementasi pertama: membangun .NET solution, kerangka project, pipeline build, dan baseline test tanpa menambahkan fitur produk terlalu dini.

## Selesai

### Keputusan Produk dan UX

- Target desktop Windows.
- C#/.NET dengan Avalonia UI.
- Interaksi radial terinspirasi Filee dan Main Window terinspirasi Windows Fluent.
- Aplikasi berorientasi berjalan di background; tombol X Main Window meminimalkan ke system tray.
- Perilaku startup dapat dikonfigurasi.
- Sidebar Main Window: Home, History, Settings, About.
- Konten Home Overview telah ditentukan.
- Bagian Settings yang dikelompokkan telah ditentukan.
- Tema Light, Dark, dan Follow System.
- Shortcut global dapat dikonfigurasi; tahan shortcut sambil menyeret satu file.
- Tata letak radial tetap, maksimal delapan slot bahasa.
- Bahasa dapat diaktifkan/dinonaktifkan dan diurutkan ulang.
- Tata letak ringkas jika bahasa aktif kurang dari delapan.
- Hover lalu lepaskan di atas bahasa akan langsung memilih; tanpa hover timer.
- Lepas di luar slot bahasa membatalkan pemilihan.
- Penerjemahan langsung menggunakan provider default dari Settings.
- Floating progress berbentuk lingkaran dengan persentase.
- Tidak ada pembatalan oleh pengguna; proses sukses selesai tanpa notifikasi.
- Gagal secara langsung tanpa retry otomatis, dengan pop-up kesalahan sederhana.
- Exit aplikasi dicegah selama penerjemahan aktif dan pesan penjelasan ditampilkan.

### Keputusan Dokumen dan Penerjemahan

- DOCX dan PDF didukung.
- Terjemahkan semua teks dokumen yang dapat diekstrak.
- Selalu lindungi references, DOI, URL, rumus matematika, dan source code.
- Teks yang tertanam di gambar, diagram, chart, dan screenshot dibiarkan tidak berubah.
- Adaptive Preservation.
- Output PDF dapat dicari dan dipilih.
- Ekstraksi dokumen dan OCR dilakukan secara lokal.
- Tesseract dibundel; data bahasa OCR Inggris dan Indonesia dibundel; bahasa tambahan dapat diunduh.
- Open XML SDK untuk DOCX.
- Stack PDF open-source: PdfPig, PDFium, PDFsharp.
- Chunking berdasarkan paragraf.
- Paragraf yang terlalu besar dipecah berdasarkan batas kalimat lalu disusun kembali.
- Satu paragraf sebelum dan satu sesudah digunakan sebagai konteks jika tersedia.
- Tidak ada fitur glossary.
- Google Cloud Translation, DeepL, dan Gemini didukung.
- Provider default dipilih melalui Settings; ketersediaan bahasa mengikuti provider tersebut.

### Keputusan Penyimpanan, History, dan Privasi

- Pemrosesan satu file; tidak ada penerjemahan batch.
- Lokasi output hybrid: folder sumber terlebih dahulu, folder output yang dikonfigurasi sebagai fallback.
- Nama file menggunakan suffix; konflik nama diselesaikan dengan penambahan nomor.
- File asli tidak pernah ditimpa.
- History lokal di SQLite disimpan tanpa batas waktu sampai dihapus manual.
- History dapat dicari berdasarkan nama file; filter berdasarkan bahasa, provider, dan status.
- Hapus satu catatan atau seluruh catatan dengan konfirmasi.
- Klik History yang berhasil membuka folder output; klik History yang gagal menampilkan pesan kesalahan sederhana.
- File sementara otomatis dihapus setelah berhasil maupun gagal.
- Persetujuan pertama kali diperlukan sebelum teks dikirim ke provider cloud.
- Backend menerapkan No Content Retention.
- Penanganan data di sisi provider tetap mengikuti ketentuan masing-masing provider.

### Keputusan Backend dan Akun

- ASP.NET Core Web API.
- Database backend PostgreSQL.
- Google Sign-In; akun Google apa pun boleh mendaftar.
- Akun baru memerlukan persetujuan admin untuk akses Developer API.
- Akun Pending: BYOK saja.
- Akun Approved: BYOK + Developer API.
- Akun Rejected/Disabled: tidak memiliki akses penerjemahan.
- Admin Dashboard berbasis web yang terpisah.
- Mode API per provider: Developer API proxy atau My API Key (BYOK).
- BYOK disimpan di Windows Credential Manager.
- Developer provider key hanya disimpan di sisi server.
- Tidak ada sistem subscription atau billing pada cakupan awal.

## Sedang Dikerjakan

- Tidak ada. Implementasi belum dimulai.

## Berikutnya

1. Buat `TransCopy.sln` dan kerangka project sesuai `architecture.md`.
2. Konfigurasikan nullable reference types, analyzer, dependency injection, logging, dan test project.
3. Tambahkan shell desktop Avalonia minimal dengan theme resource dan navigasi sidebar.
4. Tambahkan ASP.NET Core API minimal dan konektivitas PostgreSQL tanpa mengimplementasikan proxy provider terlebih dahulu.
5. Tambahkan verifikasi build/CI menggunakan `dotnet build` dan `dotnet test`.
6. Implementasikan local settings, siklus hidup tray, dan shortcut global sebagai unit fitur terpisah.
7. Implementasikan inspeksi dokumen dan ekstraksi DOCX sebelum rekonstruksi PDF.
8. Implementasikan deteksi elemen terlindungi beserta test sebelum integrasi penerjemahan.

## Pertanyaan Terbuka / Keputusan Implementasi yang Perlu Divalidasi

Pengguna meminta agar asisten menggunakan rekomendasi teknis yang netral untuk keputusan implementasi yang belum ditentukan, bukan melanjutkan rangkaian pertanyaan produk. Hal berikut merupakan pilihan implementasi yang divalidasi saat pengembangan, bukan hambatan yang mengharuskan kuesioner tambahan:

- Target framework .NET dan versi package yang tepat.
- Binding PDFium .NET yang tepat serta persyaratan redistribusi/lisensinya.
- Teknologi installer dan update Windows yang tepat.
- Implementasi callback Google Sign-In desktop dan siklus hidup token.
- Batas request dan penanganan rate limit provider yang tepat untuk masing-masing provider.
- Heuristik deteksi elemen terlindungi yang andal serta perilaku fallback konservatif.
- Perhitungan persentase progress yang tepat untuk ekstraksi, penerjemahan, dan rekonstruksi.
- Strategi rekonstruksi PDF untuk layout kompleks dan dokumen hasil pemindaian.
- Detail implementasi dan model deployment Admin Dashboard.
- Format suffix output/lokalisasi dan UX pemilihan folder fallback.

## Keputusan Arsitektur

- Ekstraksi desktop, OCR, rekonstruksi, History, dan pembersihan file sementara tetap lokal.
- Backend adalah proxy terautentikasi dengan cakupan sempit untuk kredensial provider developer dan layanan akun.
- Backend tidak boleh menyimpan teks dokumen atau file dokumen.
- Request BYOK dikirim langsung dari desktop ke provider; request Developer API melalui backend proxy.
- Provider penerjemah tetap sama selama satu job.
- Tidak ada retry otomatis dan tidak ada fallback provider.
- SQLite dan PostgreSQL memiliki fungsi berbeda dan tidak disinkronkan.
- Dokumen sumber tidak berubah; hasil terjemahan selalu menjadi file terpisah.
- Output PDF harus dapat dicari dan dipilih.
- Main Window adalah area pengelolaan; penerjemahan utama dimulai melalui radial menu.

## Catatan Sesi

- Enam file yang diunggah semula merupakan template awal dengan placeholder umum. Paket TransCopy ini mengganti placeholder tersebut dengan keputusan dan rekomendasi dari diskusi.
- Keputusan yang dikonfirmasi pengguna dan detail implementasi yang direkomendasikan asisten dibedakan dalam dokumentasi.
- Belum ada kode yang ditulis, di-build, atau diuji dalam pembaruan dokumentasi ini.
