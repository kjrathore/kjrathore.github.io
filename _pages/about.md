---
permalink: /
title: "About me"
og_title: "Kunal Rathore — Applied AI Scientist"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---


<style>
.chaos{display:flex;align-items:center;gap:1.2em;margin:.4em 0 1.4em;padding:.8em 1em;border-left:4px solid #1f5f85;background:#f6f9fb;border-radius:0 8px 8px 0}
.chaos img{flex:0 0 150px;width:150px;margin:0}
.chaos p{margin:0;font-size:1.05em;font-style:italic;font-weight:600;line-height:1.45;color:#2b3a45}
.chaos small{display:block;margin-top:.35em;font-size:.72em;font-style:normal;font-weight:normal;color:#777}
@media (max-width:600px){.chaos{flex-direction:column;align-items:flex-start}.chaos img{width:120px}}
</style>

<div class="chaos">
<img src="/images/lorenz_attractor.svg" alt="Lorenz attractor, the butterfly-shaped chaotic system">
<p>"Life is like a <a href="https://en.wikipedia.org/wiki/Chaos_theory" target="_blank">chaotic system</a>, where you might need to find another basin of attractor to keep the system in equilibrium."<small>The Lorenz attractor: the butterfly behind the "butterfly effect".</small></p>
</div>


I'm Kunal Rathore, an Applied AI Scientist with a PhD in Environmental Sciences and Applied AI from [Oregon State University](https://oregonstate.edu/). I build hybrid models that combine process-based science with machine learning, for water quality, ecosystems and climate risk.

**Now:** Postdoctoral Scholar at OSU's [SEA Lab](https://jrwatson.ceoas.oregonstate.edu/about/) with Prof. James Watson (wind farms & fisheries) · Senior Data Scientist at Cetocean  
**Before:** Production ML at [Seagate Technology](https://www.seagate.com/) and [Persistent Systems](https://www.persistent.com/)  
**Focus:** Scientific ML · Generative AI & LLMs · Explainable AI · Computer Vision

<style>
.hp-head{display:flex;justify-content:space-between;align-items:baseline;margin:1.6em 0 .7em}
.hp-head b{font-size:1.1em}
.hp{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:56px;margin:0 0 2em}
.hp a{display:flex;flex-direction:column;padding:24px 38px;border:1px solid #e3e6e8;border-radius:8px;overflow:hidden;background:#fff;color:inherit!important;text-decoration:none!important;transition:border-color .15s,box-shadow .15s}
.hp a:hover,.hp a:focus-visible{border-color:#1f5f85;box-shadow:0 3px 12px rgba(31,95,133,.18)}
.hp img{display:block;width:100%;aspect-ratio:4/3;object-fit:cover;margin:0;border-radius:6px}
.hp span{display:block}
.hp .hp-tag{padding-top:11px;font-size:.65em;color:#1f5f85;font-weight:600}
.hp .hp-name{font-size:1.02em;font-weight:700;line-height:1.25;color:#2b3a45;margin:.15em 0}
.hp .hp-sub{font-size:.76em;line-height:1.4;color:#555}
@media (max-width:768px){.hp{gap:28px}.hp a{padding:18px}}
@media (max-width:480px){.hp{gap:16px}.hp a{padding:9px}}
</style>

<div class="hp-head"><b>Scientific ML</b><a href="/projects/">View all →</a></div>

{% assign projects = site.projects | sort: "order" %}
<div class="hp">
{% for post in projects %}{% if post.group == "sciml" %}{% assign parts = post.title | split: ": " %}<a href="{{ post.url }}"><img src="{{ post.thumb }}" alt="" loading="lazy"><span class="hp-tag">{{ post.tagline }}</span><span class="hp-name">{{ parts[0] }}</span><span class="hp-sub">{{ parts[1] }}</span></a>{% endif %}
{% endfor %}</div>

<div class="hp-head"><b>AI/ML Engineering</b></div>

<div class="hp">
{% for post in projects %}{% if post.group == "ai" %}{% assign parts = post.title | split: ": " %}<a href="{{ post.url }}"><img src="{{ post.thumb }}" alt="" loading="lazy"><span class="hp-tag">{{ post.tagline }}</span><span class="hp-name">{{ parts[0] }}</span><span class="hp-sub">{{ parts[1] }}</span></a>{% endif %}
{% endfor %}</div>

Open to collaborations. Feel free to connect.


<style>
.ct{margin:1.8em 0 .5em}
.ct h4{margin:0 0 .8em;font-size:.8em;letter-spacing:.08em;text-transform:uppercase;color:#1f5f85}
.ct ol{list-style:none;margin:0;padding:0 0 0 22px;position:relative}
.ct ol::before{content:"";position:absolute;left:6px;top:8px;bottom:8px;width:2px;background:#d5dde3}
.ct li{position:relative;margin:0 0 1em;padding:0}
.ct li:last-child{margin-bottom:0}
.ct li::before{content:"";position:absolute;left:-22px;top:3px;width:10px;height:10px;border-radius:50%;background:#fff;border:2px solid #1f5f85}
.ct li.now::before{background:#1f5f85}
.ct b{display:block;font-size:.72em;color:#1f5f85;letter-spacing:.03em}
.ct strong{display:block;font-size:.82em;line-height:1.25;margin:.1em 0}
.ct span{display:block;font-size:.7em;color:#666;line-height:1.3}
@media (min-width:1200px){
 .page__content{position:relative}
 .ct{position:absolute;top:0;left:calc(100% + 2.5%);width:24%;margin:0}
}
</style>

<aside class="ct">
<h4>Career path</h4>
<ol>
<li class="now"><b>2026–now</b><strong>Cetocean</strong><span>Senior Data Scientist</span></li>
<li class="now"><b>2026–now</b><strong>Oregon State University</strong><span>Postdoctoral Scholar</span></li>
<li><b>2023</b><strong>Seagate Technology</strong><span>AI/ML Intern, LLM pipelines</span></li>
<li><b>2022–2026</b><strong>Oregon State University</strong><span>PhD, research &amp; teaching assistant</span></li>
<li><b>2019–2021</b><strong>Persistent Systems</strong><span>ML Intern → Senior ML Engineer</span></li>
</ol>
</aside>
