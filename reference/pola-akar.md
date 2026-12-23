# Pola akar menurut gejala

Ini daftar dugaan untuk diuji, bukan jawaban. Mulai dari yang paling murah dibantah.

| Gejala | Dugaan yang sering benar | Cara membantah |
|---|---|---|
| Data lama muncul sekilas atau menimpa yang baru | jawaban lama datang belakangan (race) | perlambat permintaan pertama; pakai `switchMap` / `AbortController` |
| Data dobel | klik ganda, percobaan ulang otomatis, dua langganan | hitung permintaan di tab Network |
| Layar tidak ikut berubah | objek diubah di tempat (`push`), signal dibaca di luar konteks reaktif | ganti dengan objek baru, lihat apakah berubah |
| Makin lama makin lambat | listener, timer, atau `subscribe` tidak dilepas | bolak-balik halaman 20 kali, bandingkan heap snapshot |
| Tanggal mundur satu hari | `new Date('2026-01-31')` dibaca UTC, atau `toISOString()` memotong WIB | cetak nilai mentah + offset |
| Angka besar berubah di digit akhir | melebihi `Number.MAX_SAFE_INTEGER` | bandingkan teks response asli |
| `0.1 + 0.2` di uang | float | hitung dalam satuan terkecil |
| Urutan aneh: 1, 10, 2 | diurutkan sebagai teks | `sort()` bawaan JS mengurutkan teks |
| Jalan di lokal, gagal di server | env, huruf besar/kecil nama file, versi runtime | bandingkan satu per satu |
| Hanya sebagian pengguna | peran, data lama tanpa field baru, cache, browser | pakai akun yang bermasalah di lingkungan uji |
| CORS padahal sudah diatur | server error sebelum header dipasang, atau preflight ditolak | `curl -i` langsung, lihat status aslinya |
| Hasil pencarian berisi yang tidak relevan | label dari API luar terlalu longgar | catat jawaban mentahnya; saring di dua tempat: parameter permintaan dan hasil |
| Bagian bawah panel tidak terjangkau | `sticky`/`fixed` lebih tinggi dari layar tanpa scroll sendiri | kecilkan tinggi jendela; ukur tinggi panel |
| Style berubah setelah pindah halaman | CSS global bocor, urutan pemuatan berbeda | bandingkan panel Styles sebelum dan sesudah |
| Test lulus sendiri, gagal bersama | state atau data dipakai bersama | jalankan dengan urutan acak |
| Error hilang saat dicatat | urutan waktu berubah karena log | catat ke array, cetak di akhir |

Tanda perbaikan palsu: gejala hilang, tapi kamu tidak bisa menjelaskan **kenapa**. Artinya bug-nya masih ada.
