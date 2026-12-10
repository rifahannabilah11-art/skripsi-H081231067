# Peramalan Permintaan Listrik Harian *Great Britain* Menggunakan Model *Hybrid* SARIMA-GRU

Kode skripsi untuk meramal permintaan listrik nasional (*National Demand*, ND) harian Great Britain
dengan model hybrid SARIMA-GRU (Zhang, 2003), beserta model SARIMA dan GRU tunggal sebagai pembanding.

## Data

- Sumber: NESO, *Historic Demand Data* (https://www.neso.energy/data-portal/historic-demand-data).
- Data bersih harian 1 Jan 2019 s.d. 31 Okt 2026: https://github.com/rifahannabilah11-art/data
- Pembagian: train 80% (1 Jan 2019 s.d. 13 Mar 2025), test 20% (14 Mar 2025 s.d. 30 Sep 2026),
  forecast 1 s.d. 31 Oktober 2026 dibandingkan dengan data aktual.

## Struktur

| Folder | Isi |
|---|---|
| `pembersihan/` | Pembersihan data setengah jam-an NESO dan agregasi harian |
| `sarima/` | SARIMA(2,0,2)(1,1,1)7 + Fourier K = 10 pada log ND |
| `gru/` | GRU dengan lag ND dan fitur kalender |
| `hybrid/` | Hybrid SARIMA-GRU: SARIMA + GRU pada residual |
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
Notebook `pembersihan` membutuhkan file mentah `demanddata_2017-2026.csv` dari portal NESO.

## Hasil (MAPE, %)

| Model | Train | Test 1 langkah | Test rolling 31 hari | Forecast Okt 2026 |
|---|---|---|---|---|
| SARIMA | 3,41 | 3,82 | 4,99 | 4,30 |
| GRU | 3,15 | 3,79 | 5,42 | 4,83 |
| Hybrid SARIMA-GRU | 2,95 | 3,58 | 4,92 | 4,27 |
