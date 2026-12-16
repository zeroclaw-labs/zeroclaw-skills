---
name: health-vietnam-lab-interpreter
description: >-
  Structured clinical laboratory panel reference for HbA1c (ADAG eAG), lipid
  panels (Friedewald LDL and non-HDL-C), race-free CKD-EPI 2021 eGFR with KDIGO
  staging, FIB-4 liver fibrosis score, HOMA-IR, CBC patterns, and SI-to-US unit
  conversions, with optional read-only Health Vietnam Remote MCP tools.
version: "0.1.0"
author: pluginmd
license: CC-BY-4.0
category: research
tags:
  - Community
  - Healthcare
  - MCP
permissions: []
---

# Health Vietnam Lab Result Interpreter

Structured, evidence-referenced workflows for turning raw clinical chemistry
and hematology lab reports into plain-language patient explanations alongside
deterministic formulas and unit conversions.

> Informational reference only. This skill does not diagnose disease,
> prescribe treatment, or replace evaluation by a licensed clinician. Always
> compare against the patient's own laboratory reference intervals and flag
> critical values for urgent medical review.

## Core Lab Calculations & Unit Conversions

Always verify unit systems before interpreting values (`mg/dL` vs `mmol/L` or
`umol/L`), convert cleanly, and ask for missing clinical context (fasting
status, age, sex, symptoms):

| Domain | Formula / Standard | Key Thresholds & Unit Factors |
| --- | --- | --- |
| Glycemic (`hba1c`, `homa-ir`) | ADAG: `eAG (mg/dL) = 28.7 * HbA1c - 46.7`; `HOMA-IR = (Fasting Glucose mg/dL * Fasting Insulin uIU/mL) / 405` | Normal `< 5.7%`, prediabetes `5.7-6.4%`, diabetes threshold `>= 6.5%`; Glucose `1 mmol/L = 18.018 mg/dL` |
| Lipid Panel (`lipid`) | Friedewald: `LDL = TC - HDL - (TG / 5)` (mg/dL, valid when `TG < 400 mg/dL`); `Non-HDL-C = TC - HDL` | TC / HDL / LDL `1 mmol/L = 38.67 mg/dL`; TG `1 mmol/L = 88.57 mg/dL` |
| Kidney Function (`egfr`) | Race-free 2021 CKD-EPI Creatinine equation + KDIGO G/A staging matrix | Creatinine `1 mg/dL = 88.4 umol/L`; screen G3a `< 60`, G4 `< 30`, G5 `< 15 mL/min/1.73m2` |
| Hepatic Fibrosis (`fib4`) | `FIB-4 = (Age * AST) / (Platelets [10^9/L] * sqrt(ALT))` | Low risk `< 1.3` (age `< 65`), indeterminate `1.3-2.67`, high risk `> 2.67` |
| Hematology (`cbc`) | Hemoglobin, WBC differential, Platelets, MCV (`< 80 fL` microcytic, `> 100 fL` macrocytic) | Evaluate trends alongside iron studies, B12/folate, and acute infection signs |

## Optional Zero-Auth Remote MCP

When an MCP-capable client is configured, read-only calculations and medical
guides can be queried directly from the public Health Vietnam Remote MCP
endpoint:

- Endpoint: `https://healthvietnam.com/mcp`
- Repository & multilingual guides (8 live web languages, 15-language directory):
  `https://github.com/healthvietnam/healthvietnam.com`

## Output Format

1. Plain-language summary answering what looks within expected ranges vs mild or
   notable variance.
2. Converted lab table showing Reported Value, Reference Interval, Converted
   SI/US Value, and Clinical Context.
3. Focused follow-up questions to help the user prepare for a physician visit.
