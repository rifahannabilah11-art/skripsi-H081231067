# Akurasi Model *Hybrid* SARIMA-GRU dalam Peramalan Permintaan Listrik Harian di *Great Britain* dan Analisis Risiko Kesalahan Ramalan

Repositori ini berisi kode skripsi untuk meramal permintaan listrik harian (*National Demand*, ND) di
*Great Britain*. Model utamanya adalah hybrid SARIMA-GRU dengan pola Zhang (2003): SARIMA menangkap pola
linear, lalu GRU mempelajari sisa (residual) yang belum tertangkap SARIMA. Model SARIMA dan GRU tunggal
ikut dibangun sebagai pembanding.

Setiap notebook dijalankan berurutan dari atas ke bawah. Konfigurasi (path, proporsi data, orde,
ruang hyperparameter, seed) dikumpulkan di sel awal. Langkah analisis dibungkus dalam fungsi dan kelas
kecil yang menerima semua masukannya lewat parameter (tanpa variabel global di dalam fungsi), dilengkapi
anotasi tipe dan docstring format Google. Kode mengikuti PEP 8 (diperiksa dengan flake8, pep8-naming,
dan flake8-docstrings; panjang baris 79 karakter).

## Data

- Sumber: NESO, *Historic Demand Data* (https://www.neso.energy/data-portal/historic-demand-data).
- `data/ND_Harian_Penelitian_2019-01-01_2026-09-30.csv`: rata-rata ND harian selama 2.830 hari. Seluruh
  model dibangun dari data ini.
- `data/ND_Harian_Aktual_Oktober_2026.csv`: ND aktual 1 sampai 31 Oktober 2026. File ini baru dibaca
  setelah ramalan Oktober selesai dibuat, dan hanya dipakai untuk menilai ramalan tersebut.

Pembagian data mengikuti urutan waktu:

| Model | Train | Validation | Test |
|---|---|---|---|
| SARIMA | 80% (1 Jan 2019 s.d. 13 Mar 2025) | tidak ada | 20% (14 Mar 2025 s.d. 30 Sep 2026) |
| GRU dan hybrid | 70% | 10% (bagian akhir train) | 20% (periode yang sama dengan SARIMA) |

SARIMA tidak memerlukan data validation karena ordenya dipilih dengan AICc pada data train. GRU memerlukan
data validation untuk memilih hyperparameter dan menentukan kapan pelatihan dihentikan. Data test ketiga
model sama persis, sehingga hasilnya dapat dibandingkan secara adil.

## Isi repositori

| Folder | Isi |
|---|---|
| `data/` | Data harian yang sudah bersih |
| `pembersihan/` | Cara data mentah per setengah jam dari NESO dibersihkan dan dirata-ratakan menjadi data harian |
| `sarima/` | SARIMA(2,0,2)(1,1,1)<sub>7</sub> + Fourier K = 10 pada log ND. Orde dipilih lewat *grid search* 36 kombinasi (`grid_search_orde.csv`), dan K dipilih lewat `pencarian_K.csv` |
| `gru/` | GRU tunggal dengan input ND beberapa hari sebelumnya dan fitur kalender |
| `hybrid/` | Hybrid SARIMA-GRU, ditambah analisis risiko kesalahan ramalan (hasilnya di `hasil_risiko/`) |
| `perbandingan/` | Perbandingan ketiga model dan uji Diebold-Mariano |

Setiap folder model berisi satu notebook dan satu folder `hasil_*` untuk tabel serta grafik. Folder
`cache/` dan `model/` menyimpan model yang sudah dilatih. Dengan begitu, notebook GRU dan hybrid dapat
dijalankan ulang dalam beberapa menit tanpa melatih ulang dari awal.

Gambar yang dimuat di naskah skripsi dibuat oleh bagian terakhir notebook ("Gambar pada naskah skripsi")
dan disimpan di subfolder `gambar_naskah/`:

| Gambar naskah | Notebook | File |
|---|---|---|
| Gambar 6 sampai 10 | `sarima/` | `hasil_sarima/gambar_naskah/gambar_06_*.png` sampai `gambar_10_*.png` |
| Gambar 11 sampai 14 | `hybrid/` | `hasil_hybrid/gambar_naskah/gambar_11_*.png` sampai `gambar_14_*.png` |
| Gambar 15 dan 16 | `perbandingan/` | `hasil_perbandingan/gambar_naskah/gambar_15_*.png` dan `gambar_16_*.png` |

Gambar 1 sampai 4 (arsitektur GRU) diambil dari Zhang et al. (2023), dan Gambar 5 adalah diagram alur
penelitian, sehingga keduanya tidak dibuat oleh kode.

## Cara menjalankan

Jalankan notebook dengan urutan ini: `sarima`, `gru`, `hybrid`, lalu `perbandingan`. Notebook
`perbandingan` membaca hasil dari ketiga notebook sebelumnya, jadi harus dijalankan paling akhir.

**Google Colab (tanpa Google Drive).** Klik tautan di bawah ini. Sel pertama setiap notebook mengunduh
repositori publik ini ke `/content` di Colab, sehingga data, cache model, dan hasil notebook lain langsung
tersedia. Tidak perlu mengunggah file atau menghubungkan Google Drive.

| Notebook | Buka di Colab |
|---|---|
| SARIMA + Fourier | [SARIMA_Fourier_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/skripsi-H081231067/blob/main/sarima/SARIMA_Fourier_NESO.ipynb) |
| GRU tunggal | [GRU_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/skripsi-H081231067/blob/main/gru/GRU_NESO.ipynb) |
| Hybrid SARIMA-GRU dan analisis risiko | [Hybrid_SARIMA_GRU_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/skripsi-H081231067/blob/main/hybrid/Hybrid_SARIMA_GRU_NESO.ipynb) |
| Perbandingan dan uji Diebold-Mariano | [Perbandingan_Model_NESO.ipynb](https://colab.research.google.com/github/rifahannabilah11-art/skripsi-H081231067/blob/main/perbandingan/Perbandingan_Model_NESO.ipynb) |

Setelah notebook terbuka, pilih *Runtime > Run all*. Sel kedua memasang versi pustaka yang dipakai dalam
penelitian (sama dengan `requirements.txt`) melalui `%pip install`. Jika ada paket yang terpasang ulang, pilih
*Runtime > Restart session*, lalu jalankan notebook dari awal; langkah ini cukup sekali. Peringatan pip
tentang `google-colab` atau `numba` boleh diabaikan. Hasil yang dibuat di Colab hilang ketika sesi Colab
berakhir; hasil resmi penelitian tetap tersimpan di repositori ini.

**Komputer sendiri.**

```bash
pip install -r requirements.txt
jupyter notebook
```

Kedua notebook di `pembersihan/` membutuhkan file mentah dari portal NESO. Notebook data penelitian
memakai `demanddata_2019-2026.csv`, dan notebook data Oktober memakai `demanddata_oktober_2026.csv`.
Kedua file itu tidak disertakan dalam repositori. Hasil bersihnya sudah tersedia di `data/`, jadi
notebook pembersihan tidak perlu dijalankan ulang.

## Hasil (MAPE, %)

| Model | Train | Test (1 langkah) | Oktober 2026 (31 hari) |
|---|---|---|---|
| SARIMA | 3,41 | 3,82 | 4,30 |
| GRU | 3,15 | 3,79 | 4,83 |
| Hybrid SARIMA-GRU | 2,95 | 3,58 | 4,27 |

*Test (1 langkah)* berarti setiap hari diramal memakai data aktual sampai hari sebelumnya.
*Oktober 2026* berarti ramalan 31 hari sekaligus, dibuat dari data sampai 30 September 2026.

Sebagai evaluasi tambahan (tidak dipakai di naskah), ramalan 31 hari juga diuji secara bergulir di
seluruh data test: setiap awal bulan model meramal sampai akhir bulan itu. MAPE-nya SARIMA 4,99%,
GRU 5,42%, dan hybrid 4,92%. Pada ramalan sebulan ke depan ini, hybrid setara dengan SARIMA
(uji Diebold-Mariano tidak signifikan). Rinciannya ada di bagian akhir setiap notebook dan di
notebook `perbandingan`.

## Analisis risiko kesalahan ramalan

Bagian ini ada di notebook `hybrid`. Galat dihitung sebagai e = aktual - ramalan. Nilai e positif
berarti *underforecast* (ramalan terlalu rendah, sehingga pasokan berisiko kurang). Nilai e negatif
berarti *overforecast* (ramalan terlalu tinggi, sehingga pasokan berlebih).

- Galat yang dianalisis adalah galat ramalan 1 langkah pada data test (566 hari).
- VaR dan Expected Shortfall (ES) 95% dan 99% dihitung untuk kedua arah, pada seluruh hari, musim
  dingin (Desember sampai Februari), dan Maret sampai November. Penaksirnya statistik terurut menurut
  Acerbi & Tasche (2002): w = floor(n(1 - p)), VaR adalah kerugian terbesar ke-w, dan ES adalah rata-rata
  w kerugian terbesar.
- Batas VaR harian dihitung dari galat yang sudah diketahui sampai hari sebelumnya. Batas ini kemudian
  diuji dengan uji Kupiec (1995) dan uji Christoffersen (1998).
