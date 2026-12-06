# Interpretasi Hasil dan Penyajian Solusi Berbasis Data (Sistem Peringatan Dini Kelulusan)

Praktikum **Data Mining — Pertemuan 14: Interpretasi Hasil dan Penyajian Solusi Berbasis Data untuk Pengambilan Keputusan** (Sub-CPMK5). Melanjutkan studi kasus Pertemuan 13: hasil model peringatan dini siswa berisiko tidak lulus matematika disajikan agar guru BK dan kepala sekolah dapat mengambil keputusan.

**Kelompok 8**

| Nama | NIM |
| --- | --- |
| Dealexa Fatika Dzikra | 24343031 |
| Ahmad Naufal Azzuhdi | 24343029 |

Program Studi Informatika, Departemen Teknik Elektronika, Fakultas Teknik, Universitas Negeri Padang, 2026.

---

## Isi folder

```
Praktikum_Modul14_Interpretasi/
├── README.md
├── Praktikum_Interpretasi_Penyajian.ipynb   # notebook lengkap beserta output
├── Ringkasan_Eksekutif_Kelompok8.docx       # Tugas 4: ringkasan eksekutif satu halaman
└── gambar/
    ├── grafik_sebelum.png                   # Tugas 3: grafik draf yang melanggar prinsip 3.6
    ├── grafik_sesudah.png                   # Tugas 3: versi setelah perbaikan
    └── grafik_keputusan.png                 # Tugas 3: tingkat risiko + kurva gain
```

Dataset tidak perlu diunduh manual karena notebook memuatnya langsung dari internet (`student-mat.csv`). Jika tidak ada internet, taruh `student-mat.csv` satu folder dengan notebook.

## Cara menjalankan

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook Praktikum_Interpretasi_Penyajian.ipynb
```

Pilih *Run All*. Grafik tersimpan otomatis ke folder `gambar/`.

## Isi notebook

| Bagian | Isi |
| --- | --- |
| Replikasi 4.1–4.6 | Model ulang skenario B, frekuensi alami, bootstrap, tingkat risiko, kurva gain, penjelasan satu prediksi |
| Tugas 1 | Kalimat frekuensi alami untuk skenario A, B, C (enam kalimat per skenario) |
| Tugas 2 | Interval kepercayaan bootstrap 95% untuk recall dan precision, serta pembahasan kecukupan data uji |
| Tugas 3 | Grafik sebelum dan sesudah perbaikan, serta grafik keputusan (tingkat risiko dan kurva gain) |
| Tugas 4 | Pemeriksaan angka dan ringkasan eksekutif satu halaman |
| Tugas 5 | Daftar periksa dan lembar masukan telaah sejawat (diisi setelah bertukar dengan kelompok lain) |

## Hasil utama (skenario B, 99 siswa uji, 33 tidak lulus)

- **Frekuensi alami:** dari 33 siswa yang tidak lulus, **32 terjangkau** dan 1 terlewat; dari 48 siswa yang ditandai, **16 ternyata lulus** (sekitar 3 dari 10).
- **Ketidakpastian (CI 95%):** recall 0,970 (0,897–1,000); precision 0,667 (0,529–0,804).
- **Tingkat risiko:** Tinggi 23 dari 28 (82%), Sedang 9 dari 20 (45%), Rendah 1 dari 51 (2%). Skor model bukan peluang karena `class_weight='balanced'`.
- **Kapasitas:** 28 siswa tingkat Tinggi menjangkau 23 dari 33 (70%); ditambah tingkat Sedang (48 siswa) menjangkau 32 dari 33 (97%).

## Catatan

- Grafik "sebelum" pada Tugas 3 dibuat ulang sebagai contoh draf yang melanggar prinsip 3.6 (sumbu dipotong, tanpa pembanding, judul tanpa temuan). Ganti dengan grafik dari draf laporan akhir kelompok bila ada.
- Tugas 5 memerlukan ringkasan eksekutif kelompok lain, sehingga lembar masukannya dikosongkan untuk diisi.
- Seluruh angka dihitung ulang dari kode (`random_state=42`) dan sama dengan hasil Pertemuan 13.

## Referensi

- Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T
- Cortez, P., & Silva, A. (2008). Using data mining to predict secondary school student performance. *FUBUTEC*.
- Efron, B., & Tibshirani, R. J. (1993). *An introduction to the bootstrap*. Chapman & Hall.
- Gigerenzer, G., & Hoffrage, U. (1995). How to improve Bayesian reasoning without instruction: Frequency formats. *Psychological Review, 102*(4), 684–704.
- Pedregosa, F., dkk. (2011). Scikit-learn: Machine learning in Python. *JMLR, 12*, 2825–2830.
