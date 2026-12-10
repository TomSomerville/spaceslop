---
title: "Gaisler's GR716A rad-hard microcontroller claims TRL 9 after flying inside OrbFIX"
date: 2026-12-10 09:05:00 +0000
summary: "Frontgrade Gaisler says its GR716A chip has reached TRL 9 flight heritage through in-orbit operation of RISE's OrbFIX GNSS receiver aboard the EMISAR satellite."
category: manufacturing
story_key: gaisler-gr716a-trl9
sources:
  - name: PR Newswire (Frontgrade Gaisler)
    title: "Frontgrade Gaisler's GR716A Microcontroller Achieves TRL 9 Through OrbFIX In-Orbit Validation"
    url: https://www.prnewswire.com/news-releases/frontgrade-gaislers-gr716a-microcontroller-achieves-trl-9-through-orbfix-in-orbit-validation-302962688.html
---

Frontgrade Gaisler said on December 10 that its GR716A radiation-hardened microcontroller has reached Technology Readiness Level 9, the top of NASA's nine-step scale, which means the technology has been proven in actual operation. The evidence is the in-orbit validation of OrbFIX, a GNSS receiver built by Romanian company InSpace Engineering (RISE) that uses the chip. This is the company's own announcement, and the figures below come from it.

## What flew

OrbFIX is a compact satellite navigation receiver for low Earth orbit, aimed at formation flying, rendezvous, inspection, collision avoidance and in-orbit servicing. It operates aboard the EMISAR satellite. RISE announced on July 8, 2026 that OrbFIX had reached TRL 9, with the receiver autonomously determining its position from multi-constellation GNSS data. On October 14, RISE said it had become the first space GNSS receiver to demonstrate a real-time, in-orbit Galileo High Accuracy Service Precise Point Positioning solution, with decimetre-level positioning.

Inside the receiver, the GR716A handles satellite bus interfaces, power modes and onboard data processing. It also runs an orbital propagator for low-precision, low-power modes, an AI-based error compensation algorithm, housekeeping and telemetry broadcasts, health monitoring of other receiver electronics, and fault detection, isolation and recovery routines.

## The chip

The GR716A is a single-core, fault-tolerant LEON3FT SPARC V8 microcontroller with on-chip analogue-to-digital and digital-to-analogue converters, LVDS transceivers and single-supply operation. Gaisler says it is immune to single-event latch-up, a radiation-induced fault that can destroy ordinary electronics, and that flight-qualified parts are available. Development and qualification were partly funded by the European Space Agency. A successor, the GR716B, offers more computing performance and more interfaces.

## Why it matters

Flight heritage is currency in the satellite electronics market. Small-satellite builders tend to prefer components that have already worked in orbit, and a documented TRL 9 claim is easier to cite in a design review than a ground qualification. Sandi Habinc, Gaisler's general manager, said small satellites are taking on missions such as rendezvous and collision avoidance, and that the GR716A offers a rad-hard, flight-proven foundation for them. Alexandru Pandele, RISE's GNSS director and OrbFIX project manager, called the chip the "rad-hard reliability core" of the receiver.

RISE says OrbFIX is scheduled for several upcoming missions. Gaisler's announcement does not name them.
