---
layout: default
title: Research
description: Research in radio detection, interferometry, precision timing, antenna calibration and cosmic-ray mass composition.
permalink: /research/
sidebar_compact: true
---
<h1>Research</h1>
<p class="page-intro">My research connects fundamental physics with practical challenges in distributed sensing: how to synchronise, calibrate, model, and coherently combine signals from many instruments.</p>

<section class="research-feature">
  <figure class="research-cover">
    <img src="{{ site.baseurl }}/assets/images/thesis-cover.webp" alt="Cover artwork for In Phase With the Cosmos">
    <figcaption>Thesis cover artwork for <em>In Phase With the Cosmos</em>.</figcaption>
  </figure>
  <div class="hero research-hero">
    <p class="eyebrow">DOCTORAL RESEARCH</p>
    <h2>In Phase With the Cosmos</h2>
    <p><em>Mass Composition of Cosmic Rays via Radio Interferometry</em></p>
    <p>PhD awarded on <strong>6 October 2026</strong> at Radboud University, Netherlands. <a href="https://hdl.handle.net/2066/334492" target="_blank" rel="noopener">Read the thesis in the Radboud Repository</a>. Research conducted within Radboud University, the Pierre Auger Collaboration and Nikhef.</p>
    {% include phd-references.html %}
  </div>
</section>

<section class="section">
  <h2 class="section-title"><span class="section-icon" aria-hidden="true"><i class="fas fa-chart-line"></i></span>Results at a Glance</h2>
  <div class="results-grid">
    <article class="result-card"><strong>≈0.83 ns</strong><span>Timing precision for a representative station pair using four beacon frequencies, with independent broadcast signal validation.</span></article>
    <article class="result-card"><strong>≈800 events</strong><span>Timing-calibration study sample used to cross-check two independent phase-based methods.</span></article>
    <article class="result-card"><strong>64 stations</strong><span>Organised, led and personally carried out differential GPS campaigns in November 2023 and August 2024.</span></article>
    <article class="result-card"><strong>First reconstruction</strong><span>Successful radio-interferometric reconstruction of a very inclined AugerPrime event during the project.</span></article>
  </div>
</section>

<section class="section">
  <h2 class="section-title"><span class="section-icon" aria-hidden="true"><i class="fas fa-wave-square"></i></span>Research Contributions</h2>
  <div class="card-grid">
    <article class="content-card">
      <h3>Interferometric reconstruction</h3>
      <p>Developed and tested methods that coherently combine radio signals from spatially separated detector stations to reconstruct very inclined cosmic-ray air showers.</p>
      <button class="details-toggle" aria-expanded="false" aria-controls="rit-details">Show details</button>
      <div id="rit-details" class="collapsible" hidden><p>The work included optimisation of geometric and timing parameters, coherent-sum diagnostics, noise-aware validation, and the first successful interferometric reconstruction of a very inclined event achieved during the project.</p></div>
    </article>
    <article class="content-card">
      <h3>Precision timing calibration</h3>
      <p>Used continuous radio carriers and phase measurements to diagnose and correct relative timing across a distributed array.</p>
      <button class="details-toggle" aria-expanded="false" aria-controls="timing-details">Show details</button>
      <div id="timing-details" class="collapsible" hidden><p>Independent discrete-phase and cosine-scan approaches were cross-validated, with broadcast carriers providing sub-nanosecond timing verification under suitable signal conditions.</p></div>
    </article>
    <article class="content-card">
      <h3>Antenna and environmental systematics</h3>
      <p>Studied how antenna response, detector coordinates, atmospheric refractivity, and measured background noise affect reconstructed signals.</p>
      <button class="details-toggle" aria-expanded="false" aria-controls="systematics-details">Show details</button>
      <div id="systematics-details" class="collapsible" hidden><p>These studies connected calibration choices to physics performance and supported robust diagnostics for array-wide reconstruction.</p></div>
    </article>
    <article class="content-card">
      <h3>Cosmic-ray composition</h3>
      <p>Advanced radio-based methods for probing the development and mass composition of ultra-high-energy cosmic rays.</p>
      <button class="details-toggle" aria-expanded="false" aria-controls="science-details">Show details</button>
      <div id="science-details" class="collapsible" hidden><p>Radio measurements can operate with a much higher duty cycle than fluorescence observations, offering a complementary route to composition-sensitive reconstruction.</p></div>
    </article>
  </div>
</section>

<section class="section methods-section">
  <h2 class="section-title"><span class="section-icon" aria-hidden="true"><i class="fas fa-microscope"></i></span>Methods</h2>
  <div class="tag-list">
    <span class="tag">Radio interferometry</span><span class="tag">Sensor fusion</span><span class="tag">Phase calibration</span>
    <span class="tag">Distributed timing</span><span class="tag">Antenna modelling</span>
    <span class="tag">CORSIKA/CoREAS</span><span class="tag">Optimisation</span>
    <span class="tag">Uncertainty propagation</span><span class="tag">Quality control</span>
    <span class="tag">Noise modelling</span><span class="tag">Reproducible analysis</span>
  </div>
</section>
