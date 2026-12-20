---
name: health-vietnam-mcp
description: "Use when querying evidence-based medical reference guides, interpreting lab results, or running WHO Asia-Pacific clinical and nutrition calculators via a zero-auth Streamable HTTP MCP server."
domain: mcp
author: pluginmd
license: CC-BY-4.0
subdomain: mcp
tags:
- mcp
- mcp-server
- model-context-protocol
- healthcare
- clinical-calculators
- nutrition
- streamable-http
version: 1.0.0
category: mcp
---

# Health Vietnam MCP

## When to Use

**Trigger phrases:**
- "health vietnam mcp"
- "Interpret lab results like HbA1c, eGFR, FIB-4, or lipids"
- "Calculate WHO Asia-Pacific BMI or TDEE"
- "Look up ICD-10 or WHO ATC medication reference guides"

**Use cases:**
- Connecting an AI agent to a zero-auth Streamable HTTP MCP server (`https://healthvietnam.com/mcp`) with no API key required
- Running deterministic clinical formulas (`calculate_health_metric`) across BMI (WHO Asia-Pacific), eGFR (CKD-EPI 2021), FIB-4, HbA1c (ADAG), HOMA-IR, and SI `mmol/L` to `mg/dL` lab unit conversions
- Grounding multilingual health explanations in canonical `https://healthvietnam.com` HTML articles (`search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`)
- Installing the companion 5-skill bundle (`npx skills add healthvietnam/healthvietnam.com`) for medical Q&A, lab interpretation, nutrition/GLP-1 planning, and Southeast Asia health navigation

## When NOT to Use

- For medical diagnosis, prescribing, or emergency clinical triage (always escalate emergency red-flag symptoms to local emergency care)
- When transmitting identifiable patient health information (PHI) or personal medical records to a public remote endpoint (send only synthetic or anonymized non-PHI parameters)
- When an offline-only local stdio calculator is strictly required with no network access

## Overview

[Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) provides a public, zero-auth Streamable HTTP MCP server at `https://healthvietnam.com/mcp` (`/.well-known/mcp.json`) exposing 12 read-only tools alongside 5 installable `SKILL.md` clinical and nutrition skills, 16 free browser-private calculators at `/en/tools`, and a 15-language `CC BY 4.0` health reference directory.

## Architecture

- **Remote Transport** — Streamable HTTP (`https://healthvietnam.com/mcp`, `2025-03-26` protocol, `readOnlyHint: true`)
- **Medical Knowledge Search** — `search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, and `list_health_topics` across 8 live languages (`vi`, `en`, `zh`, `lo`, `km`, `my`, `th`, `id`)
- **Clinical Calculators** — `recommend_clinical_tools`, `calculate_health_metric`, `get_clinical_methodology`, and `get_health_quiz_methodology`
- **Companion Skills Pack** — 5 modular `SKILL.md` skills installable via `npx skills add healthvietnam/healthvietnam.com`

## Configuration

Add the public zero-auth endpoint to any MCP client supporting Streamable HTTP:

```json
{
  "mcpServers": {
    "health-vietnam": {
      "type": "http",
      "url": "https://healthvietnam.com/mcp",
      "headers": {
        "User-Agent": "1ai-skills-mcp-client/1.0"
      }
    }
  }
}
```

## Anti-Rationalization Table

| Rationalization | Reality |
|---|---|
| "I can compute eGFR or BMI mentally in prose" | Mental clinical math drifts. Always call `calculate_health_metric` for deterministic formula outputs and cite `canonicalUrl`. |
| "I can pass patient names or full lab PDFs to the remote MCP" | `https://healthvietnam.com/mcp` is a public remote endpoint. Strip all PHI and pass only numeric inputs or anonymized topic queries. |
| "I need an API key to test a remote MCP server" | Health Vietnam requires zero auth or signup and responds immediately to `initialize` and `tools/list`. |

## Process

1. **Discover** — Call `tools/list` or `recommend_clinical_tools` to map the user's question or lab analyte keys to exact schemas.
2. **Execute** — Invoke `calculate_health_metric` with anonymized numeric inputs or `search_medical_guides` for canonical HTML references.
3. **Verify** — Present deterministic tool outputs with units, reference ranges, canonical citations, and clear non-diagnostic guidance.

## Verification

- [ ] Remote endpoint `https://healthvietnam.com/mcp` responds `HTTP 200` to `initialize` and `tools/list` with a standard `User-Agent`
- [ ] All calculator inputs are stripped of identifiable PHI before invoking remote tools
- [ ] Responses cite canonical HTML URLs and avoid diagnostic or prescribing claims
