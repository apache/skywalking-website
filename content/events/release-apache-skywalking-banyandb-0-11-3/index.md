---
title: Release Apache SkyWalking BanyanDB 0.11.3
date: 2026-12-11
author: SkyWalking Team
description: "Release Apache SkyWalking BanyanDB 0.11.3."
---

SkyWalking BanyanDB 0.11.3 is released. Go to [downloads](/downloads) page to find release tars.

### Bug Fixes

- Update MCP and Canopy dependencies to address security advisories.
- Update UI dependencies and golang.org/x/crypto to address security advisories.
- Parse duration components following a day unit instead of silently dropping them.
- Keep rejected trace rows from partially modifying a write batch and causing flush failures.
- Keep rejected stream rows out of their batches, and prune retained query rows earlier under memory pressure.
- Prevent a data race and nil-pointer panic when a measure write races with segment shutdown.
- Upgrade Go to 1.26.11, OpenTelemetry to 1.47.0, and klauspost/compress to 1.20.2 for security fixes.
- Continue distributed stream queries when a data node temporarily lacks a stream schema.
- Restart the process after a panic in a long-lived background loop, so it cannot remain healthy with essential work stopped.
- Refund trace secondary-index cursor charges as cursors are released.
- Apply stream filters before the timestamp-order limit, preserve contributions across storage groups in measure aggregation, and avoid overflow in measure LIMIT/OFFSET windows.
- Honor BydbQL LIMIT 0 and property OFFSET, preserve trace IDs until filtering, and retain trace limit pushdown when the index already applies the tag filter.
- Keep chunked sync parts pending until their entire session succeeds, and discard pending parts after a failed session.
- Release file handles and pooled resources when a merge stops early.
- Preserve every column when merging blocks with different layouts, and avoid reopening idle segments during rotation.
- Keep slow node health checks from blocking connections and queries to healthy nodes.
- Preserve native metric scope tag names and values, and keep priority queue deduplication state consistent when replacing an item.
- Tolerate concurrent creation of internal deletion-task schemas when liaisons start.
- Decode and charge stream scan blocks on demand for vectorized queries, and compact sparse top-N batches to bound retained memory.
- Split large FODC metrics replies into bounded chunks and recover the metrics stream independently. Upgrade the proxy before or together with agents.
- Load MCP environment settings before configuration is read, validate settings, accept case-insensitive Bearer schemes, and report request timeouts correctly.
