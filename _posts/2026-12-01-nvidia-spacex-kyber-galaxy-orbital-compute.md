---
title: "Nvidia unveils Kyber Galaxy, a space-rated 72-GPU rack built with SpaceX"
date: 2026-12-01 15:40:00 +0000
summary: "Nvidia and SpaceX codesigned a radiation-tolerant Vera Rubin NVL72 system for orbital data centers; Nvidia says it flies on SpaceX satellites in 2027."
category: industry
story_key: nvidia-spacex-kyber-galaxy
sources:
  - name: NVIDIA Newsroom
    title: "NVIDIA Launches Vera Rubin NVL72 Space Computing Platform in Partnership With SpaceX"
    url: https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex
  - name: CNBC
    title: "Nvidia Kyber Galaxy space AI system to launch with SpaceX"
    url: https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html
---

Nvidia announced a space-qualified version of its Vera Rubin NVL72 rack on December 1 at its GTC event in Washington, D.C. The system, called Kyber Galaxy, was codesigned with SpaceX and is meant to sit inside SpaceX's solar-powered low Earth orbit satellites as the compute layer of an orbital data center.

## What Nvidia says it built

Per Nvidia's release, Kyber Galaxy links 72 Rubin GPUs and a set of Vera CPUs into one system over NVLink. Nvidia puts the CPU count at 36. CNBC's write-up says 32, so treat that detail as unsettled. The company says the space version matches the compute density of its ground-based counterpart at about one-third the size, in a cableless form. It is built for radiation tolerance, recovers from single-event upsets (bit flips caused by particle strikes), and uses low-outgassing materials. Heat leaves through liquid-cooling loops and radiators that deploy in orbit, and power comes from solar arrays.

Nvidia is wrapping the hardware in a broader "NVIDIA Space Computing" platform, with a CUDA software stack that spans Earth and orbit. It also says the SpaceX work will produce a reference architecture other companies can build on.

## What SpaceX says

Musk said in the release that "the most economically compelling place to put compute will be space." He named SpaceX's "Starmind" satellites as the host, delivered to orbit by Starship with full reuse.

## What is still missing

Nvidia's release gives no launch date, pricing or unit count. CNBC reports that Nvidia says the system launches next year with SpaceX, but the company has not named a vehicle, orbit or number of units, nor given power, mass or cooling figures. The release itself says products may be offered "when-and-if-available" and that timing could change.

CNBC also notes the financing angle: Musk said in October that SpaceX signed a $40 billion debt deal for GPUs, expected to close in the first half of 2027. The Financial Times has reported that lenders were uneasy about GPUs serving as collateral once they are in space. CNBC says it is unclear whether that concern has been resolved.

## Why it matters

Orbital compute has so far been demonstrated at small scale; CNBC points to Starcloud, which flew a single H100 chip on a satellite in 2025. A full 72-GPU rack from the dominant chip vendor, paired with the dominant launch provider, is a different class of claim. Whether the thermal and radiation engineering holds up on orbit, and whether the economics beat building power plants on the ground, will not be known until the first hardware flies.
