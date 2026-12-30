---
title: "C-Star: Predicting Unresolved Variables in Dynamical Systems"
collection: projects
type: "Graduate Research"
permalink: /projects/c_star
date: 2024-10-03
location: "Corvallis, OR, USA"
order: 6
group: sciml
tagline: "Graduate research · NSF-funded"
excerpt: "Hybrid models that detect the hidden driver of an ecosystem collapse from population data alone, before the tipping point."
thumb: "/images/project_tiles/c_star.jpg"
share_image: "/images/share/c_star.jpg"
---

<style>
.kp{display:grid;grid-template-columns:repeat(4,1fr);gap:.8em;margin:1em 0 1.6em}
.kp div{border:1px solid #e3e6e8;border-radius:8px;padding:.7em .6em;text-align:center}
.kp b{display:block;font-size:1.05em;color:#1f5f85;line-height:1.2}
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

**Graduate research · Oregon State University · NSF-funded**

A scientific machine learning method that uncovers the hidden driver of an ecosystem collapse, such as illegal or unreported harvest, from routine population data alone, and warns before the tipping point.

<img src="/images/CStar_CoverImage_web.jpg" alt="C-Star cover image" style="width:100%;border-radius:6px">

<div class="kp">
<div><b>Hidden driver</b><span>estimated from observable data only</span></div>
<div><b>Early warning</b><span>before the regime shift happens</span></div>
<div><b>Less data</b><span>than conventional forecasting methods</span></div>
<div><b>Interpretable</b><span>shows why, not just what</span></div>
</div>

<div class="links"><a href="https://ecoevorxiv.org/repository/view/11165/">Read the paper</a><a href="https://github.com/kjrathore/C_Star">View code on GitHub</a></div>

The Problem
======

Fisheries crash and wildlife populations collapse suddenly, often driven by forces nobody records, like poaching or unreported fishing. Standard forecasting needs every important variable observed, but the most important one is often hidden.

What I Built
======

<div class="flow">
<span><b>Observed data</b>population counts over time</span><i>→</i>
<span><b>Universal Dynamic Equation</b>known ecology + neural network for the unknown</span><i>→</i>
<span><b>Hidden driver</b>estimated harvest rate over time</span><i>→</i>
<span><b>Early warning</b>timing of the coming regime shift</span>
</div>

* **Hybrid model:** the neural network sits *inside* a mechanistic ecological model, so it learns only what the known science can't explain and stays interpretable.
* **Tested on a hidden-harvest scenario:** population density is observed, but the slowly rising harvest rate driving collapse is not.

Results
======

Compared with alternative forecasting methods, the UDE approach:

* identified changes in the hidden parameter more accurately across all system regimes;
* gave reliable early warning of the impending regime shift;
* forecast better in the short term with less data;
* stayed robust during rapid transitions between stable states.

**Beyond ecology:** the same problem, sudden transitions driven by unobserved forces, appears in climate tipping points, disease outbreaks and infrastructure degradation.

Tech Stack
======

Julia · Universal Differential Equations / scientific machine learning · state-space modeling

---

*Rathore, K. J., Buckner, J. H., Meunier, Z. D., Arroyo Esquivel, J., & Watson, J. R. (2025). Predicting Unobserved Driver of Regime Shifts in Social-Ecological Systems with Universal Dynamic Equations. Supported by NSF awards #2233982 and #2233983.*
