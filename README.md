# Pemodelan Ketidakpastian Prestasi Akademik Siswa dengan Bayesian Network

Proyek mata kuliah Kecerdasan Buatan ini mengimplementasikan Bayesian Network untuk memodelkan ketidakpastian prestasi akademik siswa. Sistem memprediksi status kelulusan berdasarkan pendidikan orang tua, riwayat kegagalan kelas, keinginan melanjutkan pendidikan tinggi, dan waktu belajar.

Dataset yang digunakan adalah Student Performance - Portuguese Course dari UCI:

- Dataset: `student-por.csv`
- Jumlah data awal: 649 siswa
- Jumlah data setelah membuang `G3 = 0`: 634 siswa
- Data latih: 507 siswa
- Data uji: 127 siswa
- Target: `G`
- Variabel prediktor: `Medu`, `Fedu`, `failures`, `higher`, dan `studytime`

Target dikonversi menjadi:

- `Lulus`: `G3 >= 10`
- `TidakLulus`: `G3 < 10`

## Kelompok 23

| Nama | NIM |
|---|---|
| Muhammad Rizqi Rafliansyah | M0403241052 |
| Aufa Alifiyanto | M0403241151 |
| Muhammad Aulia Alfarisi | M0403241193 |
| Hardian Indrajati | M0503261059 |

## Notebook Utama

### `Notebook Final.ipynb`

Notebook ini merupakan implementasi lengkap untuk laporan akhir dan mencakup seluruh tahapan proyek:

1. Pengaturan parameter dan pemuatan dataset.
2. Praproses serta pembagian data latih/uji secara stratified.
3. Pemilihan variabel dan diskretisasi.
4. Penentuan struktur DAG.
5. Estimasi Conditional Probability Table (CPT) menggunakan Laplace smoothing.
6. Inferensi pada skenario E0-E6.
7. Validasi perhitungan manual.
8. Analisis sensitivitas.
9. Evaluasi model pada data uji.
10. Penyimpanan tabel, CPT, data diskret, dan gambar.

Notebook ini menggunakan semua keputusan pemodelan dari data latih saja. Data uji hanya digunakan pada tahap evaluasi model.

Untuk menjalankan notebook final:

```bash
jupyter notebook "Notebook Final.ipynb"
```

Jalankan semua sel dari atas ke bawah menggunakan **Run All**. Letakkan `student-por.csv` dalam folder yang sama dengan notebook.

## Notebook dan Script Pendukung

| Berkas | Fungsi |
|---|---|
| `Notebook Final.ipynb` | Implementasi final, estimasi CPT, inferensi, sensitivitas, dan evaluasi |
| `Proses Awal-v.1.2.ipynb` | Eksplorasi awal struktur DAG dan diskretisasi |
| `Proses Awal.ipynb` | Versi awal analisis praproses dan struktur model |
| `seleksifitur.py` | Seleksi fitur, ranking Cramer's V, dan profil fitur |
| `grafik_variabel_terpilih.py` | Menghitung peluang lulus dan membuat grafik variabel terpilih |

## Struktur DAG Final

Struktur Bayesian Network yang digunakan adalah:

```text
Medu      -> higher
Fedu      -> higher
failures  -> G
higher    -> G
studytime -> G
```

Panah ini dipilih berdasarkan gabungan dukungan data, Cramer's V, nilai p-value, dan justifikasi domain.

## Aturan Diskretisasi

| Variabel | Kategori |
|---|---|
| `Medu` | Dasar: `< 3`; Lanjut: `>= 3` |
| `Fedu` | Dasar: `< 3`; Lanjut: `>= 3` |
| `failures` | Tidak: `= 0`; Pernah: `>= 1` |
| `higher` | Tidak: `no`; Ya: `yes` |
| `studytime` | Rendah: `1`; Sedang: `2`; Tinggi: `3-4` |
| `G` | TidakLulus: `G3 < 10`; Lulus: `G3 >= 10` |

Nilai `G1`, `G2`, dan `G3` dikeluarkan sebagai kandidat prediktor untuk mencegah kebocoran target. Fitur demografis sensitif juga dikeluarkan pada tahap seleksi awal.

## Estimasi CPT

Notebook final memperkirakan CPT untuk keenam node:

```text
Medu
Fedu
failures
higher
studytime
G
```

Estimasi CPT menggunakan Laplace smoothing:

$$
P(X = x \mid \text{Pa}(X)) = \frac{N(X = x, \text{Pa}(X)) + \alpha}{\sum_{x'} N(X = x', \text{Pa}(X)) + \alpha |\text{Val}(X)|}
$$

Nilai default adalah `alpha = 1`.

## Inferensi

Inferensi dihitung dari joint distribution:

$$
P(\text{Medu}, \text{Fedu}, \text{failures}, \text{higher}, \text{studytime}, G) = \prod_{X} P\big(X \mid \text{Pa}(X)\big)
$$

Notebook menyediakan inferensi untuk skenario E0-E6 serta analisis sensitivitas terhadap:

- Perubahan parameter CPT.
- Nilai smoothing `alpha`.
- Pengelompokan kategori `studytime`.

## Evaluasi pada Data Uji

Hasil evaluasi pada 127 data uji adalah:

| Metrik | Model Bayesian Network | Model Prior |
|---|---:|---:|
| Brier score | 0.098884 | 0.116340 |
| Log loss | 0.335990 | 0.395252 |
| ROC AUC | 0.744652 | 0.500000 |
| Balanced accuracy | 0.705615 | 0.500000 |

Ambang balanced accuracy mengikuti peluang prior lulus pada data latih, sekitar `0.8461`.

Confusion matrix model Bayesian Network:

| Aktual \ Prediksi | TidakLulus | Lulus |
|---|---:|---:|
| TidakLulus | 9 | 8 |
| Lulus | 13 | 97 |

## Struktur Berkas Utama

| Berkas | Fungsi |
|---|---|
| `student-por.csv` | Dataset utama Bahasa Portugis |
| `student-mat.csv` | Dataset alternatif Matematika |
| `student.txt` | Deskripsi atribut dataset |
| `train_mentah.csv` | Data latih mentah |
| `test_mentah.csv` | Data uji mentah |
| `train_diskret.csv` | Data latih diskret |
| `test_diskret.csv` | Data uji diskret |
| `tabel_diskretisasi.csv` | Aturan diskretisasi |
| `tabel_pasangan_variabel.csv` | Hubungan antar variabel |
| `tabel_panah.csv` | Struktur dan justifikasi panah DAG |
| `tabel_ukuran_cpt.csv` | Ukuran CPT dan parameter bebas |
| `dag_edges.txt` | Daftar edge DAG |
| `dag.png` | Visualisasi DAG |
| `grafik_inferensi.png` | Grafik hasil inferensi |
| `grafik_variabel_terpilih.png` | Distribusi variabel terpilih beserta peluang lulus |
| `peluang_lulus_variabel_terpilih.csv` | Tabel `n`, kategori, batas, dan peluang lulus |

Notebook final dapat menghasilkan keluaran berikut:

- `train_diskret.csv`
- `test_diskret.csv`
- `tabel_diskretisasi.csv`
- `tabel_pasangan_variabel.csv`
- `tabel_panah.csv`
- `tabel_ukuran_cpt.csv`
- `tabel_inferensi_E0_E6.csv`
- `tabel_manual_E1.csv`
- `tabel_sensitivitas_parameter.csv`
- `tabel_sensitivitas_alpha.csv`
- `tabel_sensitivitas_diskretisasi.csv`
- `tabel_evaluasi_uji.csv`
- `cpt_<node>.csv` untuk setiap node
- `dag_edges.txt`
- `dag.png`
- `grafik_inferensi.png`


## Catatan

- Semua perhitungan batas kategori dan CPT menggunakan data latih agar tidak terjadi kebocoran data.
- Data uji hanya dipakai untuk mengukur performa model akhir.
- Struktur DAG dapat dieksplorasi ulang dengan mengubah `EDGES` pada bagian penentuan struktur, kemudian menjalankan ulang notebook dari bagian tersebut sampai akhir.
