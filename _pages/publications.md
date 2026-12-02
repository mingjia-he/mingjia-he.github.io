---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 2
---
<!-- _pages/publications.md
     Topics are set per entry in _bibliography/papers.bib via `topic={...}`.
     Labels (keyword chips) via `labels={A, B}`, awards via `award={...}`. -->
<div class="research-overview">
  <h2 class="ro-heading">Research Overview</h2>

  <div class="ro-vision">
    <span class="ro-vision-label">Long-term vision</span>
    <p>Develop mathematical and computational foundations for intelligent multi-agent systems that learn, adapt, and coordinate efficiently, fairly, and safely in complex real-world environments.</p>
  </div>

  <div class="ro-grid ro-grid-3">
    <div class="ro-card">
      <div class="ro-body">
        <span class="ro-num">01</span>
        <h3 class="ro-title">Strategic Interactions and Multi-Agent Coordination</h3>
        <p>I develop game-theoretic methods and incentive mechanisms that align individual objectives with collective outcomes, with applications to networked infrastructure and autonomous mobility systems.</p>
        <div class="ro-themes"><span class="ro-themes-label">Themes</span><a href="#theme-cooperation">Cooperation and Mechanism Design <i class="fa-solid fa-arrow-down"></i></a><a href="#theme-hierarchical">Hierarchical Decision-Making <i class="fa-solid fa-arrow-down"></i></a></div>
        <div class="ro-links"><span class="ro-themes-label">Selected work</span><a href="#He2025CDC">CDC 2025</a><a href="#He2025">ACC 2025</a><a href="#He2026TNSE">TNSE preprint</a></div>
      </div>
    </div>

    <div class="ro-card">
      <div class="ro-body">
        <span class="ro-num">02</span>
        <h3 class="ro-title">Learning, Optimization and Decision-Making</h3>
        <p>I develop learning and optimization methods for adaptive decision-making under uncertainty, alongside computational frameworks for evaluating efficiency, fairness, and safety in multi-agent systems.</p>
        <div class="ro-themes"><span class="ro-themes-label">Themes</span><a href="#theme-hierarchical">Feedback Control <i class="fa-solid fa-arrow-down"></i></a><a href="#theme-welfarist">Welfarist Control Design <i class="fa-solid fa-arrow-down"></i></a></div>
        <div class="ro-links"><span class="ro-themes-label">Selected work</span><a href="#He2026TCNS">TCNS preprint</a><a href="#He2026ECC">ECC 2026</a><a href="#Shilov2026IFAC">IFAC 2026</a></div>
      </div>
    </div>

    <div class="ro-card">
      <div class="ro-body">
        <span class="ro-num">03</span>
        <h3 class="ro-title">Urban Intelligence and Data Science</h3>
        <p>I leverage large-scale urban data, predictive analytics, and behavioral modeling to understand human mobility and inform the design and operation of smart cities.</p>
        <div class="ro-themes"><span class="ro-themes-label">Themes</span><a href="#theme-planning">Data-Driven Planning <i class="fa-solid fa-arrow-down"></i></a><a href="#theme-behavior">Travel Behavior <i class="fa-solid fa-arrow-down"></i></a></div>
        <div class="ro-links"><span class="ro-themes-label">Selected work</span><a href="#He2025STPM">TRR 2025</a><a href="#He2023">TR-D 2023</a><a href="#Ma2025TRD">TR-D 2025</a></div>
      </div>
    </div>
  </div>
</div>

<div class="publications">

<h2 class="pub-topic" id="theme-hierarchical">Hierarchical Decision-Making and Feedback Control in Mobility Systems</h2>
<p class="pub-topic-desc">When authorities, competing operators, and travelers decide at different levels, how can policy steer the resulting equilibria without modeling and differentiating through each level’s response?</p>
{% bibliography -f {{ site.scholar.bibliography }} --group_by none --query @*[topic=hierarchical]* %}

<h2 class="pub-topic" id="theme-cooperation">Cooperation and Mechanism Design in Networked Infrastructure Planning</h2>
<p class="pub-topic-desc">How can self-interested regions and operators be brought to co-invest in shared infrastructure, and how should the gains be divided so that cooperation is efficient, stable, and fair?</p>
{% bibliography -f {{ site.scholar.bibliography }} --group_by none --query @*[topic=cooperation]* %}

<h2 class="pub-topic" id="theme-welfarist">Welfarist Control Design</h2>
<p class="pub-topic-desc">How should the efficiency and fairness of a multi-agent system be measured, and then optimized, when its participants’ costs cannot be compared on a common scale?</p>
{% bibliography -f {{ site.scholar.bibliography }} --group_by none --query @*[topic=welfarist]* %}

<h2 class="pub-topic" id="theme-planning">Data-Driven Planning and Operation of Mobility Systems</h2>
<p class="pub-topic-desc">How can user behavior models, derived from large-scale mobility data, be effectively integrated into strategic decisions regarding infrastructure placement and service operations?</p>
{% bibliography -f {{ site.scholar.bibliography }} --group_by none --query @*[topic=planning]* %}

<h2 class="pub-topic" id="theme-behavior">Travel Behavior and Demand Modeling</h2>
<p class="pub-topic-desc">What drives travelers’ choices regarding transport modes, vehicles, and services, and how do these preferences vary geographically, evolve over time, and adapt to system disruptions?</p>
{% bibliography -f {{ site.scholar.bibliography }} --group_by none --query @*[topic=behavior]* %}

</div>
