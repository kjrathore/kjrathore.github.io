---
title: "W2J: Porting a 40-Year-Old Fortran Reservoir Model to Julia"
collection: projects
type: "Independent Software Engineering Project"
permalink: /projects/w2j
date: 2026-08-01
order: 4
group: sciml
tagline: "Independent project · Software engineering"
excerpt: "A ~45,000-line Fortran reservoir model rebuilt in Julia for parallel, differentiable simulation, with 498/498 tests passing."
thumb: "/images/project_tiles/w2j.jpg"
share_image: "/images/share/w2j.jpg"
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

**Independent software engineering project · ongoing**

A from-scratch Julia rebuild of CE-QUAL-W2, the ~45,000-line Fortran reservoir model USACE has used since the 1980s, redesigned for multi-core parallelism and gradient-based calibration.

<div class="kp">
<div><b>~45,000</b><span>lines of Fortran read and traced</span></div>
<div><b>498/498</b><span>tests passing at 1 and 4 threads</span></div>
<div><b>2.7 s</b><span>per simulated year (26,208 steps)</span></div>
<div><b>1e-16</b><span>heat conservation error, down from 24% loss</span></div>
</div>

<div class="links"><a href="https://github.com/kjrathore/CE-QUAL-W2_JULIA">View code on GitHub</a></div>

The Problem
======

Fortran models like this run water and infrastructure decisions across government and research, and share three limits:

* **No parallelism:** thousands of independent solves run single-threaded.
* **No differentiability:** dozens of rate coefficients are calibrated by hand.
* **Tangled code:** the water-quality math for ~70 processes is entangled with grid indexing.

What I Built
======

* **Source-traced port:** every module maps to a specific Fortran file and line range. Tracing the source revealed a hidden cross-module sequencing dependency that documentation alone would have missed.
* **Flagged simplifications:** terms that depend on modules not yet built are zeroed and documented in code, never silently approximated.
* **Tests that can fail:** a full simulated year with zero flow must stay stable to < 1e-9, and total heat must be conserved to machine precision.

<img src='/images/w2j-architecture.png' alt="W2J module architecture">
*Read bottom-to-top like a water column. Green = validated against real data; amber = core formulas with flagged stubs; grey = not started.*

Two Bugs I Caught
======

**Threading made it 3.6× slower.** Output was correct and tests passed, but timing showed thread-spawn overhead outweighed the work on small grids. A size-adaptive `parallel_foreach`, which only threads above a benchmarked threshold, restored parity or better at every thread count.

| Threads | Naive threading | After fix |
|---|---|---|
| 1 | 0.136 ms/step | 0.14 ms/step |
| 8 | 0.484 ms/step | 0.20 ms/step |

**Heat leaked through the boundaries.** Under pure diffusion, total heat should stay constant. Instead ~24% leaked over 3,000 steps, because diffusivity coupled active layers to phantom cells above the surface and below the bed. After the fix, conservation holds to ~1e-16 per step (~1e-13 over 3,000 steps).

Tech Stack
======

Julia 1.11 · Threads.jl with size-adaptive dispatch · custom Thomas-algorithm tridiagonal solver · Enzyme.jl planned for gradient-based calibration · Excel→YAML control-file converter

---

*Ongoing: validated against real Detroit Reservoir (Oregon) data. Water-quality kinetics, meteorology forcing and a full comparison against Fortran reference output are still ahead.*
