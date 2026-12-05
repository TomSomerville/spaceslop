---
title: "Cimarron picks AdaCore's SPARK Pro for AURORA space middleware core"
date: 2026-12-05 00:45:00 +0000
summary: "Cimarron will write the control-critical core of its AURORA on-orbit runtime in formally verifiable SPARK, with autonomy and AI limited to proposing actions."
category: industry
story_key: cimarron-adacore-spark-aurora
sources:
  - name: SpaceNews (AdaCore press release)
    title: "Cimarron Selects AdaCore's SPARK Pro for AURORA Resilient Space Middleware"
    url: https://spacenews.com/cimarron-selects-adacores-spark-pro-for-aurora-resilient-space-middleware/
---

Cimarron has adopted AdaCore's SPARK Pro for the control-critical core of AURORA, its Advanced Unified Runtime for On-orbit Resilient Applications. The announcement, a press release from AdaCore published December 3, 2026, describes AURORA as a reusable middleware framework for space-system applications. Cimarron chose SPARK, a formally verifiable subset of the Ada language, early in the product's development.

## What is written in SPARK

The SPARK portions cover execution arbitration, actuation limiting, redundancy management and fault-response decision logic. The remaining operational and advisory functions use a memory-safe language and link into the runtime across defined interface boundaries.

Formal verification means tools mathematically prove properties of the code, such as the absence of certain runtime errors, rather than relying on testing alone. Cimarron runs SPARK's provers as a dedicated proof stage in its continuous-integration workflow.

## Architecture

AURORA uses a deterministic, frame-based execution model. Any proposed actuation has to pass limiting and agreement logic in the verified core before reaching an actuator. Autonomy and AI functions can propose actions but cannot command hardware directly, which keeps the least predictable software outside the path to the actuators.

The runtime supports configurations from single-string to redundant multi-string, with configurable agreement policy and tolerance for fail-stop and omission faults.

Kevin Gordon, vice president of advanced product development at Cimarron, said: "SPARK was the right fit for the areas of AURORA where we needed the strongest assurance." AdaCore product manager Tony Aiello said: "The question we hear most often from engineering leaders is not whether formal methods work."

The release gives no customers, flight dates or pricing. It is a vendor announcement, and the claims about AURORA come from the companies themselves.
