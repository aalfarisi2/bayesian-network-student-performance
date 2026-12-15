# bayesian-network-student-performance
Probabilistic modeling of student academic performance and pass outcomes in Portuguese secondary schools using a Bayesian Network on the UCI Student Performance dataset.
# Bayesian Network untuk Prediksi Kelulusan Siswa

Proyek mata kuliah Kecerdasan Buatan ini membangun alur analisis untuk memprediksi status kelulusan siswa menggunakan Bayesian Network. Alur dimulai dari praproses data, pembagian data latih/uji, seleksi fitur, diskretisasi, penentuan struktur DAG, sampai penyediaan data diskret untuk tahap pemodelan berikutnya.

Dataset yang digunakan adalah [Student Performance - Portuguese Course](https://archive.ics.uci.edu/dataset/320/student+performance). Target analisis adalah nilai akhir `G3`, yang dikonversi menjadi variabel biner:

- `Lulus`: `G3 >= 10`
- `TidakLulus`: `G3 < 10`

## Kelompok 23

| Nama | NIM |
|---|---|
| Muhammad Rizqi Rafliansyah | M0403241052 |
| Aufa Alifiyanto | M0403241151 |
| Muhammad Aulia Alfarisi | M0403241193 |
| Hardian Indrajati | M0503261059 |

## Ringkasan Proyek

Tahap awal proyek melakukan:

1. Membaca dataset `student-por.csv`.
2. Membuang siswa dengan `G3 = 0`.
3. Membuat target `G` dari `G3`.
4. Membagi data secara stratifikasi menjadi data latih dan data uji.
5. Melakukan ranking fitur menggunakan Cramer's V, Mutual Information, dan selisih peluang lulus.
6. Mendiskretisasi fitur agar setiap node memiliki 2-3 kategori.
7. Menganalisis hubungan antarvariabel dengan uji chi-square pvalue dan Cramer's V.
8. Menentukan struktur DAG dan menghitung ukuran Conditional Probability Table (CPT).
9. Menyimpan data latih/uji mentah dan diskret untuk anggota tim.

Variabel yang dipilih sebagai node adalah:

- `Medu`: pendidikan ibu
- `Fedu`: pendidikan ayah
- `failures`: riwayat pernah gagal kelas
- `higher`: keinginan melanjutkan pendidikan tinggi
- `studytime`: waktu belajar mingguan
- `G`: status kelulusan

## Struktur DAG

Struktur DAG yang digunakan saat ini adalah:

```text
Medu      -> higher
Fedu      -> higher
failures  -> G
higher    -> G
studytime -> G
```

Penentuan panah mempertimbangkan dukungan data serta justifikasi akademik. Struktur dapat dieksplorasi kembali melalui bagian pengaturan dan bagian eksplorasi DAG pada notebook `Proses Awal-v.1.2.ipynb`.

## Praproses dan Pembagian Data

- Data awal: 649 siswa.
- Siswa dengan `G3 = 0` dibuang: 15 siswa.
- Data yang dipakai: 634 siswa.
- Data latih: 507 siswa.
- Data uji: 127 siswa.
- Seed pembagian data: `42`.
- Proporsi lulus pada data latih: sekitar `86.6%`.

Semua pembelajaran batas diskretisasi dan statistik fitur hanya menggunakan data latih. Data uji tidak digunakan untuk menentukan aturan atau struktur model.

## Aturan Diskretisasi

| Node | Kategori |
|---|---|
| `Medu` | Dasar `< 3`, Lanjut `>= 3` |
| `Fedu` | Dasar `< 3`, Lanjut `>= 3` |
| `failures` | Tidak `= 0`, Pernah `>= 1` |
| `higher` | Tidak `= no`, Ya `= yes` |
| `studytime` | Rendah `= 1`, Sedang `= 2`, Tinggi `= 3-4` |
| `G` | TidakLulus `G3 < 10`, Lulus `G3 >= 10` |

Fitur `G1`, `G2`, dan `G3` dikeluarkan sebagai kandidat agar target tidak bocor melalui nilai akademik sebelumnya. Fitur demografis sensitif juga dikeluarkan dari proses seleksi awal.

## Struktur Berkas

| Berkas | Fungsi |
|---|---|
| `Proses Awal-v.1.2.ipynb` | Notebook utama untuk diskretisasi, eksplorasi DAG, dan analisis CPT |
| `student-por.csv` | Dataset siswa mata pelajaran Bahasa Portugis |
| `student-mat.csv` | Dataset alternatif mata pelajaran Matematika |
| `student.txt` | Penjelasan atribut dataset |
| `train_mentah.csv` | Data latih sebelum diskretisasi |
| `test_mentah.csv` | Data uji sebelum diskretisasi |
| `train_diskret.csv` | Data latih fitur terpilih dalam bentuk diskret |
| `test_diskret.csv` | Data uji fitur terpilih dalam bentuk diskret |
| `tabel_diskretisasi.csv` | Aturan dan distribusi kategori node |
| `tabel_panah.csv` | Hasil penentuan panah DAG beserta justifikasi |
| `dag.png` | Visualisasi struktur DAG |

## Cara Menjalankan

### 1. Persiapan lingkungan

Gunakan Python 3 dengan paket berikut:

```bash
pip install numpy pandas matplotlib scipy scikit-learn jupyter
```

Pastikan `student-por.csv` berada satu folder dengan notebook atau script.

### 2. Menjalankan notebook

```bash
jupyter notebook "Proses Awal-v.1.2.ipynb"
```

Jalankan sel dari bagian atas ke bawah. Untuk mengubah atau mengeksplorasi struktur DAG, ubah pengaturan pada bagian awal notebook, lalu jalankan ulang mulai bagian penentuan panah hingga bagian penyimpanan keluaran.



## Output Analisis

Beberapa hasil penting yang dihasilkan proyek ini:

- Fitur `failures` memiliki hubungan paling kuat terhadap `G` pada data latih.
- Fitur `higher` dan `studytime` menjadi bagian dari struktur yang memengaruhi target.
- Struktur DAG akhir mencakup lima panah dengan lima node prediktor dan satu node target.
- Node `G` memiliki 12 kolom CPT dan 12 parameter bebas berdasarkan konfigurasi induknya saat ini.
- Terdapat kolom kombinasi pada CPT `G` dengan jumlah data kurang dari 5 sehingga perlu dipertimbangkan sebelum implementasi model final.

## Catatan

- `train_diskret.csv` dan `test_diskret.csv` merupakan keluaran untuk tahap pemodelan tim.
- Dataset tidak menyertakan data berpasangan dari dua mata pelajaran secara langsung dalam seluruh alur utama; notebook saat ini menggunakan `student-por.csv` secara default.
- Semua hasil pemilihan fitur dan penentuan struktur harus didasarkan pada data latih agar proses pengujian tetap bebas dari kebocoran data.
