---
title: "TERRA-FIRE: Executive Summary"
project: "TERRA-FIRE"
academic_degree: "Ingeniería en Tecnologías de la Información e Innovación Digital"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
date: "2026-12-02"
status: "TRL 6 Pilot Validated (89.33%) & Responsible AI Governance CONDITIONALLY READY (85.10%)"
tags:
  - executive-summary
  - pitch
  - terra-fire
  - trl-6
  - responsible-ai
  - explainable-ai
  - digital-transformation
---

# 📄 Resumen Ejecutivo: Proyecto TERRA-FIRE

> [!abstract] Declaración de Propósito y Estado Final (Diciembre 2026)
> **TERRA-FIRE** es una plataforma socio-técnica contenerizada de inteligencia predictiva contra incendios forestales y cartografía táctica geoespacial diseñada para empoderar a **despachadores de CONAFOR / Protección Civil**, **brigadas comunitarias** y **productores rurales (*ejidatarios*)** mediante alertas microclimáticas explicables generadas **48 a 72 horas antes de la ignición**. Al cierre del cuatrimestre Sep–Dic 2026, TERRA-FIRE alcanzó madurez **TRL 6 Demostrado (`89.33%`)** y completó su **Evaluación de Gobernanza de IA Responsable (`G_score = 85.10%`)**, obteniendo el dictamen formal **`CONDITIONALLY READY`** para despliegue operacional estatal (TRL 7).

---

## 1. Evidencia Empírica y Evolución del Motor Inteligente (`N = 18,275`)

Sobre la matriz espaciotemporal validada `terra_fire_spatiotemporal_matrix_v1.parquet` (`25` nodos de Aguascalientes y Sierra Fría $\times$ `731` días de 2023–2024, `0%` valores nulos, `876` igniciones / `4.79%`):
1. **Gatillo Antrópico Agrícola y Cuadrante IV PCA:** Las igniciones ocurren a mediana de **$420.0\text{ m}$** de parcelas agrícolas ($\Delta = -60.53\%, p < 10^{-30}$) y el **`63.58%`** inicia en *Pastizal Inducido*. En el espacio ortogonal 3D PCA (`87.87%` varianza, $\text{VIF}=1.00$), el **Cuadrante IV** concentra el **`68.61%`** de todos los incendios ($28.1\times$ amplificación).
2. **Segmentación en 4 Regímenes Piro-Climáticos (`K-Means K*=4`):** Los Clústeres **C2 (*Ola de Calor Primaveral*, `8.26%` riesgo)** y **C0 (*Valle Agrícola con Biomasa Invernal Curada*, `5.86%` riesgo)** concentran el **`83.22%`** de los incendios, frente al **`0.66%`** del **C1 (*Santuario Sierra Fría*)** y **`2.69%`** del **C3 (*Valle Monzón*)**.
3. **Modelado Predictivo, Deep Learning y XAI:**
   - **Supervisado (Act. 7):** `MLPClassifier (64×32, 12D, 147 KB)` logra **$\text{ROC-AUC} = 0.9049$**, complementado por `SVC (RBF)` ($\text{Brier} = 0.0415$, Recall de tamizaje `79.43%`).
   - **Deep Learning (Act. 9):** **`TemporalWildfire1DCNN`** (ventana causal 7 días $\times$ 12D, **`97.1 KB`**, `16.17 ms` CPU) alcanza **$\text{ROC-AUC} = 0.9296$**, **$\text{PR-AUC} = 0.3495$ (`+23.1%`)** y **`77.71%` Recall** (**`DEEP LEARNING RECOMMENDED`**).
   - **Explicabilidad (Act. 10):** `KernelSHAP` ($\varepsilon_{\text{add}} \le 2.16 \times 10^{-15}$) + `LIME` ($\rho = 0.9091$) validan la consistencia física e instituyen dos salvaguardas: **efecto espacial agrupado (`dist_agri + dist_roads`)** y **alerta invernal del Clúster 0 (`NDMI < 0`, $\hat{p} \ge 0.35$)**.

---

## 2. Prototipo TRL 5–6 con Mapa de Calor Táctico de Aguascalientes

La arquitectura **Docker Compose de 5 contenedores** (`frontend:8501`, `backend:8000`, `prediction:8001`, `explainability:8002`, `database:5432`) monta los modelos en modo solo lectura (`:ro`) y fue validada en piloto (Actividad 6):
- **Rendimiento Operativo (`79` transacciones reales en 25 nodos):** **`100.0%` HTTP 200**, latencia media **`30.70 ms`**, interpolación **IDW de 509 puntos** en `2.52–3.56 ms`, `25/25` especificidad en control negativo de Monzón y `79/79` commits ACID en PostgreSQL 16 (`risk_assessments`, `xai_audit_logs`).
- **Usabilidad y Adopción ($N = 12$ actores de campo):** **SUS $= 80.42 \pm 10.05$** ($\alpha = 0.9068$), **TCR $= 93.33\%$** (`56/60`), **Utilidad Percibida $= 4.52/5.0$**, **Claridad XAI $= 4.43/5.0$**, **Intención de Adopción $= 4.36/5.0$** y **`91.7%` (`11/12`) preferencia por el Mapa de Calor Táctico** frente al formulario técnico heredado.

---

## 3. Gobernanza de IA Responsable y Dictamen Final (`CONDITIONALLY READY`)

Alineada con **NIST AI RMF 1.0**, **ISO/IEC 23894:2023**, **ISO/IEC 27001:2022**, **OECD AI**, **UNESCO**, **NOM-015-SEMARNAT/AGRICULTURA-2023**, **LGDFS** y **LFPDPPP/LGPDPPSO**:
- **Hallazgos Clave:** Cero PII en telemetría satelital; arquitectura de dos niveles eleva Recall en C2 a `83.33%` y en C0 a `80.30%` (`13` rescates de salvaguarda); deriva climática 2023$\to$2024 detectada vía PSI (`soil_moist_mean = 0.498`); reducción media del riesgo del **`80.3%`** (`17.30` $\to$ `3.40` en `R01`–`R10`); y huella Green AI sin GPU (`<$15 USD/mes`).
- **Puntaje Ponderado de Madurez de IA Responsable:** **$G_{\text{score}} = 85.10\%$** (Ética `88.0%`, Gobernanza `87.5%`, Cumplimiento `86.0%`, **Seguridad `72.0%`**, Transparencia `93.5%`).
- **4 Condiciones Previas al Despliegue Estatal (TRL 7):** (1) **TLS 1.3 + OAuth2/JWT RBAC** y gestión de secretos; (2) verificación **SHA-256** al arranque y migración `.pkl` $\to$ **ONNX/`skops`**; (3) demonio mensual **PSI/Brier** + **Kill-Switch** con retorno a reglas SPPIF/Tetens; y (4) **MBTiles/PWA offline** para Sierra Fría + **Modo Productor Rural anónimo / WhatsApp NOM-015** para cerrar la brecha rural de `20.62` puntos SUS.

*Consultar mapa maestro:* [[00 - TERRA-FIRE Central Dashboard]] | [[Activity 6. Pilot Validation Challenge]] | [[Activity 5. Responsible AI Governance Challenge]]
