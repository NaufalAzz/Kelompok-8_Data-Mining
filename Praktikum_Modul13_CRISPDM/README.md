# Sistem Peringatan Dini Kelulusan Siswa (CRISP-DM)

Praktikum **Data Mining — Pertemuan 13: Implementasi Kasus Nyata End-to-End**. Memprediksi siswa yang berisiko tidak lulus matematika dengan enam fase CRISP-DM, dari memahami masalah sampai model siap dipakai.

**Kelompok 8**

| Nama | NIM |
| --- | --- |
| Ahmad Naufal Azzuhdi | 24343029 |
| Dealexa Fatika Dzikra | 24343031 |

Program Studi Informatika, Departemen Teknik Elektronika, Fakultas Teknik, Universitas Negeri Padang, 2026.

---

## Studi kasus

Guru BK ingin tahu **sedini mungkin** siswa yang berisiko tidak lulus (nilai akhir G3 < 10) agar bisa didampingi. Data: *Student Performance* (395 siswa, 33 atribut; Cortez & Silva, 2008).

Model dibandingkan pada tiga waktu pemakaian:

| Skenario | Kapan dipakai | Atribut |
| --- | --- | --- |
| A | Awal tahun | 29 atribut latar belakang (tanpa nilai) |
| B | Setelah periode 1 | A + G1 |
| C | Setelah periode 2 | A + G1 + G2 |

Kriteria berhasil: **recall ≥ 0,70** dan **precision ≥ 0,50** untuk kelas "tidak lulus".

## Isi folder

```
Praktikum_Modul13_CRISPDM/
├── README.md
└── Praktikum_EndToEnd_CRISP-DM.ipynb   # notebook lengkap beserta output
```

Dataset tidak perlu diunduh manual karena notebook memuatnya langsung dari internet (file `student-mat.csv`). File model `model_peringatan_dini_B.joblib` dibuat otomatis saat sel Deployment dijalankan.

## Cara menjalankan

1. Pasang pustaka:

   ```bash
   pip install pandas numpy matplotlib scikit-learn joblib jupyter
   ```

2. Buka dan jalankan notebook (pastikan terhubung internet):

   ```bash
   jupyter notebook Praktikum_EndToEnd_CRISP-DM.ipynb
   ```

Memakai model yang dihasilkan setelah notebook dijalankan:

```python
import joblib
model = joblib.load('model_peringatan_dini_B.joblib')
model.predict_proba(data_siswa)[:, 1]   # peluang tidak lulus
```

`data_siswa` harus berisi 30 kolom skenario B (atribut latar belakang + `G1`, tanpa `absences`).

## Hasil utama

Hasil pada data uji (99 siswa, 33 di antaranya tidak lulus), Decision Tree kedalaman 3:

| Skenario | Recall | Precision | Memenuhi kriteria? |
| --- | --- | --- | --- |
| A | 0,485 | 0,552 | Tidak (recall kurang) |
| B | 0,970 | 0,667 | Ya |
| C | 0,939 | 0,795 | Ya |

Temuan penting:

- **Makin lambat prediksi, makin akurat, tetapi makin sedikit waktu menolong.** Nilai G1 mengubah recall dari 0,49 menjadi 0,97.
- **`absences` dikeluarkan.** Terkumpul sepanjang tahun, dan ke-38 siswa bernilai 0 semuanya tercatat 0 absen sehingga model belajar pola palsu "tidak pernah absen → tidak lulus".
- **Skenario A tidak mencapai kriteria** walau sudah diubah kedalaman pohon, threshold, dan seleksi atributnya. Recall tinggi hanya didapat dengan precision sekitar 0,3 (dua dari tiga siswa yang ditandai sebenarnya baik-baik saja).
- **Atribut sensitif tidak diperlukan.** Tanpa `sex`, `address`, `Pstatus`, `Medu`, `Fedu`, `Mjob`, `Fjob`, recall skenario B tetap 0,970 dan precision hanya turun dari 0,667 ke 0,653.

## Rekomendasi pemakaian

1. Pakai dua tahap: skenario A sebagai penapisan kasar di awal tahun, skenario B sebagai alat utama setelah nilai periode 1 keluar.
2. Hasil model hanya untuk **menawarkan pendampingan**, bukan sanksi atau penempatan kelas.
3. Latih ulang dengan data sekolah setempat sebelum dipakai di tempat lain.

## Keterbatasan

- Data hanya 395 siswa dari dua sekolah di Portugal, dan data uji berisi 33 siswa tidak lulus, sehingga selisih kecil belum bisa disimpulkan.
- Korelasi bukan sebab-akibat: atribut seperti `schoolsup` mencerminkan siswa yang sudah dikenali kesulitan, bukan penyebab kegagalan.

## Referensi

- Chapman, P., dkk. (2000). *CRISP-DM 1.0: Step-by-step data mining guide*.
- Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T
- Cortez, P., & Silva, A. (2008). Using data mining to predict secondary school student performance. *FUBUTEC*.
- Pedregosa, F., dkk. (2011). Scikit-learn: Machine learning in Python. *JMLR, 12*, 2825–2830.
