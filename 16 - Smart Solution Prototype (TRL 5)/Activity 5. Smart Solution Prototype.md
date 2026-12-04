---
title: "Activity 5 - Smart Solution Prototype TRL 5 (Vault Synthesis)"
project: "TERRA-FIRE"
subject: "Integrative Project III"
code: "LITD9A"
term: "Sep-Dec 2026"
institution: "Universidad Tecnológica El Retoño"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
date: "2026-11-27"
trl_level: "TRL 5 Validated -> READY FOR TRL 6 PILOT (93.5%)"
tags:
  - integrative-project-iii
  - smart-solution-prototype
  - trl-5
  - docker-compose
  - microservices
  - pydeck-heatmap
  - terra-fire
---

# 🚀 Activity 5: Smart Solution Prototype — TRL 5 (`16 - Smart Solution Prototype (TRL 5)`)

*Vinculado a:* [[00 - TERRA-FIRE Central Dashboard]] | *Continuación de:* [[Activity 10. Explainable AI Workshop]] | *Siguiente fase:* [[Activity 6. Pilot Validation Challenge]]

---

> [!abstract] Veredicto TRL 5: `READY FOR TRL 6 PILOT` (Puntaje de Madurez: `93.5%`)
> **TERRA-FIRE** evolucionó a un prototipo funcional contenerizado de **5 microservicios Docker Compose** (`containers/docker-compose.yml` en la red `terrafire_net`), integrando los artefactos congelados en modo solo lectura (`:ro`) con una interfaz operativa de pantalla única: el **Mapa de Calor Táctico Geoespacial de Aguascalientes** (`frontend/app.py`, Streamlit + PyDeck WebGL).

---

## 1. Arquitectura de 5 Contenedores Docker Compose

| Contenedor | Puerto | Tecnología y Responsabilidad | Artefactos Montados (`:ro`) |
| :--- | :---: | :--- | :--- |
| **`terrafire_frontend`** | `:8501` | **Streamlit + PyDeck WebGL:** Mapa táctico de los 25 nodos (`AGS_VOX_01`–`25`), interpolación IDW continua (`509` puntos interiores de Aguascalientes), tarjetas XAI en español claro y desplegable colapsable *"Modo Simulación / Auditoría Técnica"*. | `terra_fire_spatiotemporal_matrix_v1.parquet` |
| **`terrafire_backend`** | `:8000` | **FastAPI Gateway:** Orquestador asíncrono (`POST /api/v1/assess-risk`, `GET /api/v1/history`, `GET /api/v1/voxels`, `GET /health`) con persistencia transaccional y telemetría de latencia. | Contratos REST + `AuditRepository` |
| **`terrafire_prediction`** | `:8001` | **Motor ML + Segmentación:** Inferencia dual `MLPClassifier` ($\tau^*=0.615$) + `SVC` ($\tau_{\text{sens}}=0.0977$), proyección 3D PCA, asignación `KMeans (K*=4)` y Salvaguarda Invernal Clúster 0. | `mlp_ann_model.pkl`, `svm_rbf_model.pkl`, `kmeans_segmentation_model.pkl` |
| **`terrafire_explainability`** | `:8002` | **Motor XAI en Tiempo Real:** KernelSHAP ($\phi_0 = 0.153412$, $\varepsilon_{\text{add}} \le 1.11 \times 10^{-16}$) + LIME, Salvaguarda #1 de efecto espacial agrupado y recomendaciones bilingües ES/EN **NOM-015**. | `mlp_ann_model.pkl`, `activity10_xai_summary.json` |
| **`terrafire_database`** | `:5432` | **PostgreSQL 16 Alpine:** Tablas normalizadas `monitoring_nodes` (`25` nodos sembrados), `risk_assessments`, `xai_audit_logs` y vista `v_audit_history_summary`. | `database/init.sql` |

## 2. Validación End-to-End (4 Escenarios Reales)
- **Latencias Verificadas:** Inferencia ML `1.4–2.1 ms`, XAI SHAP+LIME `11.2–16.1 ms`, commit SQL `0.036 ms` promedio (`total 13.1–18.3 ms`).
- **Escenarios Demostrados (`models/activity5_prototype_demo_results.json`):** S1 Monzón Hidratado (`AGS_VOX_08`, `1.0%`, `STAGE 0`), S2 Ola de Calor Cuadrante IV (`AGS_VOX_14`, `96.7%`, `STAGE 2 RED DISPATCH`), S3 Biomasa Invernal Curada (`AGS_VOX_14 @ 2023-01-01`, `41.5%`, rescatado por Salvaguarda C0 a `STAGE 1 YELLOW WATCH`), y S4 Santuario Sierra Fría (`AGS_VOX_16`, `0.0%`, `STAGE 0`).
- **Validación Docker CLI:** `docker compose config --services` validó los 5 servicios (`database`, `prediction`, `explainability`, `backend`, `frontend`).

## 3. Entregables y Figuras Asociadas (`TERRA-FIRE/Work/` & `docs/`)
- **Reporte Oficial & Word OMML:** `TERRA-FIRE/Work/Activity 5. Smart Solution Prototype.md` & `.docx`
- **Guía en Español & Runner:** `Work/Activity 5. Code and Architecture Explanation.md`, `Work/prototype_demo_runner.py`
- **Documentación Técnica:** `docs/architecture.md`, `docs/workflows.md`, `docs/deployment.md`, `docs/environment.md`
- **Figuras 300 DPI:** `fig45`–`fig48` (`Work/figures/` y `reports/figures/`)
