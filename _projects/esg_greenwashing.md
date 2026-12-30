---
title: "Greenwashing Risk Analyzer: Auditing Corporate Sustainability Claims with LLMs"
category: "ESG Risk Analytics"
skills: [Python, LLM Extraction, RAG, DuckDB, Data Engineering, Evaluation Design, Streamlit]
image: "https://kjrathore.github.io/images/esg/web/dashboard_overview.jpg"
date: 2026-12-06
summary: "An end-to-end pipeline that reads 100-page corporate sustainability reports, extracts every environmental claim with a verified quote, and scores transparent greenwashing risk indicators in an interactive dashboard."
order: 2
group: ai
tagline: "Independent project · ESG risk analytics"
excerpt: "Reads sustainability reports, extracts claims with page-verified quotes, and scores 11 transparent greenwashing risk indicators. Every score traces back to the sentence it came from."
thumb: "/images/project_tiles/esg.jpg"
share_image: "/images/share/esg.jpg"
---

<style>
.kp{display:grid;grid-template-columns:repeat(4,1fr);gap:.8em;margin:1em 0 1.6em}
.kp div{border:1px solid #e3e6e8;border-radius:8px;padding:.7em .6em;text-align:center}
.kp b{display:block;font-size:1.4em;color:#1f5f85;line-height:1.2}
.kp span{font-size:.75em;color:#666}
.flow{display:flex;flex-wrap:wrap;align-items:stretch;gap:.4em;margin:1em 0 1.2em;font-size:.8em}
.flow span{flex:1 1 130px;border:1px solid #cfd8de;border-radius:6px;padding:.5em .7em;background:#f7fafc;color:#555;line-height:1.35}
.flow span b{display:block;color:#222}
.flow i{align-self:center;font-style:normal;color:#1f5f85;font-weight:700}
.links a{display:inline-block;margin:.3em .5em .3em 0;padding:.45em 1em;border:1px solid #1f5f85;border-radius:6px;color:#1f5f85!important;text-decoration:none!important;font-size:.9em}
.links a:hover{background:#1f5f85;color:#fff!important}
.note{border-left:3px solid #1f5f85;background:#f7fafc;padding:.6em .9em;font-size:.85em;color:#444;margin:1em 0}
details{margin:.8em 0} summary{cursor:pointer;color:#1f5f85;font-weight:600}
@media (max-width:600px){.kp{grid-template-columns:repeat(2,1fr)}}
</style>

**Independent project · ESG risk analytics**

A tool that reads corporate sustainability reports the way a careful analyst would. It pulls out every environmental claim and figure, checks each quote against the source page, and scores the report on transparent greenwashing risk indicators. The results go into a dashboard where a person makes the final call.

<div class="kp">
<div><b>434</b><span>report pages parsed into cited chunks</span></div>
<div><b>598</b><span>claims extracted, 100% matched to the source page</span></div>
<div><b>11</b><span>risk indicators grounded in regulation and research</span></div>
<div><b>0.96</b><span>claim-type agreement across repeated LLM runs</span></div>
</div>

<div class="links"><a href="https://github.com/kjrathore/ESG_analyzer">View code on GitHub</a></div>

<div class="note">Company names are hidden on this page. The project is about building the tool, not about rating any organisation. It reports <b>risk signals for human review, not verdicts</b>.</div>

The Problem
======

Sustainability reports run to 60–100 pages, mix marketing with measurement, and are rarely read end to end. Regulators now treat misleading environmental claims as a legal risk: the EU's 2024 directive on empowering consumers for the green transition bans generic claims such as "eco-friendly" without proof, and offset-based "carbon neutral" claims. Analysts still review these documents by hand.

Two things make this hard to automate:

* **An LLM summary isn't evidence.** A model can paraphrase, merge or invent figures, so a risk score built on an unchecked summary can't be defended.
* **"Greenwashing" is not one thing.** Vague language, targets with no baseline, offset-backed neutrality claims, and intensity metrics that hide rising absolute emissions are different failure modes. A single opaque score blurs them together.

What I Built
======

<img src='/images/esg/web/pipeline.png' alt="Pipeline: data foundation (ingest, parse, DuckDB and hybrid search) feeding analysis (LLM extraction, scoring, dashboard, human review, evaluation)">
*The pipeline. Green stages are built; human labelling of a gold set (amber) is in progress.*

<div class="flow">
<span><b>Parse</b>PDF → pages, sections and tables in DuckDB; chunks never cross a page, so citations stay exact</span><i>→</i>
<span><b>Extract</b>LLM with a fixed schema returns claims and metrics, each with a verbatim quote</span><i>→</i>
<span><b>Verify</b>every quote is matched back to the page text; unmatched claims are excluded from scoring</span><i>→</i>
<span><b>Score</b>11 indicators → a weighted risk index, with an "insufficient evidence" state</span>
</div>

**Design choices that make the scores defensible:**

* **Grounding first.** Every claim carries a page number and a quote that must be found on that page (exact or ≥85% token match). All 598 claims used in scoring pass this check.
* **Transparent indicators, not a black box.** Each indicator measures one named behaviour (vagueness, missing target elements, offset dependence, intensity masking, internal inconsistency, assurance level and more). Each is grounded in a source such as the GHG Protocol, the TerraChoice "sins of greenwashing", ESMA guidance or the EU directive.
* **Abstain when evidence is thin.** An indicator resting on fewer than 3 observations shows as grey and is left out of the index rather than scored as zero.
* **Data engineering, not notebooks.** Layered DuckDB tables (raw → staging → marts), idempotent re-runs keyed on file hashes and parser version, a disk cache keyed by prompt version, and rate limiting to stay within a free-tier LLM quota (0.77M tokens for the full run).
* **Hybrid retrieval for the Q&A chat.** Keyword (BM25) and embedding search are fused with reciprocal rank fusion. The chat must cite a page for every answer and refuses when it has fewer than two sources.

Evaluating the Evaluator
======

A risk tool is only as credible as its checks, so I built three:

* **Pre-registered hypotheses.** Before computing any score I wrote down what certain indicators *should* show, based on facts stated in the reports. 5 of 6 held. The miss was my hypothesis being wrong, not the pipeline: the report did state a limited-assurance engagement. It stays on record with an outcome note instead of being quietly edited.
* **Run-to-run stability.** Re-extracting sampled batches with the cache off gives 0.74 claim-set agreement and 0.96 claim-type agreement on matched claims.
* **Human review loop.** A review queue in the dashboard collects labels on a fixed random sample, which measure extraction precision and recall.

**What reading the outputs caught.** Several bugs were invisible to unit tests and only showed up when I checked scores against the source pages:

* A stated "62% reduction" was recorded as +62%.
* A sub-category line (such as business travel) was standing in for total emissions.
* Sibling line items in a table were being flagged as contradicting each other.

Each fix is now encoded as a rule with a regression test, and the remaining weak spots are documented as limitations.

The Dashboard
======

<img src='/images/esg/web/dashboard_overview.jpg' alt="Dashboard overview: KPI tiles, risk index by company and indicator heatmap">
*Portfolio overview (anonymised). The risk index by company, coloured by sector, and the heatmap show which indicators drive it; grey cells mean not enough evidence. Weight sliders re-rank the index live.*

<details markdown="1">
<summary>More: company drill-down and the component-level architecture</summary>

<img src='/images/esg/web/dashboard_drilldown.jpg' alt="Company drill-down: risk per indicator with insufficient-evidence states">
*Drill-down for one company. Each bar opens to the claims behind it, shown on the PDF page with the quote highlighted.*

<img src='/images/esg/web/pipeline_components.png' alt="Component-level architecture of the pipeline">
*Component view: modules, DuckDB layers, retrieval, extraction, scoring, evaluation and dashboard.*

</details>

Other pages: a claim explorer with filters, metrics and trends, peer comparison, a cited Q&A chat over the reports, and a methodology page.

Tech Stack
======

Python · DuckDB · PyMuPDF · Gemini (structured output via LangChain) · LangGraph · ChromaDB + MiniLM embeddings · Streamlit · Altair · pytest · uv
