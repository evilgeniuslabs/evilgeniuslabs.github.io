---
layout: post
title: Macrochips
sortKey: Macrochips
id: macrochips
imgurId: macrochips/8DAWWY7.jpg
excerpt: Laser engraved, 4 inch slate tile microchip coasters.
categories:
  - portfolio
  - products
published: true
redirect_from:
  - /42
  - /macrochip
  - /macrochips
  - /chips
---

A collection of laser engraved, 4 inch slate tile microchip coasters.

<h2>Table of Contents</h2>

- TOC
{:toc}

## To Purchase

These are available to purchase by request, just [contact me](/contact) and let me know the desired designs and quantities.
I can make any of the designs below, and can make new designs. I just need the chip name and links to any photos you can find.

## Details

Some source vector and image files: [https://github.com/jasoncoon/macrochips](https://github.com/jasoncoon/macrochips)

I have a [Flux3D Beamo](https://flux3dp.com/beamo/) 30W CO2 laser. I use the metal engraving preset (50% power, 80mm/s speed).

A light coat of mineral oil before engraving makes them shiny, if that's the look you want.

<div class="ratio ratio-16x9">
  <video playsinline class="post lazy" autoplay="autoplay" muted="muted" loop="loop" data-src="/assets/rGQkxnr.mp4"></video>
</div>

## Collection

I have made {{ site.data.macrochips | size }} different macrochip designs so far:

<div class="row g-3 card-grid">
{% for macrochip in site.data.macrochips %}
  <div class="col-12 col-sm-6 col-md-4" id="{{ macrochip.name }}">
    <div class="card h-100">
      <div class="ratio ratio-4x3">
        <a href="/assets/macrochips/{{ macrochip.imgurId }}.jpg">
          <img src="/assets/macrochips/{{ macrochip.imgurId }}.jpg" alt="{{ macrochip.name }}" loading="lazy">
        </a>
      </div>
      <div class="card-body">
        <a href="#{{ macrochip.name }}">{{ macrochip.name }}</a>
      </div>
    </div>
  </div>
{% endfor %}
</div>
