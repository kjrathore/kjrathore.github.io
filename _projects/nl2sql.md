---
title: "NL2SQL: LLM-Powered Natural Language to Database Query Engine"
collection: projects
type: "Industry Project"
permalink: /projects/nl2sql
# venue: "Seagate Technology LLC"
date: 2023-08-01
order: 1
group: ai
tagline: "Industry · Seagate Technology"
excerpt: "Plain-English questions to SQL with a multi-stage LLM pipeline: 91% accuracy, answers in under 3 seconds instead of days."
thumb: "/images/project_tiles/nl2sql.jpg"
share_image: "/images/share/nl2sql.jpg"
---

<style>
.nl-kpis{display:grid;grid-template-columns:repeat(4,1fr);gap:.8em;margin:1em 0 1.6em}
.nl-kpis div{border:1px solid #e3e6e8;border-radius:8px;padding:.7em .8em;text-align:center}
.nl-kpis b{display:block;font-size:1.5em;color:#1f5f85;line-height:1.2}
.nl-kpis span{font-size:.75em;color:#666}
@media (max-width:600px){.nl-kpis{grid-template-columns:repeat(2,1fr)}}
.nl-flow{display:flex;flex-wrap:wrap;align-items:center;gap:.4em;margin:1em 0 1.4em;font-size:.78em}
.nl-flow span{border:1px solid #cfd8de;border-radius:6px;padding:.4em .6em;background:#f7fafc;color:#555;line-height:1.3}
.nl-flow span b{display:block;color:#222;font-size:1.05em}
.nl-flow .nl-val{border-color:#1f5f85}
.nl-flow i{font-style:normal;color:#1f5f85;font-weight:700}
details{margin:.8em 0} summary{cursor:pointer;color:#1f5f85;font-weight:600}
</style>

**Seagate Technology · AI/ML Internship · Summer 2023**

An LLM pipeline that lets anyone query enterprise databases in plain English. No SQL needed.

<div class="nl-kpis">
<div><b>91%</b><span>query accuracy</span></div>
<div><b>&lt; 3 s</b><span>vs. 2–5 days via tickets</span></div>
<div><b>&lt; 4%</b><span>error rate, down from ~15%</span></div>
<div><b>0</b><span>SQL skill required</span></div>
</div>

The Problem
======

Only a small fraction of employees can write SQL. Everyone else either wrote brittle ad-hoc queries or filed tickets and waited days for the data team.

What I Built
======

A layered pipeline, not a single LLM call. Each stage handles a specific failure mode.

<div class="nl-flow">
<span>Question</span><i>→</i><span><b>Intent filter</b>queryable / ambiguous / out of scope</span><i>→</i><span><b>Schema loader</b>only relevant tables</span><i>→</i><span><b>Prompt engine</b>few-shot by query type</span><i>→</i><span><b>LLM</b>candidate SQL</span><i>→</i><span class="nl-val"><b>Validator</b>AST + schema check<br>↺ retry with error on fail</span><i>→</i><span><b>Executor</b>results</span>
</div>

**What moved accuracy from ~60% to 91%:**

* **Selective schema injection:** load only the relevant tables and columns into the prompt, which cut hallucinated column references by over 70%.
* **Dynamic few-shot selection:** classify the question (lookup, aggregation, join, time-series, comparison) and load 3–5 examples of that type.
* **Guardrails:** block destructive statements (DROP, DELETE, UPDATE, DDL) and enforce readable patterns such as CTEs over nested subqueries.
* **Validation feedback loop:** SQL that fails the AST parse or schema check is sent back with the error for a second pass, recovering ~60% of first-pass failures.
* **Intent filter:** vague questions ("How are we doing?") get a clarification prompt before any LLM call, so no wasted calls and no made-up SQL.

Example
======

**Natural Language Input:**
> *"What's the average yield rate per production line for drives that passed final inspection last month?"*

**Generated SQL:**
```sql
SELECT 
    pl.line_id,
    pl.line_name,
    ROUND(AVG(pr.yield_rate), 2)  AS avg_yield_rate,
    COUNT(*)                       AS total_units_passed
FROM production_runs pr
JOIN production_lines    pl ON pr.line_id       = pl.line_id
JOIN inspection_results  ir ON pr.run_id        = ir.run_id
WHERE ir.status = 'PASSED'
  AND ir.inspection_date >= DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month')
  AND ir.inspection_date <  DATE_TRUNC('month', CURRENT_DATE)
GROUP BY pl.line_id, pl.line_name
ORDER BY avg_yield_rate DESC;
```

<details markdown="1">
<summary>More examples: a simple lookup and a multi-table CTE query</summary>

### Simple lookup

**Natural Language Input:**
> *"Show me all products manufactured in Q3 2023"*

**Generated SQL:**
```sql
SELECT 
    p.product_id, 
    p.product_name, 
    p.category, 
    p.manufacture_date
FROM products p
WHERE p.manufacture_date BETWEEN '2023-07-01' AND '2023-09-30'
ORDER BY p.manufacture_date DESC;
```

### Multi-table analytical query with CTEs

**Natural Language Input:**
> *"Compare defect rates between the two highest-volume facilities this quarter, broken down by defect category"*

**Generated SQL:**
```sql
WITH facility_volumes AS (
    SELECT 
        f.facility_id,
        f.facility_name,
        COUNT(*) AS total_units
    FROM production_runs pr
    JOIN facilities f ON pr.facility_id = f.facility_id
    WHERE pr.run_date >= DATE_TRUNC('quarter', CURRENT_DATE)
    GROUP BY f.facility_id, f.facility_name
    ORDER BY total_units DESC
    LIMIT 2
),
defect_summary AS (
    SELECT 
        pr.facility_id,
        dc.category_name,
        COUNT(*)                                                        AS defect_count,
        COUNT(*) * 100.0 / COUNT(*) OVER(PARTITION BY pr.facility_id)  AS defect_rate_pct
    FROM defects d
    JOIN defect_categories dc  ON d.category_id  = dc.category_id
    JOIN production_runs   pr  ON d.run_id       = pr.run_id
    WHERE pr.run_date >= DATE_TRUNC('quarter', CURRENT_DATE)
      AND pr.facility_id IN (SELECT facility_id FROM facility_volumes)
    GROUP BY pr.facility_id, dc.category_name
)
SELECT 
    fv.facility_name,
    ds.category_name,
    ds.defect_count,
    ROUND(ds.defect_rate_pct, 2) AS defect_rate_pct
FROM defect_summary ds
JOIN facility_volumes fv ON ds.facility_id = fv.facility_id
ORDER BY fv.facility_name, ds.defect_rate_pct DESC;
```

</details>

Tech Stack
======

Python · FastAPI · OpenAI API (GPT-3.5 / GPT-4) with multi-stage prompt chaining · AST-based SQL validation · Apache Airflow (schema refresh and scheduling) · PostgreSQL with a multi-database abstraction layer

---

*Examples are representative of the query types and complexity the system handled. The code is proprietary to Seagate.*
