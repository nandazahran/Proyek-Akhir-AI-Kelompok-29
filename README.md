# KOM1327 — Proyek Akhir Topik 6: Evaluasi Kendaraan (KNN & Decision Tree)

**Kelompok 29 — Ilmu Komputer, IPB University**  
Analisis komparatif **K-Nearest Neighbors (mandiri)** dan **Decision Tree** pada dataset **UCI Car Evaluation** (`1.728` baris, `6` fitur kategorikal, `4` kelas).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1al9uS6TjpA4wQBvTLfY1qsien2Y26neU?usp=sharing)

---

## Berkas
## PPT Laporan Akhir
[📄 Buka PPT Laporan Akhir (PDF)](./Kelompok%2029%20-%20PPT%20Laporan%20Akhir%20AI.pdf)

## Laporan Akhir
[📄 Buka Laporan Akhir (PDF)](./Kelompok%2029%20-%20Laporan%20Proyek%20Akhir%20Kecerdasan%20Buatan%20-%20Google%20Docs.pdf)

---

## Hasil Utama

Pembagian Stratified 80:20 (`SEED = 42`; `1.382` latih, `346` uji) dan seleksi hiperparameter pada **5-Fold Stratified CV** dengan metrik utama **macro-F1**:

| Tahap | KNN (`ScratchKNN`) | KNN CV F1 | KNN Test F1 | KNN Test Acc | Paritas / Ties | Decision Tree (`Gini`) | DT CV F1 | DT Test F1 | DT Test Acc | Daun | Beda KNN vs DT |
| --- | --- | ---: | ---: | ---: | :---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1. Baseline (`k=5`, `d=5`) | `ordinal k=5` | 0.8477 | 0.7551 | 0.9075 | 0.9740 / 297 | `ordinal d=5` | 0.6139 | 0.5807 | 0.8526 | 10 | 52 |
| 2. Proposal Sweep | `ordinal k=7` | 0.8596 | 0.8252 | 0.9509 | 0.9884 / 266 | `ordinal d=None` | **0.9573** | **0.9565** | **0.9769** | 73 | 20 |
| 3. Lit-Guided (VDM L2) | `vdm_l2 k=5` | 0.9180 | **0.9192** | 0.9653 | **1.0000 / 0** | `gini d=None` | **0.9573** | **0.9565** | **0.9769** | 73 | 17 |
| 4. Dist-W VDM & Pruning | `vdm_l2 1/d^2 k=7` | 0.9265 | 0.9102 | 0.9595 | **1.0000 / 0** | `alpha=0, ml=1` | **0.9573** | **0.9565** | **0.9769** | 73 | 13 |
| 5. **Model Utama (VDM-L1 + 1/d)** | **`vdm_l1 1/d k=9`** | **0.9343** | **0.9192** | **0.9682** | **1.0000 / 0** | **`ordinal d=None`** | **0.9573** | **0.9565** | **0.9769** | 73 | 12 |

- **Retensi 6 fitur:** produk Kartesian penuh (`1.728/1.728`, Cramér's V antar-X = `0.0000`). Membuang `doors` menurunkan CV Macro-F1 DT `-0.1288` dan KNN `-0.1033`.
- **Resampling:** tanpa resampling (`none`) unggul konsisten dibanding `ROS`, `class_weight="balanced"`, `SMOTEN`, dan `RUS`.
- **Interpretabilitas (`n = 346`):** SHAP & LIME (DT dan KNN) sepakat 100% ($\rho = 1.0000$: `safety > persons > buying > maint > lug_boot > doors`), sedangkan `DT Gini MDI` berbeda ($\rho = 0.7714$).
- **Pruning Pareto:** `ccp_alpha = 0.002` memangkas daun dari `70.4` menjadi `37.6` dengan CV Macro-F1 `0.9337 ± 0.0095`.

![Alur pemecahan masalah lintas 6 tahap eksperimen](data/grafik/critical_thinking_flow.svg)

![Matriks konfusi ternormalisasi pada data uji hold-out](data/grafik/confusion_matrices.svg)

---

## Struktur Repositori

- **`notebook/`:**
  - [`Proyek-Akhir-AI-Kelompok-29.ipynb`](notebook/Proyek-Akhir-AI-Kelompok-29.ipynb) — Notebook Colab lengkap (Bagian 0–8: audit, EDA + *feature-drop*, manual Gini/Entropy, CV sweeps + pruning, ablasi resampling, hold-out + Matriks Konfusi, & SHAP/LIME).
- **`data/`:**
  - `car.data` — Dataset mentah UCI Car Evaluation (`1.728` baris).
  - `grafik/` — 8 grafik dalam format `PNG` (300 DPI), `PDF`, dan `SVG`.
  - `angka/` — 11 tabel hasil (`.csv` & `.json`).
- **`src/`, `jalankan_eksperimen.py`, `tests/uji_model.py`:** kode modular Python (`uv`, Python 3.12).

---

## Cara Menjalankan

- **Google Colab:** buka [`Proyek-Akhir-AI-Kelompok-29.ipynb`](https://colab.research.google.com/drive/1al9uS6TjpA4wQBvTLfY1qsien2Y26neU?usp=sharing) lalu pilih **Runtime > Run all**.
- **Lokal (`uv`):**
  ```bash
  uv sync --locked
  uv run --locked python tests/uji_model.py
  PYTHONUNBUFFERED=1 uv run --locked python jalankan_eksperimen.py
  ```

---

## Dataset & Etika

Dataset: Bohanec, M. (1997). *Car Evaluation*, UCI ML Repository (<https://archive.ics.uci.edu/dataset/19/car+evaluation>). Dataset bersifat sintetis-hierarkis dari sistem pakar DEX; hasil evaluasi murni untuk pembelajaran akademik AI dan bukan rekomendasi pembelian atau penilaian keselamatan kendaraan nyata.

---

## Referensi

1. Bohanec, M. (1997). *Car Evaluation* [Dataset]. UCI Machine Learning Repository. <https://archive.ics.uci.edu/dataset/19/car+evaluation>
2. Bohanec, M., Žnidaršič, M., Rajkovič, V., Bratko, I., & Zupan, B. (2013). DEX Methodology: Three Decades of Qualitative Multi-Attribute Modeling. *Informatica*, 37(1), 49–54. <https://openalex.org/W1527015519>
3. Zupan, B., Bohanec, M., Demšar, J., & Bratko, I. (1999). Learning by discovering concept hierarchies. *Artificial Intelligence*, 109(1–2), 211–242. <https://doi.org/10.1016/s0004-3702(99)00008-9>
4. Wilson, D. R., & Martinez, T. R. (1997). Improved Heterogeneous Distance Functions. *Journal of Artificial Intelligence Research*, 6, 1–34. <https://doi.org/10.1613/jair.346>
5. Boriah, S., Chandola, V., & Kumar, V. (2008). Similarity Measures for Categorical Data: A Comparative Evaluation. *SIAM SDM*, 243–254. <https://doi.org/10.1137/1.9781611972788.22>
6. Prasath, V. B. S., et al. (2019). Effects of Distance Measure Choice on KNN Classifier Performance — A Review. *Big Data* (arXiv:1708.04321). <https://www.alphaxiv.org/pdf/1708.04321?page=34>
7. Chen, R.-C., Dewi, C., Huang, S.-W., & Caraka, R. E. (2020). Selecting critical features for data classification based on machine learning methods. *Journal of Big Data*, 7, 52. <https://doi.org/10.1186/s40537-020-00327-4>
8. Pargent, F., Pfisterer, F., Thomas, J., & Bischl, B. (2022). Regularized target encoding outperforms traditional methods in supervised machine learning with high cardinality features. *Computational Statistics*, 37, 2671–2692. <https://www.alphaxiv.org/pdf/2104.00629?page=6>
9. Zhu, W., Qiu, R., & Fu, Y. (2024). Comparative Study on the Performance of Categorical Variable Encoders in Classification and Regression Tasks. arXiv:2401.09682. <https://www.alphaxiv.org/pdf/2401.09682?page=7>
10. Mantovani, R. G., et al. (2024). Better trees: an empirical study on hyperparameter tuning of classification decision tree induction algorithms. *Data Mining and Knowledge Discovery*, 38(3), 1364–1416. <https://doi.org/10.1007/s10618-024-01002-5>
11. Ribeiro, M. T., Singh, S., & Guestrin, C. (2016). "Why Should I Trust You?": Explaining the Predictions of Any Classifier. *ACM SIGKDD*, 1135–1144. <https://arxiv.org/abs/1602.04938>
12. Lundberg, S. M., & Lee, S.-I. (2017). A Unified Approach to Interpreting Model Predictions. *NeurIPS*, 30. <https://arxiv.org/abs/1705.07874>

---

## Kontribusi Anggota Kelompok

| Anggota | NIM | Tugas Utama & Kontribusi | Bukti Pekerjaan |
| --- | --- | --- | --- |
| Muhammad Farhan Assafari | M0403241176 | Formulasi masalah, tinjauan metode, dan perancangan skenario eksperimen | Draf Bab I–II & rancangan eksperimen |
| Muh Arifaushan | M0403241075 | Audit/EDA dataset, preprocessing & representasi input, serta penyusunan Bab III & presentasi | Draf Bab III, tabel/penjelasan data & slide |
| Nanda Zahran Syafiq | M0403241098 | Implementasi KNN mandiri, pengujian variasi parameter, dan reproduksibilitas kode | Kode ScratchKNN & notebook eksperimen |
| Muhamad Raihan Pratama Putra Setyatmoko | M0403241064 | Evaluasi metrik, visualisasi hasil, analisis kesalahan/interpretabilitas, dan integrasi laporan | Grafik evaluasi, Bab IV–V & berkas laporan final |
