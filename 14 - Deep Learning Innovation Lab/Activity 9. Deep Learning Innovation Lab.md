---
title: "Activity 9 - Deep Learning Innovation Lab (Vault Synthesis)"
project: "TERRA-FIRE"
subject: "Data Science"
code: "LITD9A"
term: "Sep-Dec 2026"
institution: "Universidad Tecnológica El Retoño"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
date: "2026-11-22"
classification: "DEEP LEARNING RECOMMENDED"
tags:
  - data-science
  - deep-learning
  - pytorch
  - 1d-cnn
  - dnn
  - terra-fire
---

# 🧠 Activity 9: Deep Learning Innovation Lab (`14 - Deep Learning Innovation Lab`)

*Vinculado a:* [[00 - TERRA-FIRE Central Dashboard]] | *Continuación de:* [[Activity 7. Machine Learning Challenge]] y [[Activity 8. Intelligent Segmentation Lab]] | *Siguiente fase:* [[Activity 10. Explainable AI Workshop]]

---

> [!abstract] Veredicto de Innovación: `DEEP LEARNING RECOMMENDED`
> Preservando estrictamente la partición estratificada 80/20 libre de fugas de la Actividad 7 ($14,620$ entrenamiento $\to 12,427$ train interno + $2,193$ validación; $3,655$ prueba holdout intacta con $175$ incendios, `random_state = 42`, `PyTorch 2.15.0+cpu`), el laboratorio diseñó y evaluó dos arquitecturas neuronales profundas entrenadas con **Focal-Weighted BCE Loss** (`pos_weight = 5.0`, $\gamma = 1.0$) + **AdamW** + **CosineAnnealingLR**.

---

## 1. Comparativa de Resultados en Holdout ($N_{\text{test}} = 3,655$)

| Modelo | Arquitectura / Espacio | Parámetros (Tamaño) | ROC-AUC | PR-AUC (Lift) | F1 ($\tau=0.50$ / $\tau^*$) | Recall Operativo | Inferencia CPU |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baseline Act. 7 (MLP)** | `MLPClassifier (64×32, 12D)` | 2,945 (`147.2 KB`) | 0.9049 | 0.2839 ($5.93\times$) | 0.3974 ($\tau^*=0.615$) | 52.00% (59.43% @ 0.50) | `3.00 ms` |
| **DL-1 (`DeepWildfireDNN`)** | 4-Layer Residual MLP (`12→128→64→32→16→1`) | 23,265 (`200.9 KB`) | 0.8871 | 0.2666 ($5.57\times$) | 0.3502 ($\tau=0.50$) | 55.43% | `8.88 ms` |
| **DL-2 (`TemporalWildfire1DCNN`)** | **Causal 7-Day × 12D 1D-CNN** | **21,793 (`97.1 KB`)** | **0.9296** | **0.3495 ($7.30\times$)** | **0.4324 ($\tau=0.50$)** | **77.71% (82.29% @ $\tau_{\text{sens}}$)** | **`16.17 ms`** |

## 2. Hallazgos Científicos Clave
1. **El Sesgo Inductivo Temporal Supera a la Profundidad Estática:** Confirmando a Grinsztajn et al. (2022), apilar más capas densas sobre instantáneas diarias (`DL-1`) no supera al MLP compacto de la Actividad 7 (`0.8871` vs `0.9049`), pero capturar la secuencia causal de 7 días de desecación acumulada mediante convoluciones temporales (`DL-2`) logra un salto decisivo: **+2.47 pts en ROC-AUC (`0.9296`), +23.1% relativo en PR-AUC (`0.3495`), y -53.6% en Falsos Negativos (`136/175` incendios capturados)**.
2. **Despliegue Edge Sostenible:** El checkpoint `models/temporal_1d_cnn_model.pt` pesa solo **`97.1 KB`** y corre en **`4.42 µs/muestra`** en CPU sin requerir GPU.
3. **Auditoría Cronológica Auxiliar (`cutoff = 2024-08-07`):** `DL-1` alcanza `ROC-AUC = 0.8600` y `DL-2` `0.8459`, evidenciando que expandir el histórico a 2015–2025 fortalecerá la generalización interanual rumbo a TRL 7.

## 3. Entregables y Figuras Asociadas (`TERRA-FIRE/Work/`)
- **Reporte Oficial Markdown y Word Nativo OMML:** `TERRA-FIRE/Work/Activity 9. Deep Learning Innovation Lab.md` & `.docx` (518 ecuaciones `<m:oMath>`)
- **Guía en Español & Código:** `TERRA-FIRE/Work/Activity 9. Code and Architecture Explanation.md`, `deep_learning_innovation_lab.py`, `deep_learning_innovation_lab.ipynb`
- **Modelos y Métricas:** `models/deep_dnn_model.pt`, `models/temporal_1d_cnn_model.pt`, `models/activity9_dl_metrics_summary.json`
- **Figuras 300 DPI:** `fig38`–`fig40` (`Work/figures/` y `reports/figures/`)
