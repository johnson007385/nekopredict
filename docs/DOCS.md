# Dokumentasi NekoPredict

**NekoPredict** adalah simulator pasar prediksi harga HYPE. Pemain menebak band harga tempat HYPE akan berada setelah ronde 3 menit selesai, menggunakan saldo virtual tanpa wallet dan tanpa uang asli.

- Website: https://nekopredict.pages.dev/
- Repository: https://github.com/johnson007385/nekopredict
- White paper: [WHITEPAPER.md](WHITEPAPER.md)

> Semua HYPE di NekoPredict adalah saldo permainan. Saldo tidak bisa ditarik, ditransfer, ditukar, atau dicairkan menjadi aset asli.

## Cara bermain

### 1. Periksa status feed

Di bagian atas halaman ada indikator feed:

- **Live feed:** harga HYPE diambil dari API publik CoinGecko.
- **Simulated feed:** API tidak dapat dijangkau, jadi halaman memakai harga simulasi yang diberi label jelas.

Ronde dengan feed simulasi tetap bisa dimainkan untuk latihan, tetapi hasilnya tidak menggambarkan pasar asli.

### 2. Lihat harga pembuka dan hitung mundur

Setiap ronde berlangsung **3 menit**. Harga HYPE pada awal ronde menjadi harga pembuka dan titik tengah pembagian band.

Halaman menampilkan:

- harga HYPE saat ini;
- perubahan harga selama ronde;
- sisa waktu;
- grafik pergerakan harga;
- garis batas band;
- total pool;
- fee protokol sebesar **1%**.

### 3. Pilih satu dari enam band

Setiap band bagian dalam lebarnya **0,6%** dari harga pembuka.

| Band | Arti | Rentang hasil |
|---|---|---|
| Down a lot | Turun banyak | Di bawah −1,20% |
| Down a bit | Turun sedang | −1,20% sampai −0,60% |
| Down a hair | Turun sedikit | −0,60% sampai 0% |
| Up a hair | Naik sedikit | 0% sampai +0,60% |
| Up a bit | Naik sedang | +0,60% sampai +1,20% |
| Up a lot | Naik banyak | Di atas +1,20% |

Band yang sedang berisi harga saat ini diberi penanda khusus. Penanda itu hanya menunjukkan posisi sementara, bukan hasil akhir.

### 4. Masukkan jumlah stake

Klik band, masukkan jumlah HYPE virtual, lalu tekan tombol **Lock it in**.

Setelah taruhan masuk:

- saldo virtual langsung berkurang;
- stake ditambahkan ke pool band tersebut;
- taruhan muncul di daftar taruhan ronde berjalan;
- taruhan tidak bisa dibatalkan atau dipindahkan.

Pemain boleh memasang taruhan tambahan selama saldo masih cukup, termasuk pada band yang berbeda.

### 5. Baca odds dan estimasi payout

Setiap kartu band menampilkan:

- jumlah HYPE virtual di pool band;
- odds saat ini;
- porsi pool band terhadap total pool;
- stake pemain pada band tersebut, jika ada.

Panel taruhan menampilkan estimasi payout apabila band pilihan menang. Estimasi dapat berubah karena pool simulasi dan taruhan tambahan dapat masuk sebelum ronde selesai.

Band yang ramai biasanya membayar lebih kecil karena hadiah dibagi ke lebih banyak pemenang. Band yang sepi dapat membayar lebih besar, tetapi biasanya lebih sulit terjadi.

### 6. Tunggu settlement

Harga penyelesaian bukan harga terakhir yang muncul di layar. NekoPredict mengambil sampel harga selama **15 detik terakhir**, lalu memakai nilai **median** sampel tersebut sebagai harga settlement.

Cara ini mengurangi pengaruh satu lonjakan harga sesaat. Band yang berisi harga median menjadi band pemenang.

### 7. Terima payout virtual

Fee **1%** dipotong dari total pool. Sisa pool dibagikan kepada pemenang secara proporsional berdasarkan besar stake mereka di band pemenang.

Rumus payout:

```text
payout = stake pemain × total pool × 0,99 / pool band pemenang
```

Contoh:

```text
Stake pemain        = 10 HYPE
Total pool          = 600 HYPE
Pool band pemenang  = 150 HYPE

Payout = 10 × 600 × 0,99 / 150
       = 39,60 HYPE
```

Jika band pilihan kalah, stake tetap berada di pool untuk dibagikan kepada pemenang.

## Saldo dan riwayat

- Saldo awal: **100 HYPE virtual**.
- Tombol **Refill to 100** mengembalikan saldo permainan menjadi 100 HYPE.
- Refill tidak membatalkan taruhan yang sudah masuk pada ronde berjalan.
- Riwayat ronde selesai ditampilkan di halaman.
- Saldo dan riwayat disimpan di `localStorage` browser.
- Data hilang jika data situs/browser dibersihkan.
- Data tidak tersinkronisasi antarperangkat.

## Aturan ringkas

| Parameter | Nilai |
|---|---:|
| Aset | HYPE/USD |
| Durasi ronde | 3 menit |
| Jumlah band | 6 |
| Lebar band dalam | 0,6% |
| Batas band luar | ±1,20% |
| Saldo awal | 100 HYPE virtual |
| Fee protokol | 1% dari total pool |
| Harga settlement | Median sampel 15 detik terakhir |
| Wallet | Tidak diperlukan |
| Uang asli | Tidak digunakan |

## Feed harga

NekoPredict membaca harga HYPE dari endpoint publik CoinGecko:

```text
https://api.coingecko.com/api/v3/simple/price?ids=hyperliquid&vs_currencies=usd
```

Jika permintaan gagal, halaman beralih ke feed simulasi dan menampilkannya pada indikator feed. Jangan menganggap hasil ronde feed simulasi sebagai data pasar asli.

## Arsitektur teknis

NekoPredict adalah aplikasi web statis satu halaman.

```text
Browser pengguna
├── index.html
│   ├── HTML: struktur halaman
│   ├── CSS: tampilan responsif
│   └── JavaScript: ronde, band, pool, taruhan, settlement, riwayat
├── CoinGecko API: harga HYPE/USD
└── localStorage: saldo dan riwayat lokal

GitHub repository
└── push ke branch main

Cloudflare Pages
└── deploy otomatis dari GitHub
```

Tidak ada:

- backend aplikasi;
- database;
- akun pengguna;
- koneksi wallet;
- smart contract;
- penyimpanan dana;
- transaksi on-chain.

Pool peserta lain dan sebagian aktivitas pool adalah simulasi di browser. NekoPredict versi saat ini bukan pasar multipemain dan hasil ronde tidak dicatat di blockchain.

## Struktur repository

```text
nekopredict/
├── index.html          # Seluruh aplikasi web
├── _headers            # Header Cloudflare Pages
└── docs/
    ├── WHITEPAPER.md   # White paper proyek
    └── DOCS.md         # Dokumentasi pengguna dan teknis
```

## Menjalankan secara lokal

Karena aplikasinya statis, file `index.html` dapat dibuka langsung di browser. Untuk perilaku yang lebih mirip hosting, jalankan server statis sederhana dari folder repository:

```bash
python3 -m http.server 8000
```

Lalu buka:

```text
http://localhost:8000
```

Harga live membutuhkan koneksi internet dan akses ke API publik CoinGecko. Jika API tidak menjawab, aplikasi memakai feed simulasi berlabel.

## Deploy

Website dihosting di Cloudflare Pages dan terhubung ke repository GitHub `johnson007385/nekopredict`.

Alur update:

1. Ubah file di repository.
2. Commit perubahan.
3. Push ke branch `main`.
4. Cloudflare Pages melakukan deploy otomatis.
5. Periksa https://nekopredict.pages.dev/ setelah deploy selesai.

File `_headers` memastikan halaman utama dikirim sebagai `text/html`.

## Pemecahan masalah

### Halaman tampil sebagai kode HTML mentah

Kemungkinan browser masih menyimpan cache versi lama. Coba refresh keras atau buka website dalam mode incognito/private.

### Harga tidak bergerak atau feed bertuliskan simulated

API CoinGecko mungkin sedang lambat, terkena batas permintaan, atau tidak dapat dijangkau dari jaringan pengguna. Permainan tetap berjalan dengan feed simulasi berlabel. Muat ulang halaman untuk mencoba feed live lagi.

### Saldo atau riwayat hilang

Saldo dan riwayat hanya disimpan di browser. Membersihkan data situs, mengganti browser, atau memakai mode private dapat membuat data tidak tersedia lagi. Gunakan tombol refill untuk kembali ke 100 HYPE virtual.

### Estimasi payout berubah

Estimasi berubah setiap kali pool berubah. Angka final dihitung dari total pool dan pool band pemenang pada saat settlement.

### Taruhan tidak bisa dibatalkan

Taruhan yang sudah dikonfirmasi memang tidak dapat ditarik selama ronde berjalan. Periksa band dan jumlah stake sebelum menekan **Lock it in**.

## Keamanan dan privasi

NekoPredict tidak pernah meminta:

- private key;
- seed phrase;
- password;
- email;
- koneksi wallet;
- deposit.

Jangan memasukkan data rahasia apa pun ke halaman yang mengaku sebagai NekoPredict. Saldo dan riwayat permainan hanya berada di browser pengguna.

## Batasan

- Saldo HYPE hanya virtual dan tidak bernilai uang.
- Pool peserta lain adalah simulasi.
- Harga live bergantung pada satu API publik.
- Feed cadangan menghasilkan harga simulasi.
- Hasil tidak diaudit atau dicatat on-chain.
- Saldo lokal dapat hilang atau diubah dari sisi browser.
- Website ini bukan layanan judi, platform trading, produk investasi, atau nasihat keuangan.

## Lisensi dan penggunaan

Dokumentasi ini menjelaskan simulator edukasi NekoPredict. Gunakan website untuk belajar mekanisme pasar prediksi dan manajemen risiko secara aman, bukan sebagai dasar keputusan keuangan dengan uang asli.
