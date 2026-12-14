# payWatch

Eksperimen menanam NFC di dalam jam digital Casio CA53W (calculator watch)
supaya NFC terasa seperti bagian dari benda sehari-hari, bukan gadget tambahan.

> Status: Tahap 1 selesai ✅ | Tahap 2 sedang dikerjakan 🔧

## Latar Belakang
NFC sudah ada di mana-mana (kartu e-money, akses, pembayaran), tapi
masih terasa "terpisah" dari kehidupan sehari-hari. Proyek ini mencoba
menyatukannya ke dalam benda yang sudah dipakai tiap hari: jam tangan.

## Tujuan
1. Menanam NFC tag standar di dalam body CA53W tanpa mengubah tampilan luar.
2. Memindahkan chip kartu e-money ke dalam jam sehingga bisa dipakai untuk
   pembayaran/tap sehari-hari.
3. Mendokumentasikan proses, kegagalan, dan hasil ukur secara terbuka.

## Tahap 1: Stiker NFC 10×20 mm (137 byte)
- Lokasi: celah antara badan jam dan bagian belakang keypad kalkulator
- Hasil: terbaca stabil, jarak baca ~ X cm (isi sesuai hasil ukurmu)
- Dokumentasi: [docs/tahap-1-stiker-ntag.md](docs/tahap-1-stiker-ntag.md)

## Tahap 2: Chip Kartu E-Money
- Rencana: ekstraksi modul chip dan kumparan dari kartu e-money,
  pindahkan ke dalam jam
- Tantangan: ukuran kumparan, detuning, pelindung logam (ferit)
- Dokumentasi: [docs/tahap-2-ekstrak-emoney.md](docs/tahap-2-ekstrak-emoney.md)

## Bahan & Alat
| Item | Keterangan |
|------|------------|
| Casio CA53W | Jam kalkulator, target implan |
| Stiker NFC 10×20 mm | 137 byte (kelas NTAG213) |
| Kartu e-money | Saldo kecil, untuk eksperimen |
| Aseton / heat gun | Ekstraksi lapisan PVC |
| Ferrite sheet | Isolasi dari logam (jika diperlukan) |
| HP + NFC Tools | Uji baca |

## Hasil Uji
| Tahap | Kondisi | Terbaca? | Jarak | Catatan |
|-------|---------|----------|-------|---------|
| 1 | Stiker di jam | Ya | ... cm | ... |
| 2 | Chip terekstrak | ... | ... | ... |

## Risiko & Disclaimer
- Eksperimen pribadi. Kartu bisa rusak dan saldo bisa hilang.
- Gunakan hanya kartu milik sendiri dengan saldo kecil.
- Tidak ada upaya menduplikasi atau menembus sistem pembayaran.

## Kredit & Referensi
- Ide implan NFC di CA53W: channel YouTube DIJAMIN
- Teknik ekstraksi chip e-money: channel YouTube DECOMB

## Lisensi
CC BY 4.0
