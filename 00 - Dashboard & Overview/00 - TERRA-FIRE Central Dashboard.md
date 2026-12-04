---
title: "TERRA-FIRE: Central Dashboard & Map of Content (MOC)"
project: "TERRA-FIRE"
academic_degree: "Ingeniería en Tecnologías de la Información e Innovación Digital"
group: "LITD9A"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
trl_level: "TRL 6 Pilot Validated (89.33%) & Responsible AI Governance CONDITIONALLY READY (G_score = 85.10%)"
lead_time: "48-72 Horas Pre-Ignición"
resolution: "10-20 Metros (Copernicus Sentinel-2) / 25 Nodos Aguascalientes (IDW 509 pts)"
last_updated: "2026-12-02"
tags:
  - dashboard
  - moc
  - terra-fire
  - system-architecture
  - trl-6
  - responsible-ai
  - digital-transformation
  - explainable-ai
---

# 🛰️ TERRA-FIRE: Panel Central de Control & Mapa de Contenido (MOC)

> [!tip] Navegación Rápida y Estado Actual de Madurez (Diciembre 2026)
> Este panel es el centro neurálgico de la bóveda ("el cerebro"). Conecta los pilares académicos del cuatrimestre Sep–Dic 2026 desde la definición del problema hasta el prototipo contenerizado **TRL 5–6** con **Mapa de Calor Táctico de Aguascalientes** y la evaluación final de **Gobernanza de IA Responsable**.
> - **Ciencia de Datos (Actividades 3–10 Completadas):** Ingeniería de datos Parquet (`18,275` filas), EDA, Regresiones OLS, PCA ($12 \to 3$, Cuadrante IV con `68.61%` de incendios), ML Supervisado (`MLP` $\text{ROC-AUC} = 0.9049$; `SVC` $\text{Brier} = 0.0415$), Segmentación `K-Means` ($K^*=4$, Clústeres 2+0 capturan `83.22%` de incendios), Deep Learning (`TemporalWildfire1DCNN` $\text{ROC-AUC} = 0.9296$, `97.1 KB` $\to$ **`DEEP LEARNING RECOMMENDED`**) y XAI (`KernelSHAP` + `LIME`, $\rho = 0.9091$ $\to$ **`EXPLAINABLE AND READY`**).
> - **Proyecto Integrador III (Actividades 5 y 6 Completadas — TRL 6 Demostrado):** Prototipo de **5 Contenedores Docker Compose** (`frontend:8501` PyDeck Mapa de Calor Táctico de Aguascalientes, `backend:8000`, `prediction:8001`, `explainability:8002`, `database:5432`) validado en piloto de 25 nodos (`79/79` HTTP 200, `30.70 ms` latencia media, **SUS $= 80.42 \pm 10.05$**, **TCR $= 93.33\%$**, **Claridad XAI $= 4.43/5.0$**, **`91.7%` preferencia por Mapa Táctico**, Índice TRL 6 $= 89.33\%$ $\to$ **`CONDITIONALLY READY`**).
> - **Tecnologías Disruptivas (Actividades 1–5 Completadas — Gobernanza de IA Responsable):** Blueprint de Transformación Digital (`9.43/10`) y **Evaluación Integral de IA Responsable** (NIST AI RMF 1.0, ISO/IEC 23894:2023, ISO/IEC 27001:2022, OECD, UNESCO, NOM-015, LGDFS, LFPDPPP/LGPDPPSO): reducción de riesgo medio de `17.30` $\to$ `3.40` (`-80.3%`) y **$G_{\text{score}} = 85.10\%$** $\to$ **`CONDITIONALLY READY`** (sujeto a 4 condiciones acotadas de seguridad TLS/JWT, SHA-256/ONNX, monitoreo PSI y acceso rural offline).
> - También puedes abrir [[TERRA-FIRE Visual Overview.canvas|el Lienzo Visual Canvas]] para una vista en 2D.

---

## 📌 Métricas y Parámetros Operativos Validados (TRL 6 + IA Responsable)

| Métrica / Parámetro | Valor Validado (Evidencia Empírica) | Referencia Verificable |
| :--- | :--- | :--- |
| **Nivel de Madurez Tecnológica** | **TRL 6 Demostrado (`89.33%`) $\to$ `CONDITIONALLY READY`** | [[Activity 6. Pilot Validation Challenge]] (`activity6_pilot_summary.json`) |
| **Madurez de IA Responsable** | **$G_{\text{score}} = 85.10\%$ (`94.30%` post-condiciones) $\to$ `CONDITIONALLY READY`** | [[Activity 5. Responsible AI Governance Challenge]] (`activity5_governance_summary.json`) |
| **Arquitectura de Prototipo** | **5 Contenedores Docker Compose** (`PyDeck :8501`, `FastAPI :8000`, `ML :8001`, `XAI :8002`, `PostgreSQL 16 :5432`) | [[Activity 5. Smart Solution Prototype]] (`containers/docker-compose.yml`) |
| **Desempeño Predictivo & XAI** | `MLP 12D` $\text{ROC-AUC}=0.9049$; `1D-CNN` $\text{ROC-AUC}=0.9296$; `KernelSHAP` $\varepsilon_{\text{add}} \le 2.22 \times 10^{-16}$; SHAP–LIME $\rho = 0.9091$ | [[Activity 9. Deep Learning Innovation Lab]] & [[Activity 10. Explainable AI Workshop]] |
| **Usabilidad y Adopción Piloto ($N=12$)** | **SUS $= 80.42 \pm 10.05$** ($\alpha=0.9068$), **TCR $= 93.33\%$**, **PU $= 4.52/5$**, **Claridad XAI $= 4.43/5$**, **`91.7%` Mapa Táctico** | `TERRA-FIRE/pilot/user_feedback.csv` |
| **Telemetría y Latencia Operativa** | `79/79` HTTP 200 (`100%`), Latencia E2E **`30.70 ms`**, IDW 509 pts **`2.52–3.56 ms`**, `79/79` commits ACID PostgreSQL | [[Activity 6. Pilot Validation Challenge]] |
| **Equidad, Deriva & Seguridad** | Recall Dos Niveles: C2 `83.3%`, C0 `80.3%` (`13` rescates); PSI máx 2023$\to$2024 `0.498` (`soil_moist_mean`); `Security = 72.0%` (condición TLS/JWT) | [[Activity 5. Responsible AI Governance Challenge]] (`governance/risk_register.md`) |

---

## 🏛️ Convergencia Integral de los 3 Pilares del Proyecto (TRL 1 $\to$ TRL 6 + IA Responsable)

```mermaid
flowchart TD
    subgraph PI3["📘 Proyecto Integrador III (TRL 1 -> TRL 6)"]
        P1["Problem Discovery & Concept Validation (TRL 1–3)"] --> P2["Act. 5: 5-Container Smart Prototype (TRL 5)\nAguascalientes PyDeck Heatmap + SHAP + PostgreSQL"]
        P2 --> P3["Act. 6: Pilot Validation Challenge (TRL 6)\n25 Nodes · 79 Tx (30.7 ms) · SUS 80.42 · TCR 93.3%"]
    end

    subgraph CD["🔬 Ciencia de Datos (Actividades 3–10)"]
        D1["Act. 3–6: Parquet (18,275) + EDA + OLS + PCA 12->3"] --> D2["Act. 7–8: MLP (0.9049) + SVC + K-Means (K*=4)"]
        D2 --> D3["Act. 9: Deep Learning (1D-CNN 0.9296, 97 KB)"]
        D3 --> D4["Act. 10: Explainable AI (KernelSHAP + LIME, ρ=0.909)"]
    end

    subgraph TD["⚡ Tecnologías Disruptivas (Estrategia & Gobernanza)"]
        T1["Act. 1–2: Reto SECIHTI + Tech Radar + Observatorio"] --> T2["Act. 4: Digital Transformation Blueprint (9.43/10)\nSOP-72H + ADKAR + Carta Ejidal No Punitiva"]
        T2 --> T3["Act. 5: Responsible AI Governance (G_score = 85.10%)\nNIST AI RMF · ISO 23894/27001 · NOM-015 · HITL"]
    end

    D4 --> P2
    T2 --> P3
    P3 --> T3
    T3 --> OUT["🛡️ Despliegue Responsable Condicionado (TRL 7)\nTLS/JWT + SHA-256/ONNX + PSI Kill-Switch + PWA Offline Rural"]
```

---

## 🗺️ Mapa de Contenidos y Documentos de la Bóveda

### 1. 📘 Proyecto Integrador III (Problem Discovery $\to$ TRL 6 Pilot Validation)
- [[01 - Problem Definition & Context|01. Definición del Problema y Contexto]]
- [[02 - Stakeholders & Empathy Maps|02. Actores y Mapas de Empatía]]
- [[03 - User Journey & Pain Points|03. User Journey Map y Matriz de Dolores]]
- [[04 - Ideation, HMW & Concept Evaluation|04. Ideación, Preguntas HMW y Selección de Concepto]]
- [[05 - Solution Concept & TRL Assessment|05. Concepto de Solución TERRA-FIRE y Evaluación TRL 1–2]]
- [[Activity 5. Smart Solution Prototype|16. Activity 5: Smart Solution Prototype (TRL 5 — 5 Contenedores Docker + Mapa de Calor Táctico de Aguascalientes)]]: Arquitectura de microservicios (`:8501`, `:8000`, `:8001`, `:8002`, `:5432`), 4 escenarios validados (`fig45`–`fig48`), **`READY FOR TRL 6 PILOT (93.5%)`**.
- [[Activity 6. Pilot Validation Challenge|17. Activity 6: Pilot Validation Challenge (TRL 6 — 25 Nodos + SUS 80.42 + TAM)]]: Evaluación piloto completa (`79/79` HTTP 200, `30.70 ms`, `TCR = 93.33%`, `91.7%` preferencia por Mapa Táctico, `fig49`–`fig52`), **`CONDITIONALLY READY (89.33%)`**.

### 2. ⚡ Tecnologías Disruptivas (Future Exploration, Transformation & Responsible AI)
- [[01 - National Challenge & Strategic Context|01. Reto Nacional y Contexto Estratégico]]
- [[02 - Industrial Evolution & Tech Radar|02. Evolución Industrial y Tech Radar]]
- [[03 - Disruptive Convergence|03. Convergencia Disruptiva]]
- [[04 - Future Scenarios 2026-2036|04. Escenarios Futuros 2026–2036]]
- [[05 - Impact Analysis & Ethics|05. Análisis de Impacto y Consideraciones Éticas]]
- [[06 - Global Innovation Observatory|06. Activity 2: Global Innovation Observatory]]
- [[07 - Digital Transformation Blueprint|07. Activity 4: Digital Transformation Blueprint]] (*Entrega completa:* [[Activity 4. Digital Transformation Blueprint]])
- [[08 - Responsible AI Governance & NOM-015 Compliance|08. Síntesis: Gobernanza de IA Responsable, XAI Contenerizado y Cumplimiento NOM-015]]
- [[Activity 5. Responsible AI Governance Challenge|18. Activity 5: Responsible AI Governance Challenge (Evaluación Final de Despliegue Responsable)]]: Auditoría cuantitativa de sesgo por régimen (Clústeres 0–3), deriva interanual PSI 2023$\to$2024, registro de riesgos ISO 23894 (`-80.3%`), manifiesto SHA-256, arquitectura HITL/Kill-Switch (`fig53`–`fig56`) y dictamen **`CONDITIONALLY READY (G_score = 85.10%)`**.

### 3. 🔬 Ciencia de Datos (Opportunity Mapping, Acquisition & Scientific Intelligence)
- **Data Opportunity Mapping:** [[01 - Data Formulation & Decision Requirements]] · [[02 - Data Source Catalog & Ingestion]] · [[03 - Big Data 5Vs & Ecosystem Architecture]] · [[04 - Feature Taxonomy & Prioritization]] · [[05 - Gap & Risk Analysis]] · [[06 - Dataset Specification & Recommendations]]
- **Data Acquisition Strategy:** [[01 - Data Requirements]] · [[02 - Candidate Dataset Inventory]] · [[03 - Coverage & Quality Assessment]] · [[04 - Governance & Traceability]] · [[05 - Selection & Integration Feasibility]] · [[06 - Acquisition Plan & Readiness Decision]]
- **Scientific Intelligence Report:** [[01 - Research Problem & Questions]] · [[02 - Scientific Search Strategy & Selection]] · [[03 - Scientific Evidence & Methodological Comparison]] · [[04 - Thematic Literature Map & Evolution]] · [[05 - Science-Technology Connection & Gap Analysis]] · [[06 - Scientific Foundation & Hypothesis]]
- **Validación de Concepto (TRL 2 $\to$ TRL 3):** [[01 - Solution Concept & System Architecture]] · [[02 - Conceptual Solution Model & Component Flow]] · [[03 - Critical Assumptions & Research Questions]] · [[04 - Hypotheses Formulation & Gating]] · [[05 - Validation Criteria & Performance Metrics]] · [[06 - Experimental Design & Validation Protocols]] · [[07 - Multi-Dimensional Conceptual Assessment]] · [[08 - PoC Readiness Decision & Experimental Scope]]

### 4. 🧪 Laboratorios Empíricos de Ciencia de Datos (Actividades 3–10)
- [[Activity 3 - Data Engineering Lab - Report|09. Actividad 3: Data Engineering Lab]] (`matrix_v1.parquet`, `18,275 × 22`, `0%` nulos)
- [[Activity 4. Data Intelligence Lab|10. Actividad 4: Data Intelligence Lab]] (EDA, Welch $t$, `fig01`–`fig12`)
- [[Activity 5. Variable Impact Analysis|11. Actividad 5: Variable Impact Analysis]] (OLS, VIF, confusión espacial, `fig13`–`fig20`)
- [[Activity 6. Pattern Discovery Challenge|12. Actividad 6: Pattern Discovery Challenge]] (PCA $12 \to 3$, Cuadrante IV `68.61%`, `fig21`–`fig27`)
- [[Activity 7. Machine Learning Challenge|Work: Actividad 7 — Machine Learning Challenge]] (`MLP` $\text{ROC-AUC}=0.9049$, `SVC` $\text{Brier}=0.0415$, `fig28`–`fig33`)
- [[Activity 8. Intelligent Segmentation Lab|Work: Actividad 8 — Intelligent Segmentation Lab]] (`K-Means` $K^*=4$, Clústeres 0–3, `fig34`–`fig37`)
- [[Activity 9. Deep Learning Innovation Lab|14. Actividad 9: Deep Learning Innovation Lab]] (`DeepWildfireDNN` & `TemporalWildfire1DCNN` $\text{ROC-AUC}=0.9296$, `97.1 KB`, `fig38`–`fig40`, **`DEEP LEARNING RECOMMENDED`**)
- [[Activity 10. Explainable AI Workshop|15. Actividad 10: Explainable AI Workshop]] (`KernelSHAP` + `LIME`, $\rho = 0.9091$, Salvaguardas #1 y #2, `fig41`–`fig44`, **`EXPLAINABLE AND READY`**)

### 5. ⚙️ Especificaciones Técnicas, Gobernanza & Referencias
- **Arquitectura Técnica:** [[End-to-End System Pipeline]] · [[Feature Store & Parquet Schema]] · [[Offline-First Edge Architecture]]
- **Entregables Oficiales en `TERRA-FIRE/Work/`:** Reportes `.md` y `.docx` nativos con ecuaciones OMML de Actividades 9, 10, 5 (TRL 5), 6 (TRL 6) y 5 (Responsible AI Governance), guías técnicas en español, scripts reproducibles y figuras `fig01`–`fig56`.
- **Referencias y Glosario:** [[Project References & Bibliography|Bibliografía Oficial (APA 7ma)]] · [[Technical Glossary|Glosario Técnico Completo]]
