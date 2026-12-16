---
title: "Axiom moves live encrypted AI workload between Kepler satellites"
date: 2026-12-16 16:10:00 +0000
summary: "Axiom Space says it migrated an encrypted workload from one Kepler satellite to another in orbit, using post-quantum keys set up directly between spacecraft."
category: industry
story_key: axiom-pqc-workload-migration-kepler
sources:
  - name: Axiom Space
    title: "Axiom Space demonstrates post-quantum encrypted AI workload orchestration and live migration on Kepler satellites"
    url: https://www.axiomspace.com/release/axiom-space-demonstrates-post-quantum-encrypted-ai-workload-orchestration-and-live-migration-on-kepler-satellites
---

Axiom Space said on December 16 that it has moved a live, encrypted workload from one satellite to another in orbit without interrupting it. The demonstration ran on Kepler Communications' optical data relay network and used Axiom's own post-quantum cryptography (PQC) and workload orchestration software.

## What was shown

According to Axiom, the software was developed in-house and runs on infrastructure that is already in orbit. It is not tied to a particular hardware platform, which the company pitches as a way for operators to add protection against future quantum-computer attacks without launching new spacecraft.

Two features stand out. First, satellites establish encryption keys directly with each other, with no ground station or certificate authority in the loop. Second, a workload can hand off to another node when its host satellite runs low on power, overheats, loses its link or drifts out of position, without waiting for a ground contact window. Axiom argues that cuts delay and the bandwidth spent on ground transmission. It also claims "anti-collusion" properties: if one node is compromised, only that section is affected and the rest of the constellation stays secure. Those are Axiom's claims; the release does not describe independent testing.

The test builds on an October 2026 milestone, when Axiom's nodes on Kepler's constellation confirmed node-to-node and node-to-ground communications and completed a ground-based PQC demonstration.

## Why it matters

Orbital computing is becoming a crowded niche, and security is one of the open questions. Satellites are built to fly for years, so any encryption they carry today may need to survive well into the era of quantum computers. Axiom CEO Jonathan Cirtain framed it that way, saying satellites built to fly for years can't wait for a replacement to be protected.

The company is also lining up government customers. It has signed a cooperative research and development agreement with NOAA to deploy its orbital compute software on the agency's Near-Earth Orbit Network and assess compatibility with NOAA's environmental satellites. Axiom also points to the NEW HORIZON Act, introduced in both chambers of Congress, which would direct the Department of War to pilot commercial space-based cloud computing for national security, and says it recently briefed Congress.

## What's next

Axiom has started building what it calls an orbital mesh, extending encrypted satellite-to-satellite communications and orchestration across multiple constellations and orbital compute platforms. It expects to begin delivering PQC orchestration and communication to customers in 2027.

Kepler has been busy this month with optical-link announcements of its own; see our earlier coverage of [Axiom's Kepler-based orbital computing](/2026/10/06/axiom-kepler-arc-orbital-computing/).
