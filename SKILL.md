---
name: bedah-bug
description: Cari akar masalah bug secara runtut lalu perbaiki sekecil mungkin - reproduksi, persempit, uji dugaan, perbaiki, jaga dengan test, catat pelajarannya. Mode - cari, perbaiki, pelajaran. Pakai saat user melaporkan error, bug, "kok gini", "gak jalan", "kadang muncul kadang enggak", stack trace, layar putih, data salah atau dobel, lambat tiba-tiba, "tadi masih bisa", perbaikan yang balik rusak lagi, atau saat percobaan perbaikan pertama ternyata gagal.
argument-hint: "[cari|perbaiki|pelajaran] [gejala/error/file]"
---

# Bedah Bug

Perbaikan yang menebak sering menutup gejala dan menyisakan sebabnya. Skill ini menjaga urutannya: **lihat dulu, baru jelaskan, baru ubah.**
Bug yang sebabnya langsung terlihat (salah ketik, import hilang) tidak perlu semua langkah: perbaiki, buktikan, selesai.

## Aturan tetap
1. **Tanpa reproduksi, belum ada perbaikan.** Tidak bisa direproduksi → tambah pencatatan yang tepat, dan bilang terus terang bahwa sebabnya belum pasti.
2. **Satu dugaan, satu percobaan, satu perubahan.** Dugaan ditulis bersama hasil yang akan membantahnya.
3. **Baca pesan error sampai habis**, termasuk `Caused by` dan baris pertama milik kode sendiri di stack trace.
4. **Bedakan yang terlihat dari yang disimpulkan.** "Response-nya 200 dengan array kosong" itu fakta; "API-nya rusak" itu dugaan.
5. **Tiga dugaan gagal → berhenti menambal.** Kembalikan semua percobaan, tulis yang sudah terbukti, lalu periksa lagi asumsi paling dasar: apakah kode yang jalan memang
   kode yang dibaca?
6. **Perbaikan terkecil yang menyentuh sebabnya.** Bukan `try/catch` pembungkus, `setTimeout`, `?.`, atau `!important` untuk membungkam. Perapian lain dipisah.
7. **Production rusak → pulihkan dulu** (rollback lewat **siap-rilis**), cari sebabnya sesudah itu. Simpan log dan contoh datanya sebelum hilang.
8. **Jangan mengubah data asli untuk mencoba.** Pakai salinan atau data uji. Data pribadi dan token disamarkan sebelum masuk catatan.

## Mode

### cari: temukan akarnya (belum mengubah kode)
1. **Tulis gejalanya**: yang dilakukan, yang diharapkan, yang terjadi, sejak kapan, siapa yang kena. Kurang satu yang penting → tanya itu saja.
2. **Reproduksi** dengan langkah tersingkat. Usahakan berupa perintah atau test yang bisa diulang.
3. **Persempit**, pilih satu:
   - *Tadi masih bisa* → `git log` di area itu, atau `git bisect` ([cara-persempit.md](reference/cara-persempit.md)).
   - *Beda lingkungan* → bandingkan versi, env, data, zona waktu, huruf besar/kecil nama file.
   - *Data tertentu* → potong data jadi setengah sampai tinggal satu baris penyebab.
   - *Lewat banyak lapisan* → periksa nilai di tiap batas: DB → API → network → store → layar. Bug ada di antara titik benar terakhir dan titik salah pertama.
   - *Kadang-kadang* → curigai urutan, cache, waktu, atau state yang dipakai bersama; ulangi 50 kali atau perlambat jaringan.
4. **Uji dugaan** dari yang paling murah dibantah. Pola umum per gejala ada di [pola-akar.md](reference/pola-akar.md).
5. **Akar ditemukan** kalau bisa menjawab tiga hal: kenapa terjadi, kenapa hanya di keadaan itu, dan kenapa sebelumnya tidak ketahuan. Bisa memunculkan dan
   menghilangkannya sesuka hati = terbukti.
6. Laporkan: sebab, bukti (`file:baris`, keluaran), tempat lain dengan pola sama, dan pilihan perbaikannya.

### perbaiki: sesudah akarnya jelas
1. Tulis test yang **gagal** karena bug ini, di lapisan terendah yang bisa menangkapnya. Alur penuh di browser → **uji-alur**.
2. Ubah sekecil mungkin. Test hijau, lalu jalankan test di sekitarnya.
3. Ulangi langkah reproduksi asli dari pengguna, bukan hanya test-nya.
4. Cari pola yang sama (`git grep`). Laporkan jumlahnya; memperbaiki semuanya adalah keputusan user.
5. Buang log dan kode percobaan. `git diff` hanya berisi yang perlu.
6. Data yang telanjur rusak → sebut terpisah, dengan cara menghitung dan memperbaikinya. Jalankan hanya setelah disetujui.

### pelajaran: supaya tidak terulang
Untuk bug yang makan waktu lama, kena pengguna, atau berulang. Tambahkan satu entri di `docs/pelajaran.md` (tawarkan dulu kalau file-nya belum ada):
```markdown
## <tanggal> · <gejala dalam kata pengguna>
Sebab: <satu kalimat>
Kenapa lolos: <test/cek/asumsi yang tidak ada>
Penjaga: <test, aturan lint, atau cek yang sekarang ada>
Tanda pengenal: <kalau melihat ini lagi, curigai itu>
```
Penjaga yang berupa "lebih hati-hati" bukan penjaga. Pelajaran yang berlaku di semua app → usulkan masuk ke skill yang tepat (mis. tampilan ke **ui-polish**,
deploy ke **siap-rilis**).

**Di awal mode `cari`, baca `docs/pelajaran.md` kalau ada.** Bug yang mirip sering punya sebab yang mirip.

## Bentuk laporan
```
Gejala   : …
Sebab    : … (terbukti | dugaan kuat | belum pasti)
Bukti    : file:baris, keluaran, atau langkah
Perbaikan: … · Penjaga: …
Dampak lain: tempat lain dengan pola sama, data yang perlu dibereskan
Belum dicek: …
```

## Dasar keputusan
[dasar.md](reference/dasar.md) mencatat sumber tiap aturan, kekuatan buktinya (**A** standar · **B** riset · **C** panduan ahli · **D** pendapat), dan batasnya.
- Mengusulkan sesuatu yang mengubah hasil → sebut dasarnya dan tingkatnya. Tingkat D ditawarkan sebagai pilihan, tidak disebut aturan.
- Keputusan baru yang belum ada di sana → cari sumbernya dulu, termasuk yang membantah. Tidak ketemu → bilang terus terang bahwa itu pendapat.
- Jangan pernah mengarang sumber, angka, atau kutipan.

## Selesai berarti
Langkah reproduksi awal tidak lagi memunculkan bug, ada test yang tadinya merah, tidak ada sisa percobaan di diff, dan tingkat keyakinannya disebut jujur.
