# Rencana landing page CekMate

**Fokus** · Pertahankan alur absensi. Tunjukkan bagaimana peserta bisa lanjut ujian dengan akun yang sama. Arahkan lembaga yang membutuhkan ujian ke Pro atau Custom Institusi.

## Posisi di halaman

Urutan komponen di `src/App.vue` tetap. Sisipkan satu subbagian dengan tautan `#ujian` di akhir `#fitur`, setelah empat fitur absensi dan sebelum `#paket`. Pengunjung ponsel bisa menemukannya tanpa menggeser daftar tab. Navigasi utama tetap empat tautan.

| Bagian yang ada | Perubahan yang disarankan |
| --- | --- |
| Header dan hero | Gunakan logo F “Hadir” dan warna biru CekMate. Pertahankan judul “Absen selesai dalam hitungan detik.” Ganti “Mulai Jelajahi” menjadi “Lihat Cara Absen”. Pertahankan tombol “Paket”. |
| Untuk berbagai lembaga | Pada contoh sekolah, pakai satu kalimat yang mengantar ke ujian. “Satu daftar siswa untuk absensi kelas dan ujian.” Tautkan ke `#ujian` setelah fitur dirilis. |
| Cara kerja dan pratinjau | Pertahankan tiga langkah absensi dan cuplikan dasbor. Hindari kesan bahwa semua ujian mewajibkan lokasi, QR, dan swafoto. |
| Fitur | Tambahkan contoh ujian kelas setelah empat fitur absensi. |
| Paket | Tandai dua paket yang mencakup ujian. Pertahankan harga, kalkulator, dan pembagian tab. |
| Perbandingan | Pertahankan perbandingan cara absen. Jelaskan perbedaan paket di kartu harga. |
| FAQ | Tambahkan pertanyaan tentang akses, syarat hadir, dan waktu hasil keluar. |
| Testimoni dan penutup | Pertahankan tata letak. Gunakan ulasan terverifikasi saat tersedia. Bedakan tujuan dua tombol penutup menjadi “Lihat Paket Absensi” ke `#paket` dan “Pelajari Ujian” ke `#ujian`. |

## Draf subbagian Ujian

**Selama akses belum terverifikasi** · Gunakan label “Dalam pengembangan · Pro dan Custom Institusi” dan judul “Rencana ujian online di CekMate”. Tampilkan gambaran alur sebagai contoh. Hindari ajakan membeli paket untuk mendapatkan ujian atau janji tanggal rilis.

**Setelah akses kedua paket terverifikasi**, gunakan teks berikut.

> Khusus Pro dan Custom Institusi
>
> **Selesai absen, langsung lanjut ujian.**
>
> Siswa masuk dengan akun yang sama dan memasukkan kode ujian. Untuk ujian tanpa absensi, guru bisa memilih mode Ujian Saja.
>
> 1. **Siapkan soal.** Tulis soal atau impor dari Excel. Simpan di bank soal untuk dipakai lagi.
> 2. **Atur kelas dan waktu.** Pilih peserta, tentukan durasi, lalu bagikan kode setelah admin menyetujui ujian.
> 3. **Periksa hasil.** CekMate menilai pilihan ganda otomatis. Sub-admin mengoreksi esai dan mengonfirmasi nilai akhir.
>
> **Lihat Pro** · **Lihat Custom Institusi**

**Contoh visual** · Gunakan satu pratinjau “Ulangan IPA · Kelas VIII A” di samping teks. Tampilkan nama kelas, status “Hadir”, kolom kode, dan tombol “Mulai Ujian” sebagai ilustrasi berlabel “Contoh tampilan”. Pada ponsel, susun teks, pratinjau, lalu dua tautan paket. Gunakan gaya tipografi, lebar konten, dan warna yang sudah ada.

## Jalur ke paket

| Tautan | Tab yang dibuka | Kartu tujuan | Teks setelah rilis |
| --- | --- | --- | --- |
| Lihat Pro | Langganan Bulanan | `pro` | Ujian online, bank soal, dan rekap nilai |
| Lihat Custom Institusi | Eceran & Custom | `custom` | Termasuk ujian online dan seluruh fitur Pro |

Gunakan nama katalog **Custom Institusi** untuk Institusi. Pertahankan Starter, Hemat, dan Event sebagai paket absensi. Karena kedua kartu muncul di tab berbeda, pilih tab terlebih dahulu, lalu gulir dan pindahkan fokus ke kartu setelah dirender. Jangan membuka checkout otomatis. Tombol umum “Paket” tetap menuju pemilih paket.

## FAQ setelah rilis

### Apakah setiap peserta harus berlangganan?
Tidak. Lembaga berlangganan Pro atau Custom Institusi. Peserta yang terdaftar memakai akun masing-masing.

### Apakah peserta harus absen sebelum ujian?
Tergantung pengaturan lembaga. Pada mode Absensi dan Ujian, peserta cukup absen sekali pada sesi terkait. Pada mode Ujian Saja, peserta memakai akun dan kode ujian tanpa QR, lokasi, atau swafoto.

### Kapan peserta bisa melihat nilai?
Untuk pilihan ganda biasa dan kompleks, nilai langsung muncul setelah jawaban dikumpulkan. Jika ada esai, statusnya “Menunggu koreksi” sampai Sub-admin mengonfirmasi hasil.

## Urutan pengerjaan dan pemeriksaan

1. **Pastikan versi landing page.** Workspace mandiri ini masih memuat SobatAbsen dan checkout simulasi. Ambil identitas CekMate F dari versi sebelumnya secara selektif. Pertahankan komponen dan urutan halaman di workspace ini.
2. **Siapkan konten.** Gunakan `src/data/content.json` untuk teks, FAQ, dan metadata. Pertahankan empat tab di `FeaturesShowcase.vue`. Letakkan subbagian Ujian di luar tab dan di luar elemen `aria-hidden`.
3. **Hubungkan paket.** Sesuaikan `src/data/plans.json` dan `PlansSection.vue`. Pastikan label ketersediaan, manfaat paket, FAQ, dan metadata konsisten untuk tiap tahap rilis. Periksa indeks FAQ yang dipakai `vite.config.ts` untuk data terstruktur.
4. **Uji sebelum publikasi.** Periksa tampilan di lebar 320, 390, 768, dan 1366 px. Uji kedua tautan dari posisi tab yang berlawanan, navigasi keyboard, kalkulator Institusi, dan alur absensi yang sudah ada. Jalankan `pnpm build`.

## Acuan dan hal yang perlu diselaraskan

- `../sobat-absen/UJIAN_IMPLEMENTASI.md` bagian 2–6 menjadi acuan alur dan penilaian. Draf sebelumnya di `../sobat-absen/frontend/sobat-absen-fe/docs/rencana-fitur-ujian.md` memberi konteks tiga mode. Gunakan aturan esai pada panduan implementasi yang lebih baru.
- Arahan landing page mencakup **Pro dan Institusi**. Panduan implementasi tahap pertama baru mencakup Pro. Periksa hak akses tiap paket sebelum menampilkan manfaat sebagai fitur aktif. Jika Pro rilis lebih dulu, tandai Institusi secara terpisah sebagai rencana.
- Katalog lokal mencantumkan batas Pro 500 anggota. Panduan ujian menyebut 120 anggota dan 4 Sub-admin per lembaga Pro. Pastikan apakah kedua angka mengukur hal yang sama. Hindari menyebut kuota ujian di materi promosi sampai jelas.
