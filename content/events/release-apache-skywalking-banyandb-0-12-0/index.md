---
title: Release Apache SkyWalking BanyanDB 0.12.0
date: 2026-12-14
author: SkyWalking Team
description: "Release Apache SkyWalking BanyanDB 0.12.0."
---

SkyWalking BanyanDB 0.12.0 is released. Go to the [downloads](/downloads) page to find release archives.

### Highlights

- Add measure BydbQL support for grouping, aggregates, expressions, filtering, sorting, and time buckets.
- Move the series and Property indexes to the native index engine and remove the retired third-party inverted-index dependency.
- Add data export and import capabilities, including resumable transfers.
- Extend Canopy with monitoring and trace-sampling pipeline management.
- Improve query execution, resource accounting, and observability.

### Upgrade notes

- Rolling and mixed-version upgrades are not supported; upgrade the entire cluster together.
- Rollback to 0.11.3 requires a verified pre-upgrade backup. Trace data written by 0.10 is not readable by 0.11 or later.

See the [release notes](https://github.com/apache/skywalking-banyandb/blob/v0.12.0/CHANGES.md) and [upgrade guide](https://github.com/apache/skywalking-banyandb/blob/v0.12.0/docs/operation/upgrade.md#upgrading-to-012).
