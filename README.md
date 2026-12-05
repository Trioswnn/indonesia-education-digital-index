# Indonesia Education & Digital Index (IKPD)

Repository ini berisi kumpulan dataset mentah (raw), dataset hasil pemrosesan (*cleaned/processed*), serta *Jupyter notebooks* untuk analisis ketimpangan pendidikan dan kesiapan digital lintas **38 provinsi di Indonesia (2015–2025)**.

## Struktur Direktori

```text
.
├── dataset/          # Dataset mentah (raw .xlsx/.csv) dan intermediate per indikator
├── dataset_clean/    # Dataset bersih siap analisis & visualisasi (.csv, .geojson, .json)
└── notebooks/        # Notebook ekstraksi, pembersihan, indexing, dan pemodelan
```

### 1. `dataset/` (Raw & Intermediate)
Berisi data sumber per indikator (pendidikan, internet sekolah, kepemilikan komputer, keterampilan TIK, IPM, kemiskinan, ketenagakerjaan, PDRB, kesehatan/anak, APBD) serta folder `pendidikan_clean/`.

### 2. `dataset_clean/` (Processed)
- `dashboard_provinsi_tahunan.csv` — Panel data 38 provinsi (2015–2025) beserta skor IKPD dan klaster.
- `cluster_profiling.csv` — Profil 3 klaster provinsi beserta ringkasan indikator utama.
- `regression_model_coefficients.csv` — Hasil estimasi regresi OLS & Fixed Effects.
- `dumbbell_kota_desa.csv` — Perbandingan indikator wilayah perkotaan vs perdesaan.
- `funnel_partisipasi_jenjang.csv` — Data partisipasi pendidikan lintas jenjang (SD, SMP, SMA, PT).
- `heatmap_jenjang_pendidikan.csv` — Matriks indikator menurut jenjang pendidikan.
- `koordinat_spasial_38_provinsi.csv` — Koordinat pusat 38 provinsi.
- `indonesia_38_provinsi_polygons.geojson` & `indonesia_38_provinsi_topojson.json` — Peta batas 38 provinsi (*static basemap asset* yang diadaptasi dari [`denyherianto/indonesia-geojson-topojson-maps-with-38-provinces`](https://github.com/denyherianto/indonesia-geojson-topojson-maps-with-38-provinces) dengan penyesuaian atribut `Provinsi` untuk kebutuhan *join* visualisasi).

### 3. `notebooks/`
Seluruh notebook telah dieksekusi dan menyimpan output cell masing-masing:
1. `01_data_extraction_and_cleaning.ipynb`
2. `generate_dashboard_provinsi_tahunan.ipynb`
3. `generate_funnel_partisipasi_jenjang.ipynb`
4. `generate_dumbbell_kota_desa.ipynb`
5. `generate_cluster_profiling.ipynb`
6. `generate_heatmap_jenjang_pendidikan.ipynb`
7. `generate_koordinat_dan_spasial_38_provinsi.ipynb`
8. `generate_regression_model_coefficients.ipynb`
9. `02_feature_engineering_and_indexing.ipynb`
10. `03_machine_learning_and_econometric_modeling.ipynb`

## Kebutuhan Environment

```bash
pip install pandas numpy scipy scikit-learn openpyxl jupyter
```
