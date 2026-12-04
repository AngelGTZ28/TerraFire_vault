---
title: "Activity 10 - Explainable AI Workshop (Vault Synthesis)"
project: "TERRA-FIRE"
subject: "Data Science"
code: "LITD9A"
term: "Sep-Dec 2026"
institution: "Universidad Tecnológica El Retoño"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
date: "2026-11-25"
classification: "EXPLAINABLE AND READY"
tags:
  - data-science
  - explainable-ai
  - shap
  - lime
  - transparency
  - terra-fire
---

# 🔍 Activity 10: Explainable AI Workshop (`15 - Explainable AI Workshop`)

*Vinculado a:* [[00 - TERRA-FIRE Central Dashboard]] | *Continuación de:* [[Activity 9. Deep Learning Innovation Lab]] | *Siguiente fase:* [[Activity 5. Smart Solution Prototype]]

---

> [!abstract] Veredicto de Explicabilidad: `EXPLAINABLE AND READY`
> Bajo protocolo estricto de **cero reentrenamiento**, se auditó en solo lectura el modelo congelado **`MLPClassifier (64×32 ReLU, 12D)`** (`models/mlp_ann_model.pkl`, Holdout $\text{ROC-AUC} = 0.9049$, $\tau^* = 0.615$) mediante **KernelSHAP** ($K = 50$ `shap.kmeans`, $\phi_0 = 0.15341$, $N_{\text{SHAP}} = 300$, error máximo de aditividad $= 2.16 \times 10^{-15}$) y **LIME** (`LimeTabularExplainer`, $5,000$ perturbaciones, auditoría $N = 60$ + 4 casos críticos TP/TN/FP/FN).

---

## 1. Jerarquía Global SHAP y Convergencia Multi-Método
1. **Gating Antrópico-Topográfico ($62.74\%$ de atribución global):** `#1 dist_agri_m` (`22.15%`, $\rho = -0.960$), `#2 dist_roads_m` (`19.02%`, compensador colineal bajo $\text{VIF} > 40$), `#3 elevation_m` (`13.12%`, $\rho = -0.524$), `#4 slope_deg` (`8.44%`).
2. **Dinámica Hidrometeorológica ($37.26\%$):** `#5 soil_moist_mean` (**#1 predictor meteorológico dinámico**, `7.73%`, $\rho = -0.753$), `#6 days_since_rain` (`7.03%`), `#7 vpd_72h_max_kpa` (`4.41%`), `#8 ndmi` (`4.24%`), `#9 vpd_max_kpa` (`4.18%`, $\rho = +0.529$), `#10 rh_2m_min_pct` (`3.85%`, $\rho = -0.567$), `#11 temp_2m_max_c` (`3.71%`), `#12 precip_72h_sum_mm` (`2.10%`).
3. **Consistencia Robusta:** **SHAP vs. LIME Spearman $\rho = 0.9091$ ($p = 4.19 \times 10^{-5}$)**, Kendall $\tau = 0.7576$; SHAP vs. Permutation Importance $\rho = 0.9091$; MLP vs. `DeepWildfireDNN` $\rho = 0.7552$ ($p = 0.0045$). En el subespacio ortogonal 3D PCA ($\text{VIF} = 1.00$), la inversión colineal desaparece por completo (`PC1` $+0.958$, `PC2` $-0.919$, `PC3` $-0.818$).

## 2. Auditoría de 4 Casos Locales & 2 Salvaguardas de Gobernanza
- **Caso 1 (TP — `AGS_V14 @ 2023-06-03`, C2, $\hat{p}=0.9675$):** Ola de calor en Cuadrante IV (`dist_agri = 350 m`, `VPD = 3.39 kPa`, `RH = 10%`).
- **Caso 2 (TN — `AGS_V16 @ 2024-10-28`, C1 Sierra Fría, $\hat{p} \approx 0.000$):** Santuario de pino a `2,850 m` y `4,800 m` de parcelas agrícolas (`5/5` coincidencia SHAP–LIME, $\rho = 0.893$).
- **Caso 3 (FP Crítico — `AGS_V19 @ 2023-06-20`, C2, $\hat{p}=0.9846$):** Demostró que el falso positivo correspondía a **inflamabilidad extrema real sin chispa** ($34.3^\circ\text{C}$, `9%` RH, `3.87 kPa` VPD).
- **Caso 4 (FN Crítico — `AGS_V14 @ 2023-01-01`, C0, $\hat{p}=0.4152 < 0.615$):** Biomasa invernal seca (`NDMI = -0.062`) con VPD frío (`1.07 kPa`).
- **Salvaguardas Institucionalizadas en Producción:**
  1. **Salvaguarda #1 (Efecto Espacial Agrupado):** Sumar $\phi_{\text{dist\_agri}} + \phi_{\text{dist\_roads}}$ en tarjetas operativas para eliminar confusión colineal.
  2. **Salvaguarda #2 (Alerta Invernal de Clúster 0):** Escalar automáticamente a `STAGE 1: YELLOW WATCH` si `Cluster == 0`, `NDMI < 0` y $\hat{p}_{\text{MLP}} \ge 0.35$ (rescatando `13` igniciones en el holdout de auditoría de gobernanza).

## 3. Entregables y Figuras Asociadas (`TERRA-FIRE/Work/`)
- **Reporte Oficial & Word OMML:** `TERRA-FIRE/Work/Activity 10. Explainable AI Workshop.md` & `.docx`
- **Código, Notebook y Resumen:** `Work/explainable_ai_workshop.py`, `Work/explainable_ai_workshop.ipynb`, `models/activity10_xai_summary.json`
- **Figuras 300 DPI:** `fig41`–`fig44` (`Work/figures/` y `reports/figures/`)
