# TransCopy — Gambaran Umum Proyek

## Ringkasan Produk

TransCopy adalah aplikasi desktop Windows untuk menerjemahkan dokumen akademik, teknis, dan umum dalam format **DOCX** dan **PDF**. Interaksi utamanya menggunakan radial menu pemilihan bahasa yang terinspirasi oleh Filee: pengguna menahan shortcut global yang dapat dikonfigurasi sambil menyeret satu file, lalu melepaskan tombol mouse ketika kursor berada di atas slot bahasa tujuan. Setelah bahasa dipilih, TransCopy langsung memulai penerjemahan menggunakan provider default yang telah diatur di Settings.

TransCopy melakukan ekstraksi dokumen, OCR, pemeriksaan elemen yang harus dilindungi, dan rekonstruksi dokumen secara lokal. Teks yang akan diterjemahkan dikirim ke provider penerjemah yang dipilih (Google Cloud Translation, DeepL, atau Gemini), baik secara langsung menggunakan API Key milik pengguna (BYOK) maupun melalui backend proxy TransCopy yang terautentikasi dan menggunakan kredensial provider milik developer. Backend tidak boleh menyimpan konten dokumen.

Produk mengutamakan integritas dokumen dan keterbacaan hasil melalui pendekatan **Adaptive Preservation**: struktur, format, dan elemen yang dilindungi dipertahankan sejauh memungkinkan, sementara tata letak boleh menyesuaikan diri ketika panjang teks hasil terjemahan berubah. Hasil PDF harus tetap dapat dicari dan teksnya dapat dipilih.

## Tujuan

1. Membuat proses penerjemahan satu dokumen dapat dimulai dengan cepat melalui shortcut yang dapat dikonfigurasi dan pemilih bahasa radial.
2. Menerjemahkan seluruh teks dokumen yang dapat diekstrak, sekaligus selalu melindungi referensi, nilai DOI, URL, rumus matematika, dan source code.
3. Mempertahankan struktur dan organisasi visual dokumen sumber sedekat mungkin tanpa merusak konten.
4. Mendukung dokumen DOCX yang dapat diedit serta PDF berbasis teks maupun PDF hasil pemindaian.
5. Menjaga ekstraksi dokumen, OCR, file sementara, History, dan pengelolaan hasil tetap lokal di perangkat Windows.
6. Menyediakan Google Cloud Translation, DeepL, dan Gemini melalui antarmuka translation provider yang tidak bergantung pada provider tertentu.
7. Menyediakan opsi BYOK yang aman dan backend proxy Developer API yang terautentikasi.
8. Menjaga aplikasi tetap ringan dan berorientasi berjalan di latar belakang, dengan Main Window untuk mengelola History dan Settings.

## Alur Utama Pengguna

1. Pengguna memasang TransCopy di Windows. Installer menyertakan executable Tesseract OCR serta data bahasa OCR Inggris dan Indonesia.
2. Pengguna masuk menggunakan akun Google apa pun. Akun baru berstatus `Pending Approval`; pengguna dengan status pending dapat menggunakan BYOK, sedangkan akses Developer API memerlukan persetujuan admin.
3. Pengguna menyetujui persetujuan cloud pada penggunaan pertama, lalu mengatur provider penerjemah default, mode API Key, bahasa tujuan, lokasi hasil, dan shortcut global melalui Settings.
4. Pengguna menyeret satu file DOCX atau PDF sambil menahan shortcut global yang telah dikonfigurasi (default yang direkomendasikan: `F8`).
5. Radial menu muncul di dekat kursor dan menampilkan maksimal delapan bahasa yang aktif serta didukung oleh provider default.
6. Pengguna mengarahkan kursor ke bahasa tujuan lalu melepaskan tombol mouse saat kursor berada di atas bahasa tersebut. Bahasa langsung dipilih; tidak ada durasi tunggu saat hover. Jika tombol dilepas di luar slot bahasa, pemilihan dibatalkan dan radial menu ditutup.
7. TransCopy langsung memulai penerjemahan menggunakan provider default dan aturan output yang telah diatur. Tidak ada pop-up pemilihan provider atau konfirmasi tambahan.
8. Floating progress window menampilkan indikator lingkaran dengan persentase di bagian tengah. Proses penerjemahan tidak dapat dibatalkan melalui UI.
9. Jika berhasil, progress window menghilang tanpa notifikasi penyelesaian. File hasil terjemahan disimpan menggunakan aturan penamaan dan lokasi output yang telah dikonfigurasi, lalu catatan History lokal dibuat.
10. Jika gagal, pemrosesan langsung dihentikan tanpa percobaan ulang otomatis. Progress window ditutup dan pop-up kesalahan sederhana ditampilkan.
11. Pengguna dapat membuka Main Window untuk melihat Home, History, Settings, atau About. Mengklik catatan History yang berhasil akan membuka folder output; mengklik catatan yang gagal akan menampilkan pesan kegagalan sederhana.

## Fitur

### Format Dokumen dan Cakupan Penerjemahan

- Mendukung DOCX dan PDF.
- Menerjemahkan seluruh teks dokumen yang dapat diekstrak: paragraf isi, judul, heading, header, footer, tabel dan teks sel, caption, footnote, endnote, text box, serta elemen teks lain yang didukung oleh pemroses format.
- Elemen berikut selalu dilindungi dan tidak diterjemahkan:
  1. References / daftar pustaka.
  2. Nilai DOI.
  3. URL.
  4. Rumus matematika.
  5. Source code.
- Teks yang tertanam di dalam gambar, screenshot, chart, dan diagram dibiarkan tidak berubah. Caption dan teks lain di luar gambar tersebut tetap dapat diterjemahkan.
- Format hasil secara default mengikuti format sumber: DOCX menghasilkan DOCX; PDF menghasilkan PDF.
- Output PDF harus memiliki lapisan teks yang dapat dipilih dan dicari, termasuk teks OCR untuk PDF hasil pemindaian.
- Gunakan Adaptive Preservation: pertahankan struktur, hierarki, style, tabel, dan posisi gambar sedekat mungkin; izinkan perubahan pembungkusan baris, pagination, atau penyesuaian tata letak lokal jika panjang terjemahan mengharuskannya. Integritas konten lebih penting daripada kesamaan tata letak piksel demi piksel.
- Jika dokumen tidak dapat direkonstruksi dengan aman, proses harus gagal daripada diam-diam menghasilkan dokumen yang menyesatkan atau rusak.

### Translation Provider

- Provider yang didukung: Google Cloud Translation, DeepL, dan Gemini.
- Pengguna memilih satu provider default melalui Settings. Setelah bahasa dipilih, penerjemahan langsung menggunakan provider tersebut.
- Penggantian provider hanya dilakukan melalui Settings; tidak ada pop-up pemilihan provider dalam alur penerjemahan.
- Ketersediaan bahasa di radial menu mengikuti bahasa yang didukung oleh provider default yang dipilih.
- Tidak ada fallback provider otomatis. Kesalahan dari provider langsung menghentikan penerjemahan yang sedang berjalan.
- Fitur pengelolaan glossary tidak termasuk dalam cakupan awal.

### Radial Menu dan Interaksi

- Interaksi desktop khusus Windows yang terinspirasi oleh Filee.
- Tahan shortcut global yang dapat dikonfigurasi sambil menyeret satu file.
- Shortcut global dapat dikonfigurasi melalui Settings; tidak ada shortcut terpisah untuk setiap bahasa.
- Tata letak radial bersifat tetap dengan maksimal delapan slot bahasa.
- Pengguna dapat mengaktifkan/menonaktifkan bahasa dan mengatur ulang posisinya.
- Jika bahasa aktif kurang dari delapan, slot yang tidak digunakan disembunyikan dan slot aktif disusun dalam tata letak ringkas serta seimbang.
- Pemilihan terjadi saat tombol mouse dilepas ketika kursor berada di atas slot bahasa; tidak ada jeda waktu hover.
- Melepaskan tombol di luar slot bahasa akan membatalkan pemilihan dan menutup radial menu.
- Pengguna tidak dapat menambahkan action khusus atau mengubah action/icon radial menu.

### Progress dan Penanganan Kesalahan

- Floating progress window muncul selama penerjemahan.
- Progress ditampilkan sebagai indikator lingkaran dengan persentase di bagian tengah.
- Tidak ada nama tahapan atau detail progress tambahan yang ditampilkan.
- Tidak ada tombol Cancel; pengguna tidak dapat membatalkan penerjemahan setelah dimulai.
- Jika berhasil, progress window menghilang tanpa notifikasi penyelesaian. Tidak ada dokumen atau folder yang otomatis dibuka.
- Jika gagal, proses langsung dihentikan; tidak ada percobaan ulang otomatis. Pop-up kesalahan sederhana menampilkan: `Translation failed. Please try again.`
- Pop-up kesalahan tidak menampilkan detail teknis.

### File Output

- Rekomendasi perilaku lokasi output untuk mode hybrid yang dipilih:
  1. Simpan di folder yang sama dengan file sumber jika folder tersebut dapat ditulisi.
  2. Jika lokasi tersebut tidak tersedia atau tidak memiliki izin tulis, gunakan folder output TransCopy yang telah dikonfigurasi pengguna.
- Pengguna dapat mengatur folder output melalui Settings.
- Gunakan suffix pada nama file terjemahan dengan tetap mempertahankan ekstensi sumber. Pola yang direkomendasikan: `{originalName}_translated_{targetLanguage}.{extension}`.
- Jika nama output sudah digunakan, tambahkan nomor urut (`_1`, `_2`, dan seterusnya), bukan menimpa file.
- Dokumen sumber tidak boleh ditimpa.
- File sementara untuk ekstraksi, rendering, OCR, dan rekonstruksi yang belum selesai otomatis dihapus setelah proses berhasil maupun gagal. Dokumen asli dan file output yang selesai tetap disimpan.

### History

- Simpan History secara lokal di SQLite; jangan sinkronkan ke cloud.
- Simpan catatan tanpa batas waktu sampai pengguna menghapusnya.
- Simpan: nama file sumber, tanggal/waktu, bahasa tujuan, provider penerjemah, status berhasil/gagal, lokasi output jika tersedia, durasi, dan ukuran file sumber.
- Dukung melihat catatan, menghapus satu catatan, dan menghapus seluruh catatan dengan konfirmasi.
- Dukung pencarian berdasarkan nama file serta filter berdasarkan bahasa tujuan, provider, dan status.
- Ekspor CSV tidak termasuk dalam cakupan awal karena belum dipilih.
- Klik catatan yang berhasil akan membuka folder output di Windows File Explorer.
- Klik catatan yang gagal akan menampilkan pesan kesalahan sederhana.

### Main Window dan Settings

- Navigasi Main Window: Home, History, Settings, About.
- Home Overview: logo/nama aplikasi, status Running, shortcut global aktif, jumlah penerjemahan berhasil dan gagal, aktivitas penerjemahan terakhir, serta provider default.
- History: pengelolaan History lokal tingkat lanjut seperti yang dijelaskan di atas.
- Settings menggunakan satu halaman dengan kelompok General, Translation, Languages, Radial Menu, Storage, OCR & PDF, dan Privacy.
- Pilihan tema: Light, Dark, dan Follow System.
- Main Window menggunakan desain terinspirasi Windows Fluent; radial menu dan floating window menggunakan interaksi minimalis yang terinspirasi Filee.
- Tombol X pada Main Window meminimalkan aplikasi ke latar belakang/system tray, bukan keluar dari aplikasi.
- Perilaku startup dapat dikonfigurasi.
- TransCopy berorientasi berjalan di latar belakang; Main Window terutama digunakan untuk pengelolaan dan tidak diperlukan untuk alur drag-and-translate utama.

### OCR dan PDF

- OCR berjalan secara lokal menggunakan Tesseract yang dibundel.
- Data bahasa OCR Inggris dan Indonesia disertakan.
- Paket bahasa OCR tambahan dapat diunduh dan dikelola melalui Settings.
- OCR digunakan agar teks PDF hasil pemindaian dapat diekstrak dan dicari; OCR bukan fitur untuk menerjemahkan atau mengedit teks yang tertanam di dalam gambar.
- Output PDF mempertahankan lapisan teks yang dapat dicari dan dipilih.

### Backend, Akun, dan Privasi

- Backend: ASP.NET Core Web API.
- Database server: PostgreSQL.
- Login akun desktop: Google Sign-In; akun Google apa pun boleh mendaftar.
- Akun baru memerlukan persetujuan developer/admin sebelum dapat menggunakan Developer API.
- Status akun: Pending Approval, Approved, Rejected, dan (status operasional yang direkomendasikan) Disabled.
- Akun pending hanya dapat menggunakan BYOK. Akun approved dapat menggunakan BYOK atau Developer API. Akun rejected/disabled tidak dapat menggunakan layanan penerjemahan melalui TransCopy.
- Admin Dashboard berbasis web yang terpisah digunakan untuk mengelola akun.
- Mode API Key diatur secara independen untuk setiap provider: Developer API (backend proxy) atau My API Key (BYOK).
- Developer API Key hanya disimpan di backend dan digunakan secara internal oleh proxy.
- BYOK disimpan di Windows Credential Manager, bukan sebagai teks biasa di SQLite atau file konfigurasi aplikasi.
- Persetujuan pertama kali diperlukan sebelum teks dokumen dikirim ke provider penerjemah cloud. Persetujuan dapat ditinjau atau diubah melalui Settings.
- Backend menerapkan No Content Retention: backend meneruskan request penerjemahan dan tidak menyimpan teks dokumen. Hanya metadata operasional yang diperlukan yang boleh disimpan.
- Penyimpanan dan pemrosesan di sisi provider mengikuti ketentuan masing-masing provider; TransCopy tidak dapat menjanjikan penghapusan di sisi provider.
- Ekstraksi, OCR, rekonstruksi, dan file sementara dilakukan secara lokal. Teks yang dikirim untuk diterjemahkan tetap harus meninggalkan perangkat dan dikirim ke provider yang dipilih.

## Cakupan

### Termasuk dalam Cakupan

- Aplikasi desktop Windows menggunakan C#/.NET dan Avalonia UI.
- Penerjemahan DOCX dan PDF, termasuk OCR untuk PDF hasil pemindaian.
- Provider Google Cloud Translation, DeepL, dan Gemini.
- Radial menu dengan shortcut global yang dapat dikonfigurasi dan maksimal delapan bahasa tujuan.
- Pemrosesan dokumen lokal, History lokal, pengelolaan output lokal, dan pembersihan file sementara lokal.
- BYOK dan Developer API proxy yang terautentikasi.
- Backend ASP.NET Core, PostgreSQL, Google Sign-In, alur persetujuan akun, dan Admin Dashboard terpisah.
- Tema Light/Dark/System dan interaksi radial yang terinspirasi Filee.

### Di Luar Cakupan

- Dukungan desktop macOS dan Linux pada rilis awal.
- Penerjemahan batch atau banyak file; satu operasi hanya memproses satu file.
- Menerjemahkan atau menggambar ulang teks yang tertanam di gambar, chart, diagram, atau screenshot.
- Fallback provider otomatis atau percobaan ulang otomatis.
- Database glossary/terminologi yang dikelola pengguna.
- Sinkronisasi History desktop ke cloud.
- Penyimpanan dokumen sumber atau hasil terjemahan di cloud.
- Subscription, billing, atau pembayaran.
- Membuka otomatis file/folder hasil terjemahan setelah proses berhasil.
- Ekspor CSV untuk History pada cakupan awal.
- Action radial khusus buatan pengguna atau shortcut per bahasa.

## Kriteria Keberhasilan

1. Pengguna Windows dapat membuka radial menu menggunakan shortcut global yang dapat dikonfigurasi sambil menyeret satu file DOCX atau PDF.
2. Melepaskan mouse di atas bahasa aktif langsung memulai penerjemahan; melepaskan di luar slot membatalkan pemilihan.
3. Radial menu menampilkan maksimal delapan bahasa aktif yang didukung provider dan menggunakan tata letak ringkas jika jumlah bahasa aktif lebih sedikit.
4. Output DOCX dan PDF mempertahankan struktur dokumen serta elemen yang dilindungi sesuai standar Adaptive Preservation.
5. PDF hasil pemindaian dapat diproses dengan OCR lokal dan menghasilkan PDF terjemahan yang teksnya dapat dicari/dipilih.
6. Teks yang tertanam di gambar tetap tidak berubah, sedangkan caption dan teks dokumen lain yang dapat diekstrak diterjemahkan.
7. Progress penerjemahan ditampilkan sebagai indikator persentase berbentuk lingkaran dan menghilang tanpa notifikasi ketika berhasil.
8. Kesalahan penerjemahan langsung menghentikan proses, tidak melakukan retry, dan menampilkan pesan kesalahan sederhana yang telah disepakati.
9. History disimpan secara lokal, dipertahankan sampai dihapus manual, dapat dicari dan difilter, serta tidak bergantung pada ketersediaan backend.
10. BYOK disimpan di Windows Credential Manager; Developer API Key tetap berada di backend.
11. Backend tidak menyimpan teks dokumen.
12. Aplikasi tidak dapat ditutup selama penerjemahan aktif; pesan penjelasan ditampilkan.
