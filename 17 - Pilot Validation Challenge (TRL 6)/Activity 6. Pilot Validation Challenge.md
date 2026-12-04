---
title: "Activity 6 - Pilot Validation Challenge TRL 6 (Vault Synthesis)"
project: "TERRA-FIRE"
subject: "Integrative Project III"
code: "LITD9A"
term: "Sep-Dec 2026"
institution: "Universidad Tecnológica El Retoño"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
date: "2026-12-02"
trl_level: "TRL 6 Demonstrated -> CONDITIONALLY READY (89.33%)"
tags:
  - integrative-project-iii
  - pilot-validation
  - trl-6
  - sus
  - tam
  - hci-usability
  - terra-fire
---

# 🧪 Activity 6: Pilot Validation Challenge — TRL 6 (`17 - Pilot Validation Challenge (TRL 6)`)

*Vinculado a:* [[00 - TERRA-FIRE Central Dashboard]] | *Continuación de:* [[Activity 5. Smart Solution Prototype]] | *Siguiente fase:* [[Activity 5. Responsible AI Governance Challenge]]

---

> [!abstract] Veredicto TRL 6: `CONDITIONALLY READY` (Índice Ponderado TRL 6: `89.33%` $\ge 85.0\%$)
> El prototipo de 5 contenedores con el **Mapa de Calor Táctico de Aguascalientes** fue validado operativamente sobre los **25 nodos de monitoreo (`AGS_VOX_01`–`25`)** y **5 flujos de trabajo representativos (`T1`–`T5`)** junto con una evaluación psicométrica **SUS / TAM** de **$N = 12$ actores de campo** en Aguascalientes.

---

## 1. Telemetría Operativa Verificada (`79` Transacciones API Reales)
- **Confiabilidad y Latencia:** **`100.0%` HTTP 200** (`79/79` transacciones ACID en PostgreSQL 16), latencia interactiva media **$L_{\text{pilot}} = 30.70\text{ ms}$** ($95\%\text{ CI}: [19.32, 42.08]\text{ ms}$), interpolación IDW de 509 puntos en **`2.52–3.56 ms`**, error máximo de aditividad SHAP **`2.22e-16`**.
- **Validación Física y Control Negativo:** En T3 (Ola de Calor Primaveral), `8` valles escalan a `STAGE 2 RED DISPATCH` mientras los `6` nodos de Sierra Fría permanecen seguros ($\hat{p} \le 0.04\%$); en el control negativo de Monzón (`25/25` nodos en `STAGE 0`, `0%` falsas alarmas); y en T4 se confirma el rescate de la Salvaguarda Clúster 0 y se detecta una divergencia epistémica sintética MLP–SVC en `AGS_VOX_06`.

## 2. Usabilidad (SUS), Aceptación (TAM) y Brechas de Adopción ($N = 12$)

| Cohorte de Usuarios ($n = 4$ c/u) | TCR (%) | Tiempo Medio (s) | SUS (0–100) | Claridad XAI (1–5) | Intención de Adopción (1–5) | Preferencia Mapa Táctico |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Despachadores CONAFOR / PC (`P01`–`P04`)** | 100.0% | 37.8 s | **90.63** | 4.63 | 4.65 | 75.0% |
| **Líderes de Brigada Comunitaria (`P05`–`P08`)** | 95.0% | 52.9 s | **80.63** | 4.45 | 4.45 | 100.0% |
| **Productores Rurales / Ejidatarios (`P09`–`P12`)** | 85.0% | 71.3 s | **70.00** | 4.23 | 3.98 | 100.0% |
| **Global ($N = 12$, $\alpha_{\text{SUS}} = 0.9068$)** | **93.33%** | **54.0 s** | **80.42 ± 10.05** | **4.43 / 5.0** | **4.36 / 5.0** | **91.7% (11/12)** |

- **Hallazgos Cualitativos Clave (`pilot/user_feedback.csv`):** Caída de teselas CartoDB en cañones sin señal de Sierra Fría (`P05`), necesidad de botón directo de historial (`T5`: `75%` TCR), demanda de JWT/RBAC (`P01`), necesidad de alertas ligeras WhatsApp/SMS y Modo Productor Rural (`P09`–`P11`), y temor a multas punitivas por registros digitales de quema (`P12`).

## 3. Entregables y Figuras Asociadas (`TERRA-FIRE/Work/` & `pilot/`)
- **Suite Oficial `pilot/`:** `pilot/pilot_plan.md`, `pilot/user_feedback.csv`, `pilot/pilot_results.md`, `pilot/adoption_analysis.md`
- **Reporte Oficial & Word OMML:** `TERRA-FIRE/Work/Activity 6. Pilot Validation Challenge.md` & `.docx` (`261` ecuaciones `<m:oMath>`)
- **Runner y Resumen:** `Work/pilot_validation_runner.py`, `models/activity6_pilot_summary.json`
- **Figuras 300 DPI:** `fig49`–`fig52` (`Work/figures/` y `reports/figures/`)
