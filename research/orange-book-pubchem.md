---
title: "FDA Orange Book × PubChem Data-Linkage Audit"
status: "Work in Progress / Recovered Snapshot"
category: "research"
tags: ["computational-social-science", "data-provenance", "entity-resolution", "rust", "postgres"]
related_tools:
  - name: "wrappedviz"
    url: "https://crates.io/crates/wrappedviz"
---

# FDA Orange Book × PubChem Data-Linkage Audit

> **Scope & Disclaimer:** This page documents an incomplete, recovered data-linkage project for a Data Analytics and Computational Social Science (DACSS) portfolio. It is **not** clinical or pharmacological guidance and should not be used in place of a licensed clinician or to make medical decisions.

## Overview

This project cross-references the **FDA Orange Book** (U.S. approved/licensed pharmaceutical products) with **NIH PubChem** bioassay records to inspect how regulatory listings connect to underlying experimental evidence. Rather than claiming clinical efficacy, the DACSS framing treats this pipeline as an **information-infrastructure and provenance audit**: what becomes easy to count, what gets lost in joins, and how graph visualization helps surface structural gaps.

It originally motivated [`wrappedviz`](https://crates.io/crates/wrappedviz) to explore clusters, hubs, and disconnected components in the linked graph.

## Research Questions (Exploratory)

1. **Controlled / high-scrutiny visibility:** When matching Orange Book records by ingredient name, how prominently do compounds such as **fentanyl** appear across listings, formulations, and downstream joins?
2. **Evidence-type legibility:** How often are linked PubChem assays visibly tagged as involving **human test subjects**, versus biochemical/cell-line screens or unannotated/missing metadata?
3. **Entity-resolution friction:** Where do naive string/name joins break down (salt forms, combination products, dosage-form labels, and unpinned dataset snapshots)?

## Status: Honest & Incomplete

* **Recovered code, incomplete reproducibility:** The Rust tilde-delimited (`~`) parser and PostgreSQL schema (`sql/orangebook.sql`) were recovered locally and pushed as an initial snapshot; pinned input dumps, exact run scripts, and automated tests are still pending.
* **No frozen statistical claims yet:** Headline counts from prior local runs (fentanyl-matched entries and human-subject assay tallies) are treated here as **preliminary observations**, not peer-reviewed metrics, until snapshot dates and join rules are locked.

## Method & Architecture Notes

* **Ingest & Schema:** Parse tilde-separated Orange Book extracts into PostgreSQL (`sql/orangebook.sql`) and resolve ingredient names against PubChem records where matches exist.
* **Graph Inspection:** Export relationships for visual exploration with `wrappedviz` to spot hub nodes and orphaned subgraphs before running tabular aggregations.
* **Planned Audit Checks:**
  * Separate product/application rows from unique active ingredients.
  * Log match rates, join collisions, and null/missing taxonomy fields as first-class outcomes.
  * Spot-check a small sample of "human-subject" assay classifications to document false positives and false negatives.

## Links & Artifacts

* **Source Repository:** *(https://github.com/vivianlazras/orangebook)*
* **Graph Visualizer:** [`wrappedviz` on crates.io](https://crates.io/crates/wrappedviz)
* **Site Index:** [Back to portfolio home](../README.md)