# Analisa Tanya Sampai Beli — v1

Tujuan: tahu produk apa yang paling banyak DITANYA dan paling banyak DIBELI.
App ini berdiri sendiri: Sheet, Apps Script, pengguna, dan PIN-nya terpisah dari CS Monitor.

## File
| File | Fungsi |
|---|---|
| `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png` | App (upload ke GitHub Pages) |
| `TanyaBeli_AppsScript.gs` | Server (tempel ke Apps Script) |

## Pasang (sekali saja, ±10 menit)
1. **Google Sheet baru** yang kosong. Jangan pakai Sheet CS Monitor.
2. Di Sheet itu: **Extensions > Apps Script**. Hapus kode bawaan, tempel semua isi `TanyaBeli_AppsScript.gs`, Save.
3. Pilih fungsi **`setupAwal`** di dropdown atas, klik **Run**, setujui izin. Ini membuat 5 tab, 11 produk awal, dan 2 pengguna (Lukman = Manager, Mbak Tri = CS).
4. **Deploy > New deployment > Web app**. Execute as: **Me**. Who has access: **Anyone**. Salin URL yang berakhiran `/exec`.
5. **GitHub Pages**: buat repo/folder BARU, upload kelima file app. Buka alamatnya di HP.
6. Layar pertama meminta URL server. Tempel URL `/exec` dari langkah 4 (sekali per perangkat).
7. PIN Manager (Lukman) ada di tab **Users**, kolom PIN. CS cukup memilih nama, tanpa PIN.
8. Tambah CS lain di **Pengaturan > Pengguna**.

## Sebelum dipakai sungguhan
Coba catat beberapa data, lalu **Pengaturan > Reset data uji** (ketik `RESET`). Datanya diarsipkan dulu ke tab baru di Sheet.

## Cara pakai
- **Catat**: ketuk produk yang ditanya (maks 3), isi nama atau 4 digit WA, Simpan. Kalau langsung beli, ketuk Langsung Beli, pilih produk yang dibeli, isi nilai nota.
- **Daftar**: konsumen yang baru tanya. Ketuk Jadi Beli kalau mereka akhirnya beli.
- **Hasil**: Top 10 ditanya, Top 10 dibeli, tabel ditanya vs dibeli. Filter hanya periode dan CS.

## Cara membaca Hasil
- **% jadi beli** = konsumen yang tanya DAN beli produk itu ÷ konsumen yang tanya produk itu.
- **Periode** dihitung dari tanggal konsumen bertanya, bukan tanggal beli.
- **Omzet per produk**: nilai satu nota dibagi rata ke produk yang dibeli di nota itu. Totalnya tetap sama dengan jumlah nilai nota.
- **Potensial / Cari hambatan**: muncul kalau % jadi beli produk itu 10 poin atau lebih di atas / di bawah rata-rata semua produk.
- **Data sedikit**: produk yang ditanya kurang dari 10 konsumen (bisa diubah di Pengaturan). Belum dinilai.

## Update versi berikutnya
- App: upload `index.html` dan `sw.js` baru, lalu tutup app sepenuhnya dan buka lagi.
- Server: tempel kode baru, **Deploy > Manage deployments > pensil > Version: New version > Deploy**. URL tidak berubah.

## Catatan keamanan
PIN disimpan sebagai teks di tab Users, bisa dibaca siapa saja yang punya akses edit Sheet. Jangan sebar URL `/exec` dan batasi akses edit Sheet.
