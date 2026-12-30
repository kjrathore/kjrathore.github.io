---
title: "CatRisk: Simulating Hurricane Risk to Price Insurance Losses"
category: "Climate & Catastrophe Risk Analytics"
skills: [Python, High-Performance Computing, PyArrow Parquet, Extreme Value Theory, Solvency Stress Testing]
image: "https://kjrathore.github.io/images/catrisk/portfolio_spatial_accumulation.png"
date: 2026-06-22
summary: "An enterprise-scale probabilistic catastrophe model that turns 170 years of NOAA storm data and US economic data into a 10,000-year hurricane loss simulation — pricing insurance risk down to the individual property."
order: 3
group: sciml
tagline: "Independent project · Catastrophe risk"
excerpt: "A 10,000-year hurricane simulation that prices insured losses on a $39.01B property portfolio, engineered to run in 50 MB of RAM."
thumb: "/images/project_tiles/catrisk.jpg"
share_image: "/images/share/catrisk.jpg"
---

<style>
.kp{display:grid;grid-template-columns:repeat(4,1fr);gap:.8em;margin:1em 0 1.6em}
.kp div{border:1px solid #e3e6e8;border-radius:8px;padding:.7em .6em;text-align:center}
.kp b{display:block;font-size:1.4em;color:#1f5f85;line-height:1.2}
.kp span{font-size:.75em;color:#666}
.flow{display:flex;flex-wrap:wrap;align-items:stretch;gap:.4em;margin:1em 0 1.2em;font-size:.8em}
.flow span{flex:1 1 140px;border:1px solid #cfd8de;border-radius:6px;padding:.5em .7em;background:#f7fafc;color:#555;line-height:1.35}
.flow span b{display:block;color:#222}
.flow i{align-self:center;font-style:normal;color:#1f5f85;font-weight:700}
.links a{display:inline-block;margin:.3em .5em .3em 0;padding:.45em 1em;border:1px solid #1f5f85;border-radius:6px;color:#1f5f85!important;text-decoration:none!important;font-size:.9em}
.links a:hover{background:#1f5f85;color:#fff!important}
details{margin:.8em 0} summary{cursor:pointer;color:#1f5f85;font-weight:600}
@media (max-width:600px){.kp{grid-template-columns:repeat(2,1fr)}}
</style>

**Independent project · Climate & catastrophe risk analytics**

A probabilistic catastrophe model, the same class of system as Verisk/AIR and Moody's RMS, that simulates 10,000 years of hurricanes against a coastal property portfolio and prices the insured losses.

<div class="kp">
<div><b>10,000 yr</b><span>stochastic storm catalog from 170 yrs of NOAA data</span></div>
<div><b>$39.01B</b><span>insured value across 10,000 properties</span></div>
<div><b>500M+</b><span>event–property interactions</span></div>
<div><b>50 MB</b><span>peak RAM, down from a multi-GB crash</span></div>
</div>

<div class="links"><a href="https://github.com/kjrathore/CatRisk_HurricanLoss">View code on GitHub</a><a href="https://doi.org/10.31223/X5DV48">Preprint (EarthArXiv)</a><a href="https://theprimary.com/science/2026-12-05/cyclone-parcel-risk-models">Featured in Primary</a></div>

The Problem
======

Insurers price hurricane risk on roughly 50 years of reliable storm data. That's too short to know what a 1-in-500-year storm looks like, and climate change makes the record less representative. Under-pricing that tail is how insurers go insolvent.

<img src='/images/catrisk/web/geospatial_real_map.jpg' alt="170 years of North Atlantic hurricane tracks">
*170 years of North Atlantic hurricane tracks (NOAA HURDAT2), the data the simulation is built on.*

What I Built
======

Four linked stages, the standard cat-modeling architecture:

<div class="flow">
<span><b>Hazard</b>Weibull fit to storm intensities (MLE), simulating thousands of years incl. unobserved Cat 5s</span><i>→</i>
<span><b>Exposure</b>synthetic portfolio placed by NOAA county GDP across high-hazard coastal counties</span><i>→</i>
<span><b>Vulnerability</b>wind speed → damage % via log-normal fragility curves per construction class</span><i>→</i>
<span><b>Financial</b>deductibles and limits → insured loss, AAL and Tail VaR</span>
</div>

**The engineering problem:** 500M+ event–asset rows crashed every naive pandas pipeline (`Unable to allocate 3.73 GiB`). I treated it as a data engineering problem:

* **Streamed, never loaded:** PyArrow `iter_batches()` processes 5M-row chunks to disk, keeping RAM flat under 50 MB.
* **Columnar storage:** Parquet + Snappy cut storage from 1.5 GB to 120 MB with no precision loss.
* **Vectorized math:** `np.where` / `np.maximum` replaced `iterrows()` loops.

Results
======

<img src='/images/catrisk/web/exceedance_probability_curve.png' alt="Exceedance probability curve">
*How much capital an insurer needs to survive a 1-in-100 or 1-in-500-year storm.*

| Return Period | Insured Loss |
|---|---|
| 1-in-10 years | $176.6M |
| 1-in-20 years | $654.1M |
| 1-in-50 years | $1.96B |
| 1-in-100 years (solvency benchmark) | $3.15B |
| 1-in-250 years | $5.83B |
| 1-in-500 years (ruin boundary) | $8.04B |

<details markdown="1">
<summary>More results: where losses concentrate, losses by construction type, and the storm trend</summary>

<img src='/images/catrisk/web/portfolio_spatial_accumulation.jpg' alt="Portfolio loss concentration map">
*Insured loss accumulation across the portfolio. Bubble size is property value; color is simulated lifetime loss.*

<img src='/images/catrisk/web/loss_composition_by_construction.png' alt="Loss composition by construction type">
*Wood-frame residential absorbs disproportionate damage relative to reinforced-concrete commercial, as wind engineering predicts.*

<img src='/images/catrisk/web/historical_frequency_trend.png' alt="Historical hurricane frequency trend">
*Storm counts have risen over the record, partly from better satellite detection since the 1970s. This short, shifting record is why simulation beats simple averaging.*

</details>

Tech Stack
======

Python · NumPy · pandas · SciPy · PyArrow / Parquet · Matplotlib / Seaborn · NOAA HURDAT2 & ENOW data
