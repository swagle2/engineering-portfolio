# Selected engineering work

A concise evidence portfolio for Samman Wagle. These are student prototypes and research projects, not commercial deployments. I distinguish AI-assisted work, team outcomes, and my own contributions.

## 1. Nepal Drishti — source transparency

**[Live prototype](https://nepal-digest-live.sammanwagle222.chatgpt.site)** · Independent creator and product development · 2026–present

**Problem:** Readers can see different accounts of the same Nepal news story, but comparing original coverage takes time. I chose a bilingual, mobile-first reader organized around stories and coverage perspectives rather than just outlet lists. I defined adjustable summary lengths, original-source handoffs, and the comparison interface, then iterated using AI-assisted development tools and a private GitHub workflow.

**Engineering observation (Dec 29, 2026, AI-assisted QA):** 14/14 scheduled refresh requests returned HTTP 200 across a 39-minute sample. But only 40/55 configured publishers were reporting at that snapshot. A transport-level success did not establish successful ingestion.

**Validation plan:**

| Acceptance check | Why it matters |
| --- | --- |
| Record source-level success and failure separately | Distinguish availability of the refresh service from ingestion completeness |
| Retain last successful fetch time per source | Identify stale source data |
| Separate first-seen time from publication time | Avoid confusing how recently the system indexed a story with when it was reported |
| Verify original-source links | Preserve traceability to reporting |

These are proposed checks, not claims that they are implemented.

**What's next:** Signed-in mobile feed verification, timestamp and fallback checks, and preparation for a potential iOS release. Source code remains private.

## 2. Aquellune — evidence-aware flood planning

**[Live project and prototype](https://aquellune-pi.vercel.app/)** · Team project · 2026–present

**Problem:** When flooding disrupts access to drinking water, relief sites must be selected before a disaster while accounting for network constraints. I contribute hazard mapping, research, and communication of technical evidence in a five-student team; teammates work on modeling, GIS, and sensor development.

**Team result:** In a documented KY4 simulation, two five-site strategies reached 11 versus 136 of 934 modeled shortage areas within 500 meters. This demonstrates a modeled comparison, not field-validated coverage or real residents served. No water potability or road-closure claim follows from the simulation.

**What's next:** Evaluate how site-selection results generalize across scenarios, distinguish routing-only from hydraulic-model effects, and validate any real-world application with field data. See the public [evidence page](https://aquellune-pi.vercel.app/evidence/) for published project material.

## Development approach

I prioritize measurable acceptance criteria, test evidence, and explicit limitations over broad claims. The project links are the reviewable artifacts; this repository contains the portfolio website and case studies, not the private application source code.

[Personal website](https://swagle2.github.io/engineering-portfolio/) · [Visual portfolio](https://swagle2.github.io/engineering-portfolio/portfolio.html) · [Back to GitHub profile](https://github.com/swagle2)
