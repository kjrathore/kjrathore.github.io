---
title: "Hybrid HAB: Digital Twins for Predicting Harmful Algal Blooms"
collection: projects
type: "Graduate Research"
permalink: /projects/hybrid_hab
date: 2024-01-01
location: "Corvallis, OR, USA"
order: 5
group: sciml
tagline: "Graduate research · USACE-funded"
excerpt: "Digital twins that predict harmful algal blooms in reservoirs by coupling process-based models with machine learning."
thumb: "/images/project_tiles/habs.jpg"
share_image: "/images/share/habs.jpg"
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

**Graduate research · Oregon State University · Funded by the U.S. Army Corps of Engineers**

Digital twins of reservoirs that predict harmful algal blooms before they happen, by coupling process-based watershed and hydrodynamic models with machine learning.

<img src='/images/Lake-Erie-harmful-algal-blooms.jpg' alt="Harmful algal bloom in Lake Erie" style="width:100%;max-height:300px;object-fit:cover;border-radius:6px">

<div class="links"><a href="https://doi.org/10.1016/j.envsoft.2026.107219">Read the paper (Environmental Modelling &amp; Software)</a></div>

<div class="kp">
<div><b>USACE</b><span>funded research</span></div>
<div><b>3 models</b><span>watershed + hydrodynamic + ML</span></div>
<div><b>Early warning</b><span>days to weeks ahead</span></div>
<div><b>What-if</b><span>scenario testing for managers</span></div>
</div>

The Problem
======

Harmful algal blooms poison drinking water, kill fish and close lakes. In 2014 a bloom in Lake Erie left half a million people in Toledo, Ohio without safe water. Blooms are usually detected only after they start, when it's too late to prevent the damage.

What I Built
======

<div class="flow">
<span><b>Watershed model</b>how nutrients flow from land into the reservoir</span><i>→</i>
<span><b>Hydrodynamic model</b>water movement, temperature and mixing</span><i>→</i>
<span><b>Machine learning</b>patterns the process models miss</span><i>→</i>
<span><b>Bloom forecast</b>early warnings and scenarios</span>
</div>

* **A digital twin per reservoir:** each model is tailored to one water body's characteristics rather than averaged across many.
* **Process + data:** mechanistic models keep predictions physically grounded; machine learning captures the interactions they miss.
* **Scenario testing:** managers can ask "what if we cut nutrient inputs by 30%?" or "how do flow changes affect bloom risk?" before acting.

Why It Matters
======

* **Safer drinking water:** treatment plants can adjust before toxins reach intake pipes.
* **Lower costs:** prevention is far cheaper than emergency response.
* **Climate resilience:** blooms are becoming more frequent as water warms, and the models show which interventions work.

Publication
======

**[Integrating Process-Based Watershed and Hydrodynamic Models with Machine Learning for Harmful Algal Bloom Prediction in Reservoirs](https://doi.org/10.1016/j.envsoft.2026.107219)**  
Rathore, Woodill, Ryder & Watson · *Environmental Modelling & Software*, vol. 208, 107219

Related: [W2J](/projects/w2j), a Julia rebuild of the CE-QUAL-W2 reservoir model.

---

*PI: Dr. James Watson, College of Earth, Ocean, and Atmospheric Sciences, Oregon State University.*
