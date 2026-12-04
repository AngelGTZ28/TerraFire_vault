---
title: "Activity 5 - Responsible AI Governance Challenge (Vault Synthesis)"
project: "TERRA-FIRE"
subject: "Disruptive Technologies"
code: "LITD9A"
term: "Sep-Dec 2026"
institution: "Universidad Tecnológica El Retoño"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
date: "2026-12-02"
readiness_classification: "CONDITIONALLY READY"
weighted_governance_score: "85.10%"
tags:
  - disruptive-technologies
  - responsible-ai
  - ai-governance
  - algorithmic-fairness
  - nist-ai-rmf
  - iso-23894
  - iso-27001
  - nom-015
  - terra-fire
---

# ⚖️ Activity 5: Responsible AI Governance Challenge (`18 - Responsible AI Governance Challenge`)

*Vinculado a:* [[00 - TERRA-FIRE Central Dashboard]] | *Continuación de:* [[Activity 6. Pilot Validation Challenge]] y [[08 - Responsible AI Governance & NOM-015 Compliance]]

---

> [!abstract] Veredicto de Despliegue Responsable: `CONDITIONALLY READY` ($G_{\text{score}} = 85.10\%$)
> Sin reentrenar modelos ni rediseñar el prototipo TRL 6 validado, esta fase evaluó integralmente ética, cumplimiento regulatorio, equidad algorítmica, gobernanza Human-in-the-Loop (HITL), ciberseguridad, sostenibilidad operativa e inclusión rural. Con **Ética (`88.0%`)**, **Gobernanza (`87.5%`)**, **Cumplimiento (`86.0%`)** y **Transparencia (`93.5%`)** por encima del umbral del `80%`, pero **Seguridad (`72.0%`)** pendiente de endurecimiento productivo, TERRA-FIRE se clasifica formalmente como **`CONDITIONALLY READY`** (proyectado a **`94.30%`** post-condiciones).

---

## 1. Hallazgos Cuantitativos de Auditoría (`src/governance_audit_runner.py`)
1. **Equidad por Régimen Ecológico (Holdout $N_{\text{test}} = 3,655$, $175$ incendios):**
   - **C2 (Ola de Calor):** Recall Dos Niveles **`83.33%`**, FPR `34.81%`, Brier SVC `0.0707`.
   - **C0 (Valle Biomasa Curada):** Recall Dos Niveles **`80.30%`** (+34.85 pp sobre MLP solo gracias a **13 rescates de la Salvaguarda Invernal C0**), FPR `23.75%`.
   - **C1 (Santuario Sierra Fría):** Recall MLP **`66.67%`** ($4/6$), FPR ultra-bajo **`0.95%`**, Brier `0.0092–0.0105`.
   - **C3 (Valle Monzón):** Recall Dos Niveles `52.00%`, FPR `12.05%`.
   - **Disparidades Medidas:** EOD de valles (C0, C2, C3) $= 31.33\text{ pp}$ (Dos Niveles) vs. $36.10\text{ pp}$ (MLP solo); $\Delta\text{FPR}$ total $= 33.86\text{ pp}$ (Dos Niveles) / $10.26\text{ pp}$ (MLP).
2. **Muestreo Espacial & Deriva Interanual (PSI 2023 $\to$ 2024):**
   - 25 nodos cubren `5,616 km²` (`224.6 km²/nodo`); **Top-3 nodos de valle (`AGS_V19`, `AGS_V09`, `AGS_V14`) concentran el `58.45%` de los 876 incendios** (Gini espacial $= 0.7005$; `5/25` nodos con `0` incendios).
   - **PSI 2023$\to$2024:** Deriva significativa ($\text{PSI} \ge 0.25$) en `soil_moist_mean` (**`0.498`**), `vpd_72h_max_kpa` (**`0.377`**) y `days_since_rain` (**`0.294`**), mientras la probabilidad MLP mantiene $\text{PSI} = 0.0252$ (`Estable`).
3. **Registro de Riesgos ISO/IEC 23894 (`R01`–`R10`):** Severidad media reducida de **$17.30 \to 3.40$ (`-80.3%`)** tras aplicar las 10 salvaguardas técnicas, éticas y organizacionales.
4. **Manifiesto Criptográfico SHA-256:** Se computaron los digests SHA-256 de los 6 modelos congelados y la matriz Parquet (`models/activity5_governance_summary.json`) como línea base anti-manipulación.

## 2. Las 4 Condiciones Previas al Despliegue Estatal
- **C1 (Ciberseguridad ISO 27001):** Proxy inverso **TLS 1.3**, autenticación **OAuth2/JWT RBAC** (`Dispatcher`, `Brigade`, `Auditor`, `Anonymous_Rural`) y gestión segura de secretos en PostgreSQL/Compose.
- **C2 (Integridad de Modelos):** Verificación automática **SHA-256** al arranque del contenedor y migración de `.pkl` a **ONNX / `skops`**.
- **C3 (Monitoreo PSI & Kill-Switch):** Demonio mensual automatizado de deriva PSI/Brier, recalibración multi-anual (2015–2025) y **Kill-Switch** validado con retorno a reglas **CONAFOR SPPIF + VPD Tetens**.
- **C4 (Inclusión Rural):** Teselas **MBTiles/PWA offline** para Sierra Fría (`P05`) + **Modo Productor Rural** anónimo y alertas **WhatsApp/SMS NOM-015** (`P09`–`P12`).

## 3. Entregables, Gobernanza y Figuras (`TERRA-FIRE/`)
- **Suite Oficial `governance/` y `references/`:** `governance/ethics_assessment.md`, `compliance_assessment.md`, `risk_register.md`, `governance_framework.md`, `responsible_ai_report.md`, `references/governance_standards_bibliography.md`.
- **Entregables Académicos en `Work/`:** `Work/Activity 5. Responsible AI Governance Challenge.md` & `.docx` (ecuaciones nativas OMML), `Work/Activity 5. Code and Governance Explanation.md`, `Work/governance_audit_runner.py`, `Work/activity5_governance_summary.json`.
- **Figuras 300 DPI:** `fig53_governance_framework_architecture.png`, `fig54_algorithmic_fairness_and_bias_audit.png`, `fig55_risk_register_heatmap_and_mitigation.png`, `fig56_responsible_ai_readiness_scorecard.png`.
