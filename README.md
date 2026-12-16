# Peramalan Permintaan Listrik Harian di *Great Britain* Menggunakan Model *Hybrid* SARIMA-GRU dan Analisis Risiko Kesalahan Ramalan

Kode skripsi untuk meramal permintaan listrik nasional (*National Demand*, ND) harian Great Britain
dengan model hybrid SARIMA-GRU (Zhang, 2003), beserta model SARIMA dan GRU tunggal sebagai pembanding.

## Data

- Sumber: NESO, *Historic Demand Data* (https://www.neso.energy/data-portal/historic-demand-data).
- `data/ND_Harian_Penelitian_2019-01-01_2026-09-30.csv`: data penelitian (2.830 hari) untuk membangun model.
- `data/ND_Harian_Aktual_Oktober_2026.csv`: data aktual 1 s.d. 31 Oktober 2026 (31 hari), diunduh dan
  dibersihkan setelah forecast dibuat; hanya dipakai sebagai pembanding forecast.
- Kedua file dihasilkan dari file mentah per setengah jam dengan langkah pembersihan yang sama.
- Pembagian: train 80% (1 Jan 2019 s.d. 13 Mar 2025), test 20% (14 Mar 2025 s.d. 30 Sep 2026),
  forecast 1 s.d. 31 Oktober 2026 dari data s.d. 30 Sep 2026.

## Struktur

| Folder | Isi |
|---|---|
| `data/` | Data harian bersih: data penelitian dan data aktual Oktober 2026 |
| `pembersihan/` | Pembersihan data per setengah jam NESO dan agregasi harian (data penelitian; data aktual Oktober 2026 di notebook terpisah) |
| `sarima/` | SARIMA(2,0,2)(1,1,1)7 + Fourier K = 10 pada log ND |
| `gru/` | GRU dengan lag ND dan fitur kalender |
| `hybrid/` | Hybrid SARIMA-GRU: SARIMA + GRU pada residual, dan analisis risiko kesalahan ramalan (bagian 7, hasil di `hasil_risiko/`) |
| `perbandingan/` | Perbandingan ketiga model dan uji Diebold-Mariano |

Setiap folder berisi satu notebook dan folder `hasil_*` (metrik, forecast, grafik). Folder `cache/` dan `model/`
menyimpan model yang sudah dilatih, sehingga notebook dapat dijalankan ulang tanpa melatih ulang.

## Cara menjalankan

Lokal:

```bash
pip install -r requirements.txt
jupyter notebook
```

Google Colab: unggah seluruh isi repositori ke `My Drive/skripsi_neso/`, buka notebook dengan Colab,
lalu pilih *Runtime > Run all*. Sel pertama setiap notebook menyambungkan Google Drive secara otomatis.

Urutan: `sarima`, `gru`, `hybrid`, lalu `perbandingan` (membaca hasil ketiga notebook sebelumnya).
Notebook `pembersihan/Pembersihan_Data_NESO.ipynb` membutuhkan file mentah `demanddata_2019-2026.csv`
(1 Jan 2019 s.d. 30 Sep 2026) dari portal NESO. Notebook `pembersihan/Pembersihan_Data_Aktual_Oktober_2026.ipynb`
dijalankan setelah forecast dibuat, dengan file mentah `demanddata_oktober_2026.csv`. File di `data/` sudah
tersedia, jadi kedua notebook ini tidak wajib dijalankan ulang.

## Hasil (MAPE, %)

| Model | Train | Test 1 langkah | Test rolling 31 hari | Forecast Okt 2026 |
|---|---|---|---|---|
| SARIMA | 3,41 | 3,82 | 4,99 | 4,30 |
| GRU | 3,15 | 3,79 | 5,42 | 4,83 |
| Hybrid SARIMA-GRU | 2,95 | 3,58 | 4,92 | 4,27 |

## Analisis risiko kesalahan ramalan (notebook `hybrid`, bagian 7)

Galat e = aktual - ramalan. e > 0 berarti underforecast (pasokan kurang), e < 0 overforecast (pasokan berlebih).

- Data test: galat ramalan satu langkah (566 hari).
- VaR dan Expected Shortfall 95% dan 99% untuk kedua arah (seluruh hari, musim dingin Des-Feb, Mar-Nov),
  ditaksir dengan statistik terurut Acerbi & Tasche (2002): w = floor(n(1-p)), VaR = kerugian terbesar ke-w,
  ES = rata-rata w kerugian terbesar.
- Batas VaR harian (simulasi historis): ramalan + kuantil galat satu langkah yang diketahui s.d. hari sebelumnya
  (galat validasi + galat test sebelumnya), lalu backtesting dengan uji Kupiec (1995) dan Christoffersen (1998).
