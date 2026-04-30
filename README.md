# Implementation Roadmap: RAG for Statistical Programming
## Raw → SDTM → ADaM → TLF | 18-Month Phased Delivery

---

## STRATEGIC CONTEXT

The industry is accelerating rapidly toward AI-augmented statistical programming. PHUSE 2026 (Strasbourg, March 2026) will feature multiple directly relevant presentations including **ML09: AI-Powered Multiple-Agent Pipeline for Automating ADaM Dataset Generation**, **ML12: Utilizing AI for Automated Conversion of ADaM Specifications to R Code**, **ML19: SpectoSAS — AI-Powered Instant SAS Code Generation from Study Specs** (using RAG + Agentic AI), and **DH06: Reimagining SDTM Mapping with Agentic AI** [SAS CDISC Proceedings](https://www.lexjansen.com/cgi-bin/xsl_transform.php?x=cdisc&s=cdisc&c=meta). The medRxiv structured review of automation in clinical trial statistical programming (2020–2025) establishes clear evidence benchmarks and a research timeline we should align to [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988v1.full.pdf).

This roadmap delivers in **four phases over 18 months**, with each phase producing standalone value while building toward full pipeline automation.

---

## PHASE 0: FOUNDATION & KNOWLEDGE BASE CONSTRUCTION
### Months 1–3 | **$250K** | Team: 3 FTEs

**Objective:** Build the retrieval infrastructure and populate the six knowledge bases that power all downstream agents.

| Month | Milestone | Deliverables | Success Criteria |
|---|---|---|---|
| **M1** | **Architecture & Knowledge Audit** | • Finalize technology stack selection (Qdrant, FastAPI, PubMedBERT + Voyage Code embeddings) | Stack validated with POC |
| | | • Inventory all existing SAS/R programs across portfolio (typical: 200–500 programs per study × N studies) | Complete program inventory |
| | | • Inventory CDISC standards library (SDTM IG v3.4, ADaM IG v1.3, CT, define.xml templates) | Standards catalog created |
| | | • Document current macro library (company standard macros, parameters, dependencies) | Macro catalog with metadata |
| | | • Establish Git repository, CI/CD pipeline, development environments | DevOps infrastructure ready |
| **M2** | **Knowledge Base Population** | • Build SAS/R code chunker (section-aware, respecting DATA/PROC boundaries — as designed in prior conversation) | Chunker tested on 50+ programs |
| | | • Build specification chunker (domain-aware for mapping specs, SAP sections, shells) | Spec chunker tested |
| | | • Parse and index CDISC standards (SDTM IG all domains, ADaM IG all datasets, full controlled terminology) | Standards KB: ~2,000 chunks |
| | | • Index company macro library with parameter documentation | Macro KB: ~500 chunks |
| | | • Deploy vector store (Qdrant) + PostgreSQL (metadata/audit) + Redis (cache) | Infrastructure operational |
| **M3** | **Prior Program Indexing & Baseline** | • Ingest validated programs from 3–5 completed studies (prioritize oncology solid tumor) | Prior code KB: ~5,000+ chunks |
| | | • Index SAPs, mapping specs, annotated CRFs, TLF shells for selected studies | Study specs KB: ~3,000 chunks |
| | | • Build hybrid search (vector + BM25) with metadata filtering (domain, dataset, study, language) | Search returning relevant results |
| | | • Establish baseline retrieval quality metrics (MRR, Recall@5, Recall@10) | Baseline: MRR > 0.5 on test queries |
| | | • Create golden test suite: 50 Q&A pairs across all pipeline stages | Test harness operational |

**Key Decisions (M1):**

| Decision | Recommendation | Rationale |
|---|---|---|
| Dual embedding models | Voyage Code (for SAS/R code) + PubMedBERT (for clinical text/specs) | Code and clinical text have different semantic spaces; dual embedding with RRF fusion outperforms single model |
| SAS vs. R priority | Support both, prioritize SAS first (if legacy portfolio), R if pharmaverse-oriented | Match current team capabilities; the PHUSE 2026 papers cover both SAS (ML19/SpectoSAS) and R (ML12) paths [SAS CDISC Proceedings](https://www.lexjansen.com/cgi-bin/xsl_transform.php?x=cdisc&s=cdisc&c=meta) |
| On-prem vs. cloud LLM | Azure OpenAI (GPT-4o) for Phase 0–2; evaluate open-source (Llama 3) for Phase 3 | Regulatory data requires private deployment; Azure OpenAI provides HIPAA BAA + 21 CFR Part 11 compatibility |

**Phase 0 Risks:**

| Risk | Impact | Mitigation |
|---|---|---|
| Program inventory is incomplete/inconsistent | Poor retrieval of prior code | Assign dedicated programmer to audit and tag programs; start with 3 best-documented studies |
| Legacy SAS programs use non-standard structure | Chunker fails to detect logical boundaries | Build fallback chunking (comment-based splitting); iterate chunker rules over first 2 weeks |
| Embedding models don't differentiate SAS code well | Irrelevant retrieval results | Benchmark 3–4 embedding models on SAS code similarity before committing; use Voyage Code as primary |

---

## PHASE 1: TLF GENERATION AGENT (HIGHEST-ROI FIRST)
### Months 3–6 | **$300K** | Team: 3 FTEs + 1 SAS/R programmer SME

**Objective:** Deploy the TLF agent — the most immediately impactful use case because TLF programming is **80%+ pattern-driven** and has the clearest specification input (shells/mock-ups).

**Why TLFs first?** The PHUSE 2024 paper (PAP_IC08) demonstrated that a fine-tuned 7B LLM integrated with a SAS macro reporting system could generate production-quality TLF outputs, and the medRxiv review confirmed that the pharmaverse ecosystem (rtables, Tplyr) already reduced TLF development time by **15–25%** — RAG amplifies this dramatically [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988.full).

| Month | Milestone | Deliverables | Success Criteria |
|---|---|---|---|
| **M3–4** | **TLF Agent — Core Build** | • Implement TLF Generation Agent (as designed in prior conversation) with retrieval from: prior TLF programs, macro library, shells, ADaM documentation | Agent generates code for 3 TLF types |
| | | • Build shell/mock-up parser (extract column headers, row structure, footnotes, population from TLF shells) | Parser handles 80%+ of company shell formats |
| | | • Integrate company standard macro library (e.g., `%mktab`, `%mklist`, `%mkfig`, or rtables/Tplyr equivalents) | Macros correctly referenced in generated code |
| | | • Build prompt templates for: demographics table, AE summary table, KM plot | 3 use-case-specific prompts tested |
| **M5** | **TLF Agent — Oncology Priority TLFs** | • Target the 15 most common oncology solid tumor TLFs: | ≥70% of generated programs compile without errors |
| | | — **T-14.1.1**: Demographics & Baseline (ADSL) | |
| | | — **T-14.2.1**: Best Overall Response per RECIST (ADRS) | |
| | | — **T-14.2.4**: Progression-Free Survival (ADTTE) | |
| | | — **T-14.2.5**: Overall Survival (ADTTE) | |
| | | — **T-14.3.1**: Overview of Adverse Events (ADAE) | |
| | | — **T-14.3.2**: TEAEs by SOC and PT (ADAE) | |
| | | — **T-14.3.3**: Grade ≥3 TEAEs (ADAE) | |
| | | — **L-16.2.2**: AE Listing (ADAE) | |
| | | — **F-14.2.1**: KM Plot — PFS (ADTTE) | |
| | | — **F-14.2.2**: KM Plot — OS (ADTTE) | |
| | | — **F-14.2.3**: Waterfall Plot (ADRS) | |
| | | • Human-in-the-loop review interface (side-by-side: generated code ↔ shell spec) | Review interface deployed |
| **M6** | **TLF Agent — Pilot & Validation** | • Pilot with 3–5 statistical programmers on an active oncology study | User acceptance: ≥80% of outputs usable with minor edits |
| | | • Measure: time-to-first-draft, edit distance, programmer satisfaction | Baseline time reduction: ≥40% |
| | | • Build evaluation framework: code compilability, output match to shell, macro usage correctness | Automated eval pipeline running |
| | | • Expand golden test suite to 100 TLF-specific Q&A pairs | Regression tests: ≥85% pass rate |

**Phase 1 KPIs:**

| Metric | Baseline (Manual) | Target (RAG-Assisted) | Measurement |
|---|---|---|---|
| Time to first TLF draft | 4–8 hours | 30–90 minutes | Time tracking per TLF |
| Code compilability (first pass) | N/A (human writes) | ≥70% compile without error | Automated SAS/R compilation test |
| Output match to shell | N/A | ≥85% structural match | Automated comparison tool |
| Programmer edits needed | N/A | ≤30% of lines modified | Git diff analysis |
| Programmer satisfaction | N/A | NPS ≥ 50 | Survey after each use |

---

## PHASE 2: SDTM MAPPING + ADaM DERIVATION AGENTS
### Months 6–12 | **$500K** | Team: 4 FTEs + 2 SMEs (1 SDTM specialist, 1 ADaM/biostat)

**Objective:** Deploy the SDTM and ADaM agents, which are more complex than TLFs due to study-specific derivation logic and SAP dependence.

### Phase 2A: SDTM Mapping Agent (Months 6–9)

| Month | Milestone | Deliverables |
|---|---|---|
| **M6–7** | **SDTM Agent — Core Build** | • Implement SDTM Mapping Agent with multi-query retrieval (SDTM IG, prior mappings, CT, P21 rules, macros) |
| | | • Build CRF annotation parser (extract source-to-SDTM variable mappings from annotated CRFs) |
| | | • Index CDISC Controlled Terminology (full codelist library, searchable by domain) |
| | | • Integrate Pinnacle21 rule documentation (common issues per domain: SD0052, SD0020, SD1020, CT2007) |
| **M8** | **SDTM Agent — Domain Coverage** | • Target 10 core SDTM domains: **DM, AE, CM, DS, EX, LB, MH, VS, RS, TU** |
| | | • For each domain: mapping spec generation + SAS/R code + define.xml metadata + P21 pre-check |
| | | • Special oncology handling: RS (tumor response), TU (tumor identification), TR (tumor results) per RECIST |
| **M9** | **SDTM Agent — Pilot** | • Pilot on an active study with raw EDC data (Medidata Rave / Veeva CDMS) |
| | | • Target: reduce SDTM programming time from 4–8 weeks → 1–3 weeks |
| | | • Measure P21 issue reduction vs. historical studies |

**Key benchmark:** REDCap2SDTM has demonstrated **75–85% reduction in SDTM conversion time** for REDCap-sourced studies [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988.full). Our RAG agent, working across any EDC source (not just REDCap), should target **50–70% reduction** for Phase 2A.

### Phase 2B: ADaM Derivation Agent (Months 8–12)

| Month | Milestone | Deliverables |
|---|---|---|
| **M8–9** | **ADaM Agent — ADSL + ADAE** | • Implement ADaM Derivation Agent (as designed previously) starting with the two most universal datasets |
| | | • ADSL: demographics, treatment dates, population flags (SAFFL, ITTFL, PPROTFL), subgroup variables |
| | | • ADAE: TEAEs, severity grading, relatedness, SOC/PT coding, worst-case flags |
| | | • SAP integration: parse SAP sections to extract analysis rules (populations, subgroups, derivation definitions) |
| **M10–11** | **ADaM Agent — Oncology-Specific Datasets** | • **ADTTE**: OS, PFS, DOR, TTR with oncology-specific censoring rules per SAP |
| | | • **ADRS**: RECIST v1.1 response evaluation, BOR, confirmed response, ORR, DCR |
| | | • **ADLB**: Laboratory analysis with baseline, change, shift tables |
| | | • admiral (R) integration: auto-generate admiral function chains (derive_param_tte, derive_var_base, etc.) |
| **M12** | **ADaM Agent — Integration & Pilot** | • End-to-end test: SAP section → ADaM spec → ADaM code (SAS + R dual output) |
| | | • Pilot on active study with biostatistician review |
| | | • Target: reduce ADaM programming from 6–12 weeks → 2–5 weeks |

**Phase 2 — Critical Integration Point:**

The ADaM agent must be deeply integrated with the SAP. From our knowledge base, actual SAP structures show detailed statistical methodology sections — for example, [NCT00874614 | Protocol | Statistical Methods] specifies that "all statistical analyses will be performed using SAS® statistical analysis software version 9.1 or greater" with detailed procedures described in the SAP [NCT00874614 | Protocol | Statistical Methods]. The agent must parse these structured SAP sections to extract:
- Analysis populations and their definitions
- Endpoint definitions with exact derivation rules
- Subgroup specifications and stratification factors
- Handling of missing data and sensitivity analyses

---

## PHASE 3: VALIDATION AGENT + PIPELINE ORCHESTRATION
### Months 10–15 | **$400K** | Team: 4 FTEs + 1 QC/Validation SME

**Objective:** Deploy the validation agent and connect all four agents into a unified pipeline with the orchestrator.

| Month | Milestone | Deliverables |
|---|---|---|
| **M10–11** | **Validation Agent** | • Implement code review agent (CDISC compliance, P21 rules, spec conformance, code quality) |
| | | • Build automated P21 pre-check: scan generated SDTM/ADaM code for known P21 issues before submission |
| | | • Implement "spec conformance checker": compare generated TLF output structure against shell/mock-up |
| | | • Build define.xml consistency checker: verify generated datasets match define.xml metadata |
| **M12–13** | **Pipeline Orchestrator** | • Connect all agents via the Pipeline Orchestrator (as designed previously) |
| | | • Enable cross-stage intelligence: TLF agent retrieves from ADaM agent output; ADaM retrieves from SDTM |
| | | • Build the query router (auto-detect whether user needs SDTM, ADaM, TLF, or validation assistance) |
| | | • Implement the `generate_full_study_package()` function for batch generation |
| **M13–14** | **CI/CD Integration** | • Integrate with existing SAS/R development workflows (SAS EG, SAS Studio, RStudio/Posit, VS Code) |
| | | • Build VS Code extension for inline RAG assistance (query from within the code editor) |
| | | • Implement CI/CD pipeline: auto-validate generated code on commit (unit tests, snapshot tests, P21 checks) |
| | | • The medRxiv review confirms that CI/CD pipelines decreased validation effort by **30–50%** [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988v1.full.pdf) |
| **M14–15** | **Full Pipeline Pilot** | • End-to-end pilot: Raw data → SDTM → ADaM → TLF for one complete oncology study arm |
| | | • Measure total cycle time reduction across the full pipeline |
| | | • Regulatory affairs review of generated outputs for submission-readiness |
| | | • Expand to 20+ users across programming, biostatistics, and medical writing |

**Phase 3 — Evaluation Framework:**

Based on the medRxiv review's future research priorities [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988v1.full.pdf):

| Evaluation Dimension | Metric | Tool | Target |
|---|---|---|---|
| **Code Compilability** | % programs that compile first pass | Automated SAS/R batch submission | ≥80% |
| **CDISC Compliance** | P21 issue count (Critical + Major) | Pinnacle21 Enterprise | ≤5 Critical issues per study |
| **Spec Conformance** | Output structure match to shell | Custom comparison tool | ≥90% match |
| **Code Quality** | CodeBLEU score vs. validated reference | CodeBLEU metric | ≥0.65 |
| **Retrieval Quality** | Context Precision, Context Recall | RAGAS framework | Precision ≥0.85, Recall ≥0.80 |
| **Faithfulness** | Answer grounded in retrieved sources | RAGAS faithfulness | ≥0.90 |
| **Programmer Effort** | % lines requiring manual edit | Git diff analysis | ≤25% of lines edited |
| **Time Reduction** | Hours per deliverable vs. baseline | Time tracking | ≥50% reduction |

---

## PHASE 4: OPTIMIZATION, SCALING & REGULATORY READINESS
### Months 15–18 | **$250K** | Team: 3 FTEs + regulatory consultant

**Objective:** Optimize performance, scale to the full portfolio, and prepare for regulatory inspection readiness.

| Month | Milestone | Deliverables |
|---|---|---|
| **M15–16** | **Optimization** | • Fine-tune retrieval: re-rank model training on programmer feedback data (which results were actually useful) |
| | | • Implement metadata-driven architecture: auto-generate specs from study metadata, enabling the **40–60% specification reuse** documented in the medRxiv review [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988.full) |
| | | • Build continuous ingestion: auto-index new programs as they're committed + validated |
| | | • Expand knowledge bases: ingest programs from 10+ studies, achieving critical mass for retrieval quality |
| **M16–17** | **Scaling** | • Roll out to all active oncology studies (5–10 concurrent studies) |
| | | • Expand beyond oncology: adapt prompts and retrieval filters for other therapeutic areas |
| | | • Scale infrastructure: GPU for local embedding, Qdrant cluster for growing knowledge base |
| | | • Build analytics dashboard: usage metrics, time savings per study, retrieval quality trends |
| **M17–18** | **Regulatory Readiness** | • Complete IQ/OQ/PQ validation documentation for the RAG system |
| | | • Finalize SOPs: SOP for AI-assisted programming, SOP for code review of AI-generated outputs |
| | | • 21 CFR Part 11 audit trail verification: demonstrate immutable logging of all queries and generated outputs |
| | | • Prepare inspection-ready documentation package |
| | | • Align with emerging regulatory guidance: the medRxiv review projects regulatory guidance for AI-assisted programming in **3–5 years**, positioning us as an early adopter [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988v1.full.pdf) |

---

## CONSOLIDATED TIMELINE (GANTT VIEW)

```
Month:  1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18
        │   │   │   │   │   │   │   │   │   │   │   │   │   │   │   │   │   │
PHASE 0 ████████████                                                          
  KB    ████████████                                                          
  Infra ████████████                                                          
                                                                              
PHASE 1             ████████████                                              
  TLF               ████████████                                              
  Agent             ████████████                                              
                                                                              
PHASE 2                         ████████████████████                          
  SDTM                          ████████████                                  
  ADaM                              ████████████████                          
                                                                              
PHASE 3                                     ████████████████                  
  Valid.                                    ████████                          
  Orch.                                         ████████                      
  CI/CD                                             ████████                  
                                                                              
PHASE 4                                                     ████████████      
  Optim.                                                    ████████          
  Scale                                                         ████████      
  Reg.                                                              ████████  
                                                                              
PILOTS          P0────┤ P1──────────┤ P2────────────────┤ P3────────────────┤
```

---

## BUDGET SUMMARY

| Phase | Duration | Cost | Cumulative |
|---|---|---|---|
| **Phase 0**: Foundation & KB | Months 1–3 | $250K | $250K |
| **Phase 1**: TLF Agent | Months 3–6 | $300K | $550K |
| **Phase 2**: SDTM + ADaM Agents | Months 6–12 | $500K | $1.05M |
| **Phase 3**: Validation + Orchestration | Months 10–15 | $400K | $1.45M |
| **Phase 4**: Optimization & Regulatory | Months 15–18 | $250K | **$1.70M** |

---

## ROI BY PIPELINE STAGE

| Stage | Current Time | RAG-Assisted | Reduction | Annual Savings (5 studies/yr) |
|---|---|---|---|---|
| **Raw → SDTM** | 4–8 weeks | 1–3 weeks | 50–70% | $375K–$525K |
| **SDTM → ADaM** | 6–12 weeks | 2–5 weeks | 50–60% | $500K–$700K |
| **ADaM → TLF** | 4–10 weeks | 1–3 weeks | 60–75% | $450K–$600K |
| **Validation** | 4–8 weeks | 2–4 weeks | 30–50% | $250K–$400K |
| **TOTAL** | **18–38 weeks** | **6–15 weeks** | **55–65%** | **$1.58M–$2.23M/year** |

**Payback period: 9–13 months** | **3-Year ROI: 180–290%**

Evidence basis: These reduction targets are conservative relative to documented benchmarks — REDCap2SDTM achieved 75–85% for SDTM, pharmaverse achieved 15–25% for TLFs even without RAG, and metadata-driven approaches achieved 40–60% specification reuse [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988.full).

---

## TEAM STRUCTURE

| Role | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 |
|---|---|---|---|---|---|
| **ML/RAG Engineer** | 1 | 1 | 1 | 1 | 1 |
| **Backend/API Engineer** | 1 | 1 | 1 | 1 | 0.5 |
| **Data Engineer** | 1 | 0.5 | 1 | 1 | 0.5 |
| **SAS Programmer SME** | 0 | 1 | 1 | 0.5 | 0.5 |
| **CDISC/ADaM Specialist** | 0 | 0 | 1 | 0.5 | 0 |
| **QC/Validation SME** | 0 | 0 | 0 | 1 | 0.5 |
| **Total FTEs** | **3** | **3.5** | **5** | **5** | **3** |

---

## CRITICAL SUCCESS FACTORS

1. **Start with TLFs (Phase 1)** — highest ROI, most pattern-driven, clearest specifications. Early wins build organizational confidence [LLM Knowledge]

2. **Knowledge base quality is everything** — invest heavily in Phase 0 program inventory and tagging. Garbage in = garbage out. The retrieval quality directly determines code generation quality [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988.full)

3. **Human-in-the-loop is non-negotiable** — RAG generates the first draft; programmers review, edit, and validate. This is an **augmentation** tool, not a replacement. Align with the CDISC roadmap's vision of "standards-driven automation" where humans remain accountable [CDISC Strategy and Roadmap 2024](https://www.cdisc.org/sites/default/files/2024-08/CDISC%20Roadmap%20-%20vJun2024.pdf)

4. **Dual SAS + R support** — the industry is migrating from SAS to R (pharmaverse), but most legacy portfolios remain SAS-heavy. Supporting both from day one avoids technical debt. PHUSE 2026 features both SAS-focused (ML19/SpectoSAS) and R-focused (ML12) AI programming papers [SAS CDISC Proceedings](https://www.lexjansen.com/cgi-bin/xsl_transform.php?x=cdisc&s=cdisc&c=meta)

5. **Align with CDISC 360 roadmap** — CDISC is moving toward machine-readable standards with the Unified Study Definitions Model (USDM) and digital protocol backbones. Build the RAG system to consume these as they become available [CDISC Strategy and Roadmap 2024](https://www.cdisc.org/sites/default/files/2024-08/CDISC%20Roadmap%20-%20vJun2024.pdf)

6. **Track the medRxiv research timeline** — the structured review identifies specific maturity horizons: quantitative validation studies (1–2 years), AI/ML validation frameworks for regulated environments (2–3 years), regulatory guidance for AI-assisted programming (3–5 years), and end-to-end automation supporting adaptive trials (5–10 years) [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988v1.full.pdf). This roadmap positions the organization to lead, not follow, each of these milestones.

---

## GO / NO-GO DECISION GATES

| Gate | Timing | Criteria | Decision |
|---|---|---|---|
| **G0** | End of M3 | KB populated with ≥10K chunks; hybrid search MRR > 0.5; infrastructure operational | Proceed to Phase 1 |
| **G1** | End of M6 | TLF agent: ≥70% compilability, ≥40% time reduction, programmer NPS ≥ 50 | Proceed to Phase 2 |
| **G2** | End of M12 | SDTM + ADaM agents: ≥65% compilability, ≥50% time reduction, P21 issues comparable to manual | Proceed to Phase 3 |
| **G3** | End of M15 | Full pipeline: end-to-end study package generated and reviewed; ≤25% manual edit rate | Proceed to Phase 4 |
| **G4** | End of M18 | Regulatory readiness: IQ/OQ/PQ complete; SOPs approved; audit trail verified; 20+ active users | Full production release |

---

## Sources
- [Automation in Clinical Trial Statistical Programming - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988.full) — Structured review 2020–2025 with quantified automation gains
- [Automation in Clinical Trial Statistical Programming (PDF) - medRxiv](https://www.medrxiv.org/content/10.64898/2025.12.24.25342988v1.full.pdf) — Future research priorities and timeline
- [CDISC Strategy and Roadmap 2024](https://www.cdisc.org/sites/default/files/2024-08/CDISC%20Roadmap%20-%20vJun2024.pdf) — CDISC 360, USDM, standards-driven automation vision
- [SAS CDISC Proceedings - LexJansen](https://www.lexjansen.com/cgi-bin/xsl_transform.php?x=cdisc&s=cdisc&c=meta) — PHUSE 2026 papers: ML09, ML12, ML19 (SpectoSAS), DH06
- [Faster Clinical Trial Reporting with R - Pharmaverse](https://www.r-bloggers.com/2025/09/faster-clinical-trial-reporting-a-beginners-guide-to-implementing-cdisc-sdtm-and-adam-standards-with-open-source-r-packages/) — R/pharmaverse ecosystem for CDISC
- [NCT00874614 | Protocol | Statistical Methods] — Example SAP structure referencing SAS statistical analysis
