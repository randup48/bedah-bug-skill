# Dasar keputusan

Dari mana aturan di skill ini berasal, seberapa kuat buktinya, dan di mana batasnya. Saat menjelaskan keputusan ke user, sebut tingkatnya:
"standar bilang", "riset menunjukkan", atau "ini pendapat saya".

| Tingkat | Artinya | Sikap |
|---|---|---|
| **A** | standar atau dokumentasi resmi alatnya | ikuti; menyimpang butuh alasan tertulis |
| **B** | riset atau pengujian pengguna yang diterbitkan | ikuti kalau konteksnya mirip |
| **C** | panduan ahli atau sistem desain besar | bawaan yang baik, boleh kalah oleh kebutuhan app |
| **D** | pendapat atau pengalaman, **tanpa sumber** | tawarkan sebagai pilihan, jangan disebut aturan |

Sumber bertanda ✓ dicek 2026-12-23 lewat hasil pencarian (kutipan atau ringkasan halamannya, bukan seluruh isi). Tanpa ✓ = dari versi sebelumnya atau pengetahuan umum, belum dibuka ulang.

## Aturan yang punya dasar

| Aturan | Sumber | Tingkat | Batas / yang membantah |
|---|---|---|---|
| Production rusak → pulihkan dulu, akar belakangan | [Google SRE bab 12](https://sre.google/sre-book/effective-troubleshooting/) ✓ | C | simpan bukti sebelum hilang |
| Dugaan → uji → coret; hasil yang membantah tetap berharga | [Google SRE bab 12](https://sre.google/sre-book/effective-troubleshooting/) ✓ · [Building Secure & Reliable Systems bab 15](https://google.github.io/building-secure-and-reliable-systems/raw/ch15.html) ✓ | C |  |
| Buktikan sebabnya sebelum mengubah sistem | [Building Secure & Reliable Systems bab 15](https://google.github.io/building-secure-and-reliable-systems/raw/ch15.html) ✓ | C |  |
| `git bisect run`: 0 benar, 1–127 rusak, 125 lewati | [git-scm](https://git-scm.com/docs/git-bisect) ✓ | A | di atas 127 menghentikan bisect |

## Tingkat D: belum punya sumber

- Tabel `pola-akar.md`: daftar dugaan dari pengalaman. Perilaku bahasanya (sort teks, batas angka aman, tanggal UTC) bisa dibuktikan langsung di konsol; lakukan itu, jangan mengutip tabelnya.
- "Tiga dugaan gagal → berhenti", mengulang 50 kali, bolak-balik 20 kali: angka pilihan kami.
- Format `docs/pelajaran.md`.

## Menambah atau mengubah aturan
1. Cari sumbernya dulu, termasuk yang **membantah**. Buka halamannya, jangan mengandalkan ingatan atau ringkasan orang.
2. Tulis barisnya di sini: aturan, sumber, tingkat, batas. Tidak ketemu → tingkat D, dan katakan begitu.
3. Sumber saling bertentangan → tulis keduanya, pilih bersama user.
4. Aturan yang terbukti salah **dihapus atau dikoreksi**, lalu dicatat di *Koreksi*.
