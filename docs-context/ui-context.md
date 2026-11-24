# TransCopy — Konteks UI

## Arah Desain Produk

TransCopy menggunakan desain visual **hybrid**:
- Main Window: desain terinspirasi Windows Fluent, dengan hierarki yang bersih, surface yang tidak berlebihan, dan perilaku desktop yang familiar.
- Radial Menu: interaksi radial minimalis yang terinspirasi Filee, dioptimalkan untuk pemilihan bahasa yang cepat di sekitar kursor.
- Floating Progress Window: surface ringkas dan tidak mengganggu dengan indikator persentase berbentuk lingkaran.
- Jaga antarmuka tetap fokus; jangan menambahkan dashboard atau kontrol yang tidak termasuk dalam cakupan produk yang telah disepakati.

Desain harus mendukung mode Windows Light, Dark, dan Follow System.

## Tema

Settings menyediakan:
- Light
- Dark
- Follow System

Terapkan tema yang dipilih secara konsisten pada Main Window, radial menu, floating progress window, pop-up, dan About.

## Token Warna

Gunakan resource/token tema semantik, bukan warna hard-coded yang tersebar di berbagai view. Nilai berikut adalah rekomendasi awal dan dapat disesuaikan saat implementasi visual selama kontras dan aksesibilitas tetap terjaga.

### Tema Light

| Peran | Token | Nilai rekomendasi |
|---|---|---|
| Latar halaman | `BackgroundBase` | `#F6F7F9` |
| Surface | `BackgroundSurface` | `#FFFFFF` |
| Surface terangkat | `BackgroundElevated` | `#FFFFFF` |
| Teks utama | `TextPrimary` | `#1B1F24` |
| Teks sekunder | `TextMuted` | `#687386` |
| Aksen utama | `AccentPrimary` | `#425DD5` |
| Border | `BorderDefault` | `#E1E5EA` |
| Error | `StateError` | `#B42318` |
| Success | `StateSuccess` | `#067647` |

### Tema Dark

| Peran | Token | Nilai rekomendasi |
|---|---|---|
| Latar halaman | `BackgroundBase` | `#111318` |
| Surface | `BackgroundSurface` | `#1B1F27` |
| Surface terangkat | `BackgroundElevated` | `#252B35` |
| Teks utama | `TextPrimary` | `#F3F4F6` |
| Teks sekunder | `TextMuted` | `#A1A8B3` |
| Aksen utama | `AccentPrimary` | `#8298FF` |
| Border | `BorderDefault` | `#343B47` |
| Error | `StateError` | `#F97066` |
| Success | `StateSuccess` | `#32B583` |

Gunakan integrasi aksen native/sistem jika memungkinkan, tetapi tetap sediakan warna aksen fallback yang konsisten ketika tidak tersedia.

## Tipografi

| Peran | Font yang direkomendasikan | Catatan |
|---|---|---|
| Teks UI | Segoe UI / system UI | Mengutamakan keterbacaan native Windows |
| Penekanan UI | Segoe UI Semibold | Judul halaman, label, nilai penting |
| Kode/nilai teknis | Cascadia Code | Nilai shortcut, ID, detail teknis |

Jaga hierarki teks tetap sederhana. Hindari tipografi dashboard yang terlalu besar.

## Border Radius dan Surface

| Konteks | Radius rekomendasi |
|---|---:|
| Kontrol kecil / chip | 6 px |
| Tombol / input | 8 px |
| Kartu / panel | 12 px |
| Dialog / floating window | 14 px |
| Sektor radial menu | Mengikuti geometri; tepi halus |

Gunakan border dan elevation yang halus. Hindari shadow berlebihan, gradient, efek glass yang berlebihan, dan animasi dekoratif. Hormati preferensi reduced-motion jika memungkinkan.

## Tata Letak Main Window

Gunakan sidebar kiri dengan area konten di sebelah kanan.

Urutan sidebar:
1. Home
2. History
3. Settings
4. About

Main Window merupakan area pengelolaan; penerjemahan dimulai melalui shortcut global dan radial menu.

### Home

Home Overview berisi:
- Logo/nama TransCopy.
- Status aplikasi Running.
- Shortcut global aktif.
- Total penerjemahan berhasil.
- Total penerjemahan gagal.
- Aktivitas penerjemahan terbaru.
- Provider penerjemah default.

Jangan menambahkan grafik atau analitik tingkat lanjut pada tampilan Home awal.

### History

Halaman History mendukung:
- Daftar lengkap History lokal.
- Pencarian berdasarkan nama file sumber.
- Filter bahasa tujuan, provider, dan status berhasil/gagal.
- Menghapus satu catatan.
- Menghapus seluruh catatan dengan konfirmasi.

Klik catatan yang berhasil akan membuka folder output. Klik catatan yang gagal akan menampilkan pesan kesalahan sederhana yang telah disepakati.

### Settings

Gunakan satu halaman Settings yang dikelompokkan ke bagian:
- General — perilaku startup, perilaku saat Main Window ditutup, tema.
- Translation — provider default dan mode API per provider.
- Languages — bahasa tujuan yang tersedia/aktif.
- Radial Menu — shortcut global yang dapat dikonfigurasi, pengaktifan/nonaktif bahasa, urutan bahasa.
- Storage — folder output dan perilaku lokasi hybrid.
- OCR & PDF — paket bahasa OCR yang terpasang/dapat diunduh dan preferensi pemrosesan PDF.
- Privacy — persetujuan cloud pertama kali dan status persetujuan saat ini.

Jangan membuat shortcut per bahasa atau action radial khusus.

### About

Tampilkan nama produk, versi, informasi build, pemberitahuan lisensi/pengakuan pihak ketiga, dan tautan informasi proyek jika sudah tersedia. Jangan mengarang identitas perusahaan atau developer.

## Radial Menu

- Tata letak radial tetap dengan maksimal delapan slot.
- Hanya tampilkan bahasa yang aktif dan didukung oleh provider default saat ini.
- Pengguna dapat mengaktifkan/menonaktifkan bahasa tujuan dan mengatur urutannya melalui Settings.
- Sembunyikan slot yang tidak digunakan dan distribusikan slot aktif secara seimbang dalam tata letak ringkas.
- Pemilihan didasarkan pada posisi kursor ketika tombol mouse dilepas.
- Tidak ada dwell timer.
- Melepaskan tombol di luar seluruh sektor bahasa menutup menu dan membatalkan pemilihan.
- Shortcut global dapat dikonfigurasi; tidak ada shortcut per bahasa.
- Tidak ada action khusus, icon khusus, atau item menu buatan pengguna.
- Pastikan label bahasa tetap terbaca dan tidak terlalu padat.

## Floating Progress Window

- Muncul ketika penerjemahan dimulai.
- Surface floating yang ringkas.
- Indikator utama berupa progress ring berbentuk lingkaran.
- Tampilkan nilai persentase di tengah lingkaran (contoh: `72%`).
- Jangan tampilkan nama tahap, detail file, detail provider, atau metrik progress tambahan kecuali kelak disetujui secara eksplisit.
- Tidak ada tombol Cancel.
- Setelah sukses pada 100%, tutup tanpa notifikasi.
- Jika gagal, tutup progress window dan tampilkan pop-up kesalahan sederhana.

## Pop-up Kesalahan

Gunakan dialog sederhana berukuran kecil dengan pesan:

`Translation failed. Please try again.`

Jangan tampilkan detail teknis, stack trace, payload provider, atau kredensial API.

## Siklus Hidup Aplikasi dan Perilaku Windows

- Aplikasi berorientasi berjalan di latar belakang.
- Tombol X pada Main Window meminimalkan aplikasi ke background/system tray.
- Perilaku startup dapat dikonfigurasi.
- Selama penerjemahan aktif, Exit normal dicegah.
- Jika pengguna mencoba Exit saat penerjemahan berlangsung, tampilkan:
  `Translation is in progress. Please wait until it finishes.`
- Setelah tidak ada penerjemahan aktif, Exit tersedia melalui menu aplikasi/tray.

## Icon dan Animasi

- Gunakan satu keluarga icon outline yang konsisten jika memungkinkan.
- Icon harus tetap terbaca pada skala desktop Windows.
- Gunakan animasi hanya untuk mengomunikasikan pembukaan, pemilihan, progress, dan perubahan status.
- Feedback radial menu harus langsung; jangan menambahkan waktu tunggu hover.
