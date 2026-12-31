# Selected engineering work

A concise, evidence-first portfolio for Samman Wagle, a student developer and researcher in North Carolina. These are student prototypes and research projects, not commercial deployments. I distinguish AI-assisted work, team outcomes, and my own contributions.

## 1. Nepal Drishti — source transparency

**[Live prototype](https://nepal-digest-live.sammanwagle222.chatgpt.site)** · Independent creator and product development · 2026–present

**Problem:** Readers can see different accounts of the same Nepal news story, but comparing original coverage takes time. I chose a bilingual, mobile-first reader organized around stories and coverage perspectives rather than just outlet lists. I defined adjustable summary lengths, original-source handoffs, and the comparison interface, then iterated using AI-assisted development tools and a private GitHub workflow.

**Engineering observation (Dec 29, 2026, AI-assisted QA):** 14/14 scheduled refresh requests returned HTTP 200 across a 39-minute sample. But only 40/55 configured publishers were reporting at that snapshot. A transport-level success did not establish successful ingestion. On Dec 31, 2026 at 6:15 a.m. ET, the public coverage endpoint listed 66 of 67 configured publishers reporting. These are point-in-time observations over different source sets, not comparative uptime, user counts, or universal coverage. See the dated snapshot and live project.

**Validation plan:**

| Acceptance check | Why it matters |
| --- | --- |
| Record source-level success and failure separately | Distinguish availability of the refresh service from ingestion completeness |
| Retain last successful fetch time per source | Identify stale source data |
| Separate first-seen time from publication time | Avoid confusing how recently the system indexed a story with when it was reported |
| Verify original-source links | Preserve traceability to reporting |

These are continuing acceptance criteria; individual implementations and coverage still require ongoing validation.

**What's next:** Signed-in mobile feed verification, timestamp and fallback checks, and preparation for a potential iOS release. Source code remains private.

## 2. Aquellune — evidence-aware flood planning

**[Live project and prototype](https://aquellune-pi.vercel.app/)** · Team project · 2026–present

**Problem:** When flooding disrupts access to drinking water, relief sites must be selected before a disaster while accounting for network constraints. I contribute hazard mapping, research, and communication of technical evidence in a five-student team; teammates work on modeling, GIS, and sensor development.

**Team result:** In a documented KY4 simulation, two five-site strategies reached 11 versus 136 of 934 modeled shortage areas within 500 meters. This demonstrates a modeled comparison, not field-validated coverage or real residents served. No water potability or road-closure claim follows from the simulation. The separate public Net3 validation describes a fixed five-site plan tested on 255 held-out simulated floods: 23% versus 53% of modeled shortage areas within a 1 km walk. A road-closure-only plan also reached about 53% at 1 km, an important limitation. Do not mix the two distinct benchmark settings.

**What's next:** Evaluate how site-selection results generalize across scenarios, distinguish routing-only from hydraulic-model effects, and validate any real-world application with field data. See the public [evidence page](https://aquellune-pi.vercel.app/evidence/) for published project material.

## Development approach

I prioritize measurable acceptance criteria, test evidence, and explicit limitations over broad claims. The project links are the reviewable artifacts; this repository contains the portfolio website and case studies, not the private application source code.

[Personal website](https://samman-wagle-portfolio.sammanwagle222.chatgpt.site/) · [Technical case studies](https://samman-wagle-portfolio.sammanwagle222.chatgpt.site/portfolio.html) · [GitHub Pages mirror](https://swagle2.github.io/engineering-portfolio/) · [Back to GitHub profile](https://github.com/swagle2)

## Reading the portfolio

The case studies now include an interactive comparison of two distinct Aquellune benchmarks, original conceptual diagrams, source links and explicit limitations. The public static website has no analytics or external scripts; local fonts carry their SIL Open Font Licenses. No private source or mentor correspondence is included. Researcher-guided work, technical projects, and business experience are described on the public case studies page.
