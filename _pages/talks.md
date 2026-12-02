---
layout: page
permalink: /talks/
title: Talks
description: A list of selected talks and presentations
nav: true
nav_order: 6
external_talks:
  - title: "Systematic Security and Privacy Auditing of the Android Ecosystem via Automated System-Level Re-Hosting"
    date: 2026-11-23
    location: "ACM CCS 2026 Doctoral Symposium, The Hague, Netherlands"
    external_url: "/news/ccs26-doctoral-symposium-recap/"
    excerpt: "Doctoral Symposium presentation and poster on advancing from structural to repair-based semantic Android re-hosting for large-scale security and privacy auditing."
    link: "https://www.sigsac.org/ccs/CCS2026/index.html"
    slides: "/assets/pdf/presentations/2026_11_CCS26_Doctoral_Symposium_Presentation.pdf"
  - title: "Observing Communication Traffic Of Pre-installed Apps"
    date: 2026-09-01
    location: "Cyber-Defence Campus Retreat (Cyber Alp Retreat), Davos, Switzerland"
    no_link: true
    excerpt: "Large-scale measurement and runtime network telemetry observation across 1,056 Android firmware images from 49 vendors."
    link: "https://www.cydcampus.admin.ch/en"
  - title: "Relocate and Emulate: Re-Hosting Android's Application Layer"
    date: 2026-03-21
    location: "SANER26 — 33rd IEEE International Conference on Software Analysis, Evolution and Reengineering"
    external_url: "/news/saner26-pdf-available/"
    excerpt: "Systematically relocating proprietary Android framework components and pre-installed apps from real device firmware into emulated AOSP environments."
    link: "https://conf.researchr.org/home/saner-2026"
    artifacts: "https://sites.google.com/view/relocate-and-emulate"
    slides: "/assets/pdf/presentations/2026_03_21-RelocateAndEmulate.pdf"
  - title: "Runtime Vulnerability Detection in Android Pre-Installed Apps"
    date: 2025-06-17
    location: "Cyber-Defence Campus Retreat (Cyber Alp Retreat), Davos, Switzerland"
    no_link: true
    excerpt: "Addressing Android fragmentation and platform/security constraints through application-layer re-hosting for automated runtime vulnerability detection in pre-installed apps."
    link: "https://www.cydcampus.admin.ch/en"
    slides: "/assets/pdf/presentations/2025_06_17_CYD_Runtime_Vulnerability_Detection.pdf"
  - title: "Security Analysis of Mobile Device Firmware"
    date: 2024-06-18
    location: "Cyber-Defence Campus Retreat (Cyber Alp Retreat), Hotel Paxmontana, 6073 Flüeli-Ranft, Switzerland"
    no_link: true
    excerpt: "Early proof-of-concept for re-hosting Android's application layer into the Android Emulator to enable scalable dynamic analysis of pre-installed apps without physical devices."
    link: "https://www.cydcampus.admin.ch/en"
    slides: "/assets/pdf/presentations/2024_06_18_CYD_Mobile_Firmware_Security.pdf"
  - title: "FirmwareDroid: Navigating the Android Ecosystem: A Look at Firmware Analysis"
    date: 2023-06-20
    location: "Cyber-Defence Campus Retreat (Cyber Alp Retreat), Hotel Paxmontana, 6073 Flüeli-Ranft, Switzerland"
    no_link: true
    excerpt: "Overview of Android firmware datasets, automated static analysis with FirmwareDroid, and early findings on permissions, trackers, and malware in pre-installed apps."
    link: "https://www.cydcampus.admin.ch/en"
    slides: "/assets/pdf/presentations/2023_06_20_CYD_FirmwareDroid.pdf"
---

A selection of my conference talks, workshops, and presentations.

{% assign talks_sorted = site.talks | concat: page.external_talks | sort: 'date' %}
{% for talk in talks_sorted reversed %}

<div class="talk-item">
  <h3>{% if talk.no_link %}{{ talk.title | escape }}{% else %}<a href="{{ talk.external_url | default: talk.url | relative_url }}">{{ talk.title | escape }}</a>{% endif %}</h3>
  <p class="talk-meta">{{ talk.date | date: "%Y-%m-%d" }} — {{ talk.location }}</p>
  {% if talk.excerpt %}
    <div class="talk-excerpt">{{ talk.excerpt }}</div>
  {% endif %}

{% if talk.link or talk.slides or talk.video or talk.artifacts %}

<p class="talk-links">
{% if talk.link %}
<a class="talk-link" href="{{ talk.link }}" target="_blank" rel="noopener noreferrer">Event</a>
{% endif %}
{% if talk.artifacts %}
{% if talk.link %} &nbsp;|&nbsp; {% endif %}
<a class="talk-link" href="{{ talk.artifacts }}" target="_blank" rel="noopener noreferrer">Artifacts</a>
{% endif %}
{% if talk.slides %}
{% if talk.link or talk.artifacts %} &nbsp;|&nbsp; {% endif %}
<a class="talk-link" href="{{ talk.slides }}" target="_blank" rel="noopener noreferrer">Slides</a>
{% endif %}
{% if talk.video %}
{% if talk.link or talk.artifacts or talk.slides %} &nbsp;|&nbsp; {% endif %}
<a class="talk-link" href="{{ talk.video }}" target="_blank" rel="noopener noreferrer">Video</a>
{% endif %}
</p>
{% endif %}

</div>
{% endfor %}
