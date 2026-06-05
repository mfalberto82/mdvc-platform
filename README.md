# MDVC Platform — AI-Native Compliance Infrastructure

**Interactive demos for NIS2 · DORA · GDPR · EU AI Act · ENS compliance**

MDVC Platform is a proof-of-concept compliance infrastructure built as part of a Business & Technology TFG at UCJC (2025-26). It demonstrates an AI-native approach to evidence collection, classification, and compliance scoring across five EU regulatory frameworks.

---

## Live Demo

> These demos run entirely in the browser — no installation, no API keys, no backend.

| Demo | Description |
|------|-------------|
| [Compliance Intelligence](compliance-intelligence.html) | Browse and search the full 82-type evidence taxonomy across 5 functional domains (A-E). Filter by regulatory framework, search by keyword. Shows evidence requirements, regulatory mapping, and collection guidance. |
| [Company Evaluator](company-evaluator.html) | Select a sector and company profile. The system identifies mandatory vs advisory NIS2/DORA/GDPR evidence, scores current compliance posture, and highlights critical gaps. |
| [Platform Screens](platform-screens.html) | Full UI walkthrough of the MDVC Platform: Evidence Intake Form, Compliance Dashboard with gap analysis by domain, and Board Report generator. |

---

## Evidence Taxonomy

The MDVC taxonomy covers **82 evidence types** organised across 5 functional domains:

| Domain | Name | Evidence Types |
|--------|------|---------------|
| A | Governance & Policy | 18 |
| B | Risk Management & Prevention | 22 |
| C | Incident Preparedness & Response | 17 |
| D | Documentation & Evidentiary | 16 |
| E | Review & Improvement | 9 |
| **Total** | | **82** |

---

## Regulatory Coverage

| Regulation | Reference |
|------------|-----------|
| NIS2 Directive | 2022/2555 |
| DORA Regulation | 2022/2554 |
| GDPR | 2016/679 |
| EU AI Act | 2024/1689 |
| ENS (Esquema Nacional de Seguridad) | RD 311/2022 |

---

## Technical Stack

- **Frontend:** HTML5 / CSS3 / JavaScript (vanilla) — no framework dependencies
- **Architecture:** FAISS-ready evidence retrieval design
- **Scoring:** XGBoost + SHAP scoring design
- **Deployment:** GitHub Pages (static, zero cost)

---

## About

**Author:** Alberto Martín Franco | TFG Business & Technology | UCJC 2025-26

**Methodology:** Design Science Research (Hevner et al., 2004 · Peffers et al., 2007)

---

> This is a functional prototype for academic demonstration purposes.
