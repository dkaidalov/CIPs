---
CIP: "?"
Title: "Post-quantum migration: constraints and technical roadmap"
Category: Consensus
Status: Proposed
Authors: []
Implementors: N/A
Discussions:
Created: 2026-11-16
License: CC-BY-4.0
---

## 1. Abstract

This CIP proposes an initial technical roadmap for migrating Cardano's
core components to post-quantum (PQ) cryptography. It covers pool
identities and block-production keys, payment and stake credentials,
governance authorization and historical verification. It develops
candidate migration paths for each component separately to make their
mechanisms, constraints and dependencies easier to assess. Eventually,
changes could be developed separately or together, depending on what is
technically preferable.

We carried out preliminary assessments, developed prototypes and measured
network performance to inform this proposal. The goal is to clarify which
components have viable migration paths today and where gaps and
bottlenecks require further research. The CIP provides a shared, revisable
baseline for broad community and focused engineering discussion, from
which component CIPs can develop concrete specifications. Final primitive
selection, activation dates and treatment of unmigrated funds remain open.