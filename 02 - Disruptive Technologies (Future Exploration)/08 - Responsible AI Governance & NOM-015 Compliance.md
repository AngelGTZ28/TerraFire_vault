---
title: "08 - Responsible AI Governance, Edge XAI & NOM-015 Compliance"
project: "TERRA-FIRE"
subject: "Disruptive Technologies"
code: "LITD9A"
term: "Sep-Dec 2026"
institution: "Universidad Tecnológica El Retoño (UTR BIS)"
authors:
  - "Angel Emilio Gutierrez Lozano (4341)"
  - "Emiliano Betanzos Valtierra (4795)"
advisor: "Dr. Sergio Valadez Godínez"
date: "2026-12-02"
readiness_classification: "CONDITIONALLY READY (G_score = 85.10%)"
tags:
  - disruptive-technologies
  - responsible-ai
  - ai-governance
  - nist-ai-rmf
  - iso-23894
  - iso-27001
  - nom-015
  - explainable-ai
  - terra-fire
---

# 🛡️ 08. Responsible AI Governance, Containerized XAI & NOM-015 Compliance

*Parte del [[00 - TERRA-FIRE Central Dashboard]] | Continuación de [[07 - Digital Transformation Blueprint]] y [[05 - Impact Analysis & Ethics]] | Vinculado a [[Activity 5. Responsible AI Governance Challenge]]*

---

> [!abstract] Síntesis de Gobernanza de IA Responsable (TRL 6 $\to$ Despliegue Responsable)
> Con la factibilidad técnica y la validación piloto en entorno relevante ya demostradas (**TRL 6**: `SUS = 80.42`, `TCR = 93.33%`, `79/79` transacciones HTTP 200 en `30.70 ms` promedio), **TERRA-FIRE** formaliza un marco operativo de **IA Responsable** alineado con **NIST AI RMF 1.0**, **ISO/IEC 23894:2023**, **ISO/IEC 27001:2022**, **OECD AI Principles (2019/2024)**, **UNESCO (2021)**, **LFPDPPP/LGPDPPSO**, **LGDFS** y **NOM-015-SEMARNAT/AGRICULTURA-2023**.
> - **Veredicto Oficial:** **`CONDITIONALLY READY`** (**$G_{\text{score}} = 85.10\%$**, proyectado a **$94.30\%$** al cerrar 4 condiciones acotadas de seguridad, integridad criptográfica, monitoreo PSI y acceso rural offline).

---

## 1. Convergencia entre XAI Contenerizado, Gobernanza HITL y NOM-015

1. **Explicabilidad en Tiempo Real en Arquitectura de Microservicios (`:8002`):** A diferencia de los sistemas de caja negra, el microservicio `terrafire_explainability` ejecuta **KernelSHAP** ($\varepsilon_{\text{add}} \le 2.22 \times 10^{-16}$) y **LIME** ($\rho = 0.9091$) en `11.1–17.7 ms`, agrupando el efecto espacial colineal (`dist_agri_m + dist_roads_m`) en tarjetas en español claro sobre el **Mapa de Calor Táctico de Aguascalientes** (`Claridad XAI = 4.43/5.0`).
2. **Gobernanza Human-in-the-Loop (HITL) sin Despacho Autónomo:** Los despachadores tácticos de **CONAFOR / Protección Civil** retienen autoridad exclusiva para confirmar o anular alertas **STAGE 2 (Rojo, $\tau^* = 0.615$)**; los líderes de brigada actúan como validadores de campo (**HOTL**); y los productores agrícolas rurales reciben orientación **NOM-015** estrictamente preventiva y anónima (**Carta de Datos No Punitiva**, respondiendo a la inquietud del participante `P12`).
3. **Auditoría Cuantitativa de Sesgo, Deriva y Seguridad (`src/governance_audit_runner.py`):**
   - **Equidad por Régimen (Clústeres 0–3):** La arquitectura de dos niveles ($\tau_{\text{sens}} = 0.0977$, $\tau^* = 0.615$ + salvaguarda invernal de Clúster 0 que rescata `13` igniciones en holdout) eleva el Recall en **C2** a `83.33%` y en **C0** a `80.30%`, reduciendo la disparidad EOD en valles a `31.33 pp`. La mayor tasa de falsos positivos en valles agrícolas (`34.81%` en C2) refuerza que las alertas **STAGE 1** deben permanecer no punitivas.
   - **Deriva Climática Interanual (PSI 2023 $\to$ 2024):** Se detectó deriva significativa ($\text{PSI} \ge 0.25$) en `soil_moist_mean` (`0.498`), `vpd_72h_max_kpa` (`0.377`) y `days_since_rain` (`0.294`), lo que justifica un demonio mensual de monitoreo PSI y un **Kill-Switch** con retorno automático a reglas determinísticas **CONAFOR SPPIF + VPD Tetens $> 2.0\text{ kPa}$**.
   - **Brecha de Seguridad & Equidad Digital:** `Security Readiness = 72.0%` (`< 80%`) por endpoints HTTP locales sin JWT/TLS y artefactos `.pkl`, y una brecha rural de `20.62` puntos SUS (`90.62` despachadores vs. `70.00` ejidatarios).

## 2. Condiciones Previas al Despliegue Estatal (TRL 7)
1. **TLS 1.3 + OAuth2/JWT RBAC** (`Dispatcher`, `Brigade_Leader`, `Governance_Auditor`, `Anonymous_Rural`) y gestor de secretos en `docker-compose.yml`.
2. **Verificación Criptográfica SHA-256** al arranque contra el manifiesto de `models/activity5_governance_summary.json` y migración de `.pkl` a **ONNX / `skops`**.
3. **Demonio Mensual de Deriva PSI / Brier** con recalibración multi-anual (2015–2025) y **Kill-Switch** verificado.
4. **Inclusión Rural Offline:** Paquetes **MBTiles/PWA** para cañones sin señal de Sierra Fría (`P05`) + **Modo Productor Rural** y alertas ligeras **WhatsApp/SMS NOM-015** (`P09`–`P11`).

---

*Ver reporte completo:* [[Activity 5. Responsible AI Governance Challenge]] | *Ver piloto TRL 6:* [[Activity 6. Pilot Validation Challenge]] | *Volver al panel:* [[00 - TERRA-FIRE Central Dashboard]]
