# Health Vietnam MCP

> Public, unauthenticated medical knowledge, clinical calculator methodology, and Vietnam healthcare directory tools (`12` read-only tools) over remote Streamable HTTP MCP.

## When to reach for it

- Looking up evidence-based health and clinical guides in Vietnamese, English, or 6 additional live regional editions
- Running deterministic clinical formulas (CKD-EPI 2021 eGFR, WHO Asia-Pacific BMI/TDEE, ADAG HbA1c) without re-implementing constants
- Inspecting quiz/calculator methodology and citations before building health workflows
- Searching public Vietnam hospital/clinic listings or healthcare job postings

## Setup

No API key or account is required.

Add to `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "health-vietnam": {
      "type": "remote",
      "url": "https://healthvietnam.com/mcp"
    }
  }
}
```

Restart OpenCode and verify:

```bash
opencode mcp list
```

## Example prompts

```text
use health-vietnam to calculate eGFR using CKD-EPI 2021 and list the cited
methodology via get_clinical_methodology
```

```text
search medical guides in health-vietnam for gestational diabetes screening
thresholds, and list relevant health topics first
```

```text
use health-vietnam to search the Vietnam medical directory for cardiology clinics
in Ho Chi Minh City and return structured metadata
```

## What it can do

- Exposes 12 read-only tools (`search_medical_guides`, `get_medical_knowledge_graph`, `search_medical_hubs`, `list_health_topics`, `recommend_clinical_tools`, `calculate_health_metric`, `get_clinical_methodology`, `get_health_quiz_methodology`, `calculate_vn_salary_benefits`, `search_medical_directory`, `search_healthcare_jobs`, `get_career_knowledge_graph`)
- Serves public reference content directly over Streamable HTTP with zero OAuth or API token setup
- Works as an interactive server (`mcp.json` discovery manifest at `https://healthvietnam.com/.well-known/mcp.json`) alongside 5 installable `SKILL.md` skills in the repository

## What it won't do

- Store user profiles, session state, or patient records (read-only public reference queries only)
- Replace clinician judgment or enforce server-side emergency triage rules (clinical red-flag escalation lives in agent workflow instructions / `SKILL.md`)
- Return full proprietary hospital EHR data

## Gotchas

- **Do not send personal health information (PHI):** Query with de-identified parameters only, because calls go to a public remote MCP endpoint.
- **Default HTTP User-Agent filtering:** Minimal bot User-Agents (such as bare library defaults without a descriptive header) can receive `403`; OpenCode's MCP client and standard browser headers connect normally.
- **Context budget:** 12 tools add tool definitions to every session turn — disable unused tools via `tools` in `opencode.json` if you only need medical lookup or calculators.

## Resources

- [Health Vietnam repository](https://github.com/healthvietnam/healthvietnam.com) — 5 installable `SKILL.md` workflows, 15-locale documentation index (8 live site editions + 7 gateway locales), and open source documentation
- [Remote MCP endpoint](https://healthvietnam.com/mcp) — Streamable HTTP JSON-RPC endpoint
- [MCP discovery manifest](https://healthvietnam.com/.well-known/mcp.json) — machine-readable server metadata
