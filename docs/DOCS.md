# Dokumentasi NekoPredict

NekoPredict adalah simulator prediksi harga HYPE selama 3 menit. Semua saldo bersifat virtual: tanpa wallet, deposit, dan uang asli.

- Website: https://nekopredict.pages.dev/
- White paper: [WHITEPAPER.md](WHITEPAPER.md)

## Cara bermain

1. Pemain mulai dengan **100 HYPE virtual**.
2. Setiap ronde berlangsung **3 menit**.
3. Pilih satu dari **6 band harga**, masukkan stake, lalu tekan **Lock it in**.
4. Taruhan yang sudah masuk tidak bisa dibatalkan.
5. Harga penyelesaian adalah **median harga selama 15 detik terakhir**.
6. Band yang berisi harga penyelesaian menjadi pemenang.

## Band harga

| Band | Rentang dari harga pembuka |
|---|---|
| Down a lot | Di bawah −1,20% |
| Down a bit | −1,20% sampai −0,60% |
| Down a hair | −0,60% sampai 0% |
| Up a hair | 0% sampai +0,60% |
| Up a bit | +0,60% sampai +1,20% |
| Up a lot | Di atas +1,20% |

## Payout

Fee protokol sebesar **1%** dipotong dari total pool. Sisanya dibagi ke pemenang secara proporsional:

```text
payout = stake × total pool × 0,99 / pool band pemenang
```

Band yang ramai biasanya membayar lebih kecil. Band yang sepi dapat membayar lebih besar, tetapi umumnya lebih sulit terjadi. Estimasi payout dapat berubah sampai ronde selesai.

## Hal penting

- Harga live berasal dari API publik CoinGecko.
- Jika API gagal, website memakai feed simulasi yang diberi label jelas.
- Pool peserta lain adalah simulasi, bukan pemain asli.
- Saldo dan riwayat hanya disimpan di browser melalui `localStorage`.
- Membersihkan data browser dapat menghapus saldo dan riwayat.
- Tombol refill mengembalikan saldo virtual menjadi 100 HYPE.
- NekoPredict bukan platform trading, layanan judi, produk investasi, atau nasihat keuangan.
