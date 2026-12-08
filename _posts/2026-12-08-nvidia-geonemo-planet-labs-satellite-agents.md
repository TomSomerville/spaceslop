---
title: "Nvidia's GeoNeMo toolkit targets AI agents that run on satellites, with Planet on board"
date: 2026-12-08 23:58:00 +0000
summary: "Nvidia released GeoNeMo, an open toolkit for geospatial AI agents that can run on the ground or in orbit, and named Planet Labs among companies exploring it."
category: industry
story_key: nvidia-geonemo-planet
sources:
  - name: NVIDIA Blog
    title: "NVIDIA GeoNeMo Helps Developers Build Agents to Speed Geospatial Intelligence from Earth to Orbit"
    url: https://blogs.nvidia.com/blog/geonemo/
---

Nvidia announced GeoNeMo on December 1, an open toolkit for building geospatial foundation models and agents that analyze satellite data on the ground and, in some cases, aboard the satellites themselves. Planet Labs is one of the Earth-observation names in the launch roster.

According to Nvidia, the package bundles agent skills and tools, accelerated libraries for geospatial and radar processing called cuGeo and cuRF, a reference design, and tools for tuning foundation models to specialized geospatial tasks. The pitch is speed: get from raw imagery to an answer without hauling every frame down to a data center first.

## What Planet is doing

Nvidia describes Planet as one of several companies "exploring NVIDIA GPU-accelerated satellite data workflows with agents built using GeoNeMo." That is exploratory language, not an announced deployment, and the post does not say which Planet satellites, if any, would run the software. Kiruthika Devaraj, Planet's chief technologist and vice president of spacecraft, said in the announcement: "Planet's mission is to make change visible, accessible, and actionable."

## The wider roster

Other named partners include AWS, which is exploring deployment options across its cloud; Esri, which is co-engineering geospatial AI systems with Nvidia; and Cesium, Leidos, MITRE and NCSA, which are exploring GPU-accelerated workflows. On the hardware side, Nvidia says Loft Orbital and Aethero use its Jetson edge platform for space computing in hyperspectral monitoring, imagery analysis and wildfire observation. A group of Nvidia Inception startups, including Array Labs, are also listed as exploring the toolkit.

## Why it matters

On-orbit processing is one of the few arguments for putting compute in space that does not depend on speculative economics: if a satellite can spot a wildfire and send an alert instead of a gigabyte-sized image, downlink and latency stop being the bottleneck. Nvidia is positioning itself as the default software and silicon stack for that idea. For satellite operators, the open licensing lowers the cost of trying it. For Nvidia, it keeps Jetson in the conversation as constellations get more capable.

Nothing in the announcement gives launch dates, flight hardware commitments or performance figures, so treat this as a platform play and a partner list rather than proof of operational on-orbit agents.
