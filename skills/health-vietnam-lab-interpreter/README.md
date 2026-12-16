# Health Vietnam Lab Result Interpreter

Structured laboratory panel reference and unit-conversion workflow covering
HbA1c (ADAG eAG), lipid panels, CKD-EPI 2021 eGFR, FIB-4, HOMA-IR, and CBC
differentials, with optional integration to the zero-auth Health Vietnam
Remote MCP server.

## Install

```bash
zeroclaw skills install health-vietnam-lab-interpreter
```

## Features

- Standardizes US (`mg/dL`) and SI (`mmol/L`, `umol/L`) lab conversions before
  clinical interpretation.
- Uses established non-proprietary formulas (ADAG, Friedewald LDL, race-free
  CKD-EPI 2021, FIB-4, HOMA-IR).
- Connects optionally to the read-only Remote MCP server at
  `https://healthvietnam.com/mcp`.

## Upstream

- Source repository: `https://github.com/healthvietnam/healthvietnam.com`
- License: `CC-BY-4.0`
- Disclaimer: Informational reference only; not for medical diagnosis or
  treatment decisions.
