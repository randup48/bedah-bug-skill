# Cara mempersempit

## git bisect: "tadi masih bisa"
Commit atau simpan pekerjaan dulu (`git stash -u`), karena bisect berpindah-pindah commit.
```bash
git bisect start
git bisect bad                 # commit sekarang rusak
git bisect good <commit/tag>   # yang terakhir diketahui benar
# uji, lalu: git bisect good | bad | skip (tidak bisa dibuild)
git bisect reset               # selalu, walau berhenti di tengah
```
Punya perintah yang keluar 0 saat benar dan 1 saat rusak → `git bisect run <perintah>`; keluar 125 berarti lewati, 1–127 selain itu berarti rusak, dan di atas 127 menghentikan bisect. Script pengujinya disimpan **di luar** repo supaya tidak
ikut berubah antar-commit. 100 commit selesai dalam sekitar 7 percobaan. Dependensi berubah di rentang itu → `npm ci` ikut dijalankan di tiap langkah.

## Belah dua, bukan baca semua
- **Kode**: matikan setengah bagian yang dicurigai. Masih rusak → sebabnya di setengah lainnya.
- **Data**: pakai setengah baris sampai tinggal satu. Yang tersisa biasanya aneh dengan cara yang jelas.
- **Lingkungan**: samakan satu perbedaan tiap kali, jangan semuanya sekaligus.
- **Contoh minimal**: bangun ulang dari kosong sampai bug muncul. Sering sebabnya ketemu di langkah yang dikira tidak penting.

## Periksa di batas
Catat nilai di setiap serah terima, dengan satu ID permintaan yang sama:
```
DB: 12 baris → API: 12 → response: 12 → store: 12 → computed: 0   ← di sini
```
- Browser: tab Network untuk isi asli, bukan `console.log` objek (yang ditampilkan bisa sudah berubah saat dibuka; cetak `JSON.stringify`).
- Breakpoint bersyarat lebih murah daripada puluhan log.
- SQL: jalankan query yang sebenarnya dikirim, dengan parameter sebenarnya.

## Kode yang jalan = kode yang dibaca?
Ditanyakan kalau hasilnya tidak masuk akal: build lama, service worker, cache browser, proses yang belum di-restart, dua salinan library (`npm ls <paket>`), file dengan nama
sama di folder lain, env dari terminal yang berbeda. Cara tercepat: ubah sesuatu yang pasti terlihat, dan lihat apakah berubah.
