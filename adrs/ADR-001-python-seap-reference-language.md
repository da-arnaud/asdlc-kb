# ADR-001: Python as the SEAP Reference Language

**Status:** Accepted  
**Date:** 2026-03-08  
**Domain:** SEAP — Software Engineering Agentic Platform

---

## Context

The SEAP is an agentic software engineering platform whose role is to
orchestrate LLM agents to industrialize the software development
lifecycle (ASDLC).

Forces at play:

- The AI ecosystem (LLM, orchestration, data) is massively Python-centric:
  Anthropic SDK, LangGraph, LlamaIndex, pandas, numpy, scipy are all
  Python-first or Python-only
- The SEAP must integrate natively with these tools without adaptation
  layers
- The lead developer knows Python well and favors it
- Client applications built with the SEAP can be in any language —
  the SEAP is development tooling, not an application component
- Readability of orchestration logic is critical: agentic workflows
  must remain understandable and maintainable over time

---

## Decision

We will use **Python 3.12+** as the reference language for all SEAP
code: orchestration, workflows, scripts, agents, and tooling.

---

## Consequences

**Positive:**
- Native integration with the AI ecosystem without friction
- Anthropic SDK, LangGraph, and all agentic tools available directly
- Maximum readability of orchestration logic
- Technical consistency for the lead developer
- Financial calculations and data science available natively
  (pandas, numpy) for specialized agents

**Negative:**
- Python is not the best choice for high-performance or embedded
  systems code — not relevant for the SEAP's scope
- Virtual environment management (venv, poetry) required on each
  workstation

**Neutral:**
- Client applications (iOS/Swift, web/React, C#, etc.) are not
  affected — this ADR applies exclusively to the SEAP itself
- Agents will generate code in each project's target language,
  independently of Python

---

## Alternatives Considered

**Node.js / TypeScript:**
Rejected — the AI ecosystem is fragmented in JavaScript. LangGraph
and Anthropic SDK bindings exist but are less mature and less
documented. Financial orchestration logic (calculations, time series)
is cumbersome without the numpy/pandas ecosystem.

**Go:**
Rejected — excellent for performance and distributed systems, but
near-absent AI ecosystem. Would force REST calls to external Python
services, adding an indirection layer with no benefit.

**Polyglot (no reference language):**
Rejected — without a reference language, workflows, scripts, and
agents would become inconsistent across the platform. Maintainability
and onboarding would deteriorate rapidly.
```

---

Chemin cible dans `asdlc-kb` :
```
asdlc-kb/
└── adrs/
    └── ADR-001-python-seap-reference-language.md