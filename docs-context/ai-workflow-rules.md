# TransCopy — Aturan Alur Kerja AI

## Pendekatan

Bangun TransCopy secara bertahap menggunakan alur kerja berbasis spesifikasi (spec-driven workflow). File konteks menentukan apa yang harus dibangun, pembagian sistem, perilaku visual, standar kode, dan progres saat ini. Implementasi harus selalu mengacu pada spesifikasi tersebut.

Jika keputusan ditandai `CONFIRMED`, jangan mengubahnya tanpa instruksi pengguna. Jika detail teknis ditandai `RECOMMENDED`, gunakan rekomendasi yang terdokumentasi kecuali bukti implementasi menunjukkan masalah yang berarti; dokumentasikan usulan perubahan sebelum menerapkannya.

Jangan menyimpulkan perilaku produk yang tidak berkaitan atau memperluas cakupan.

## Aturan Cakupan Pekerjaan

- Kerjakan satu unit fitur dalam satu waktu.
- Utamakan perubahan kecil yang dapat diverifikasi daripada perubahan besar yang spekulatif.
- Jangan menggabungkan batas sistem yang tidak berkaitan dalam satu langkah implementasi.
- Pisahkan desktop, backend, UI admin, pemrosesan dokumen, dan integrasi provider sesuai batas yang telah ditentukan.
- Selesaikan dan uji satu vertical slice sebelum memulai fitur lain yang tidak berkaitan.
- Jangan memulai fase berikutnya jika fase saat ini masih memiliki acceptance test yang gagal.

## Kapan Pekerjaan Harus Dipecah

Pecah langkah implementasi jika menggabungkan:
- Perubahan UI Avalonia dan perilaku pemrosesan dokumen yang berjalan lama.
- Beberapa route backend yang tidak berkaitan.
- Pemrosesan DOCX dan rekonstruksi PDF ketika keduanya dapat diverifikasi secara terpisah.
- Autentikasi/persetujuan akun dan integrasi translation provider.
- Perubahan arsitektur dan implementasi ketika persyaratannya belum didokumentasikan.
- Perilaku apa pun yang tidak dapat diverifikasi end-to-end dengan cepat dalam satu unit kecil.

Jika perubahan tidak dapat diverifikasi end-to-end dengan cepat, berarti cakupannya terlalu besar dan harus dipecah.

## Penanganan Persyaratan yang Belum Ada

- Jangan mengarang perilaku produk yang tidak didefinisikan dalam file konteks.
- Utamakan rekomendasi yang sudah didokumentasikan untuk detail implementasi.
- Jika persyaratan ambigu dan berdampak nyata terhadap perilaku, dokumentasikan ambiguitas serta rekomendasi penyelesaiannya di `progress-tracker.md` sebelum implementasi.
- Jangan meminta pengguna memutuskan detail implementasi kecil yang sudah tercakup oleh rekomendasi terdokumentasi.
- Jangan mengubah keputusan produk yang telah dikonfirmasi hanya untuk mempermudah implementasi.
- Bedakan persyaratan yang telah dikonfirmasi dari detail implementasi yang direkomendasikan dalam dokumentasi dan ringkasan perubahan.

## Area yang Dilindungi

- Jangan mengubah internal library pihak ketiga.
- Jangan melakukan commit secret, API Key, access token, dokumen pengguna, hasil OCR, atau payload terjemahan sementara.
- Jangan memasukkan build artifact atau file database lokal yang dihasilkan ke source control.
- Jangan mengubah dokumen asli pengguna secara diam-diam.
- Jauhkan kredensial provider dan secret BYOK lokal dari file konfigurasi biasa dan log.

## Menjaga Dokumentasi Tetap Sinkron

Perbarui file konteks yang relevan setiap kali implementasi mengubah:
- Arsitektur sistem atau batas antar-komponen.
- Model penyimpanan atau retensi data.
- Autentikasi, otorisasi, atau akses akun.
- Perilaku ekstraksi dokumen, OCR, perlindungan elemen, chunking, atau rekonstruksi.
- Perilaku translation provider atau API contract.
- Interaksi UI atau perilaku visual.
- Konvensi kode, dependency, atau persyaratan build.
- Cakupan fitur atau acceptance criteria.

Perbarui `progress-tracker.md` setelah setiap perubahan implementasi yang berarti.

## Sebelum Berpindah ke Unit Berikutnya

1. Unit saat ini bekerja end-to-end dalam cakupan yang ditentukan.
2. Tidak ada invariant di `architecture.md` yang dilanggar.
3. Automated test yang relevan berhasil.
4. `progress-tracker.md` mencerminkan pekerjaan yang selesai dan unit berikutnya.
5. `dotnet build TransCopy.sln` berhasil.
6. Project `dotnet test` yang relevan berhasil.
7. Tidak ada secret, konten dokumen, atau artefak sementara yang masuk ke log atau source control.

## Definisi Selesai (Definition of Done)

Satu unit fitur hanya dinyatakan selesai jika:
- Acceptance criteria sudah didokumentasikan.
- Implementasi terbatas pada batas unit yang ditentukan.
- Jalur berhasil dan gagal sudah diuji.
- Invariant privasi dan keamanan tetap terjaga.
- Perilaku UI sesuai `ui-context.md` jika relevan.
- Build dan test berhasil.
- Dokumentasi konteks dan progress tracker telah diperbarui.
