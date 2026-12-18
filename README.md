# Reproducibility Artifacts — Phishing URL Detection with Domain-Based Splitting

Repositori ini berisi skrip/notebook eksperimen, pembagian lipatan (*fold assignments*), manifes split, log lingkungan, dan berkas hasil evaluasi untuk revisi naskah **Jurnal Transformatika** (Submission ID: `16396`) pada deteksi URL phishing menggunakan dataset **URL-Phish v2** (`115,231` baris setelah deduplikasi *URL*, `22` fitur numerik, pengelompokan domain `dom`, label biner `label`)[cite: 6, 7, 12, 13, 15].

## Protokol Evaluasi
- **Pembagian data:** `StratifiedGroupKFold` (`5` lipatan) berbasis kelompok domain (`dom`) pada `3` *seed* (`42`, `7`, `2024`) = **15 unit evaluasi** (`seed × fold`)[cite: 6, 7, 9, 12].
- **Varian yang diuji:** `Baseline` (`RandomForestClassifier`, `300` estimator), `Baseline + class_weight="balanced"`, `Baseline + threshold` (ambang batas dipilih hanya pada data validasi internal dari data latih untuk menyamai *recall* tiap *resampler* dan *max F1*), serta teknik *resampling* (`SMOTE`, `Borderline-SMOTE`, `SVM-SMOTE`, `SMOTE-ENN`) yang diterapkan hanya pada data latih setelah standardisasi[cite: 6, 7, 9].
- **Analisis tambahan:** Uji statistik berpasangan terhadap `Baseline` (*Wilcoxon signed-rank*, *corrected resampled t-test* Nadeau & Bengio, CI 95%, dan koreksi Holm), uji ablasi fitur (`is_https`, `dom_len`, dan keduanya), serta evaluasi *subset proxy* sumber data (tanpa *benign* ber-TLD institusional dan tanpa `10` domain dominan)[cite: 6, 10, 11, 12].

## Berkas di Repositori
- `eksperimen_transformatika.ipynb`: alur eksperimen lengkap di Google Colab (`BAGIAN 0`–`BAGIAN 6`)[cite: 6, 13].
- `splits_manifest.json` & `environment.txt`: metadata split, *fingerprint* SHA-256 daftar *URL* terurut, dan versi pustaka (`Python 3.13.18`, `numpy 2.4.6`, `pandas 2.2.3`, `scipy 1.16.3`, `scikit-learn 1.6.1`, `imbalanced-learn 0.14.2`)[cite: 7, 12, 15].
- `fold_assignments_seed42.csv`, `fold_assignments_seed7.csv`, `fold_assignments_seed2024.csv`: pemetaan `test_fold` (`0`–`4`) per baris/URL untuk tiap *seed*[cite: 6, 12, 16].
- `summary_mean_sd.csv`: ringkasan metrik dan *confusion matrix* (`mean ± SD` lintas 15 unit)[cite: 9, 16].
- `paired_tests_vs_baseline.csv`: hasil uji statistik berpasangan dan interval kepercayaan 95% terhadap `Baseline`[cite: 10, 16].
- `subset_summary.csv` & `subset_results_long.csv`: ringkasan dan hasil lengkap evaluasi *subset proxy* sumber data[cite: 11, 12, 16].
- *(Opsional / menyusul)*: berkas hasil ablasi (`ablation_summary.csv` / `ablation_results_long.csv`) apabila diperlukan terpisah dari ringkasan pada naskah[cite: 11, 12].
