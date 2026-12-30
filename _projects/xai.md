---
title: "GEPC: Making AI Decisions Understandable Through Part-Based Explanations"
collection: projects
type: "Graduate Research"
permalink: /projects/gepc
date: 2024-01-01
location: "Corvallis, OR, USA"
order: 7
group: ai
tagline: "Graduate research · IJCAI 2024 XAI"
excerpt: "Part-based explanations of image classifiers: 84.28% label-transfer accuracy with 85% less annotation."
thumb: "/images/project_tiles/xai.jpg"
share_image: "/images/share/xai.jpg"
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

**Graduate research · Oregon State University · IJCAI 2024 XAI Workshop**

A method that explains what an image classifier looks at in human terms ("it recognizes this bird by its head, wing and beak together") while needing part labels on only 15% of images.

<img src='/images/Painted_bunting_correspond.png' alt="Part labels transferred between bird images">

<div class="kp">
<div><b>84.28%</b><span>part-label transfer accuracy, 158 ImageNet classes</span></div>
<div><b>85%</b><span>less annotation effort</span></div>
<div><b>70–95%</b><span>of test images covered by a few rules per class</span></div>
<div><b>Post-hoc</b><span>no retraining; works on ResNet, DenseNet, VGG19</span></div>
</div>

<div class="links"><a href="https://arxiv.org/html/2509.15393v1">Read the paper</a></div>

The Problem
======

Teams deploying image models need to know *why* a model decides, to catch it relying on the wrong signals. Saliency maps show pixels but not meaning, and concept-based explanations need thousands of hand-labeled images per class.

What I Built
======

<div class="flow">
<span><b>Label 15%</b>annotate object parts on a small sample</span><i>→</i>
<span><b>Match</b>find similar images using the model's own features</span><i>→</i>
<span><b>Transfer</b>carry part labels over via semantic correspondence</span><i>→</i>
<span><b>Explain</b>combine per-image explanations into global rules</span>
</div>

* **Post-hoc and model-agnostic:** uses features the classifier already learned, with no extra training.
* **Readable output:** rules in terms of parts and their relationships, such as "car body above wheels, windshield next to hood".
* **Debugging tool:** reveals when a model relies on the background or spurious cues instead of the object.

Results
======

* **84.28%** average part-label transfer accuracy across 158 ImageNet categories.
* Validated on **Stanford Cars** (196 classes), **CUB-200 Birds** (200 species) and **ImageNet**.
* Global explanations cover **70–95%** of test images with a handful of rules per class.

Tech Stack
======

Python · CNN classifiers (ResNet, DenseNet, VGG19) · gradient-weighted features · Hyperpixel Flow semantic correspondence · greedy set cover for rule synthesis

---

*Rathore, K., & Tadepalli, P. Generating Part-Based Global Explanations via Correspondence. IJCAI 2024 Workshop on Explainable AI.*
