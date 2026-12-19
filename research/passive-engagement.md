---
title: "The Institutional Challenges of a Quantified-Self Study"
status: "Theoretical Proposal & Governance Retrospective (No Data Collected)"
category: "research"
tags: ["quantified-self", "irb-governance", "privacy-by-design", "n-of-1", "research-ethics"]
archive_note: "PDXScholar archival record is indexed under a prior name; current portfolio framing uses Vivian Lazaras."
---

# The Institutional Challenges of a Quantified-Self Study

> **Scope & Archive Note:** This is a retrospective of my undergraduate honors thesis (Portland State University, June 2024). No human-subjects data was collected. The original archived record exists in **PDXScholar** under a former name; this page reflects the theoretical design and governance lessons under my current name (Vivian Lazaras).

## Overview

Originally designed as an empirical $n = 1$ / quantified-self study, this thesis shifted into an institutional-governance retrospective when software development and Institutional Review Board (IRB) timelines could not finish before graduation. Rather than treating IRB oversight as disposable—the historical necessity of human-subjects review is clear—the project examined a mismatch between **legacy PII / $k$-anonymity review frameworks** and **local-first, auditable personal analytics**.

## Proposed Design

* **On-device, user-owned telemetry:** Replace server-side tracking (IP correlation, ad cookies) with explicit, minimal permissions for passive behavioral indicators—calendar structure, app usage, and SMS/call **metadata** (excluding message or call content)—processed locally with self-auditable, open-source tooling.
* **Clinical analog:** Modeled conceptually on at-home blood pressure monitoring (and echoing early campus sensing work such as Dartmouth's 2012 StudentLife study) to reduce clinic-visit noise while keeping data release under user control.
* **Beyond longevity:** While mainstream quantified-self tooling leans heavily toward longevity optimization, explicit, user-audited passive baselines could improve longitudinal mental-health context without centralized surveillance.

## Institutional Friction & Takeaway

Standard ethics review assumes centralized collection and group de-identification, leaving little vocabulary for **zero-exfiltration, open-source $n = 1$ architectures**. Naming that gap—rather than fabricating a "completed" study—is the core DACSS contribution here: when compliance pathways cannot represent local-first consent, researchers face real structural pressure toward less accountable environments.

## Archive & Links

* **Repository record:** *(Link to PDXScholar entry if desired; note that it is published under a former name. )*
* **Site Index:** [Back to portfolio home](../README.md)