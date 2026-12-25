---
title: "Release Apache SkyWalking Python 1.4.0"
date: 2026-12-25
author: SkyWalking Team
description: "Release Apache SkyWalking Python 1.4.0."
---

SkyWalking Python 1.4.0 is released! Go to [downloads](/downloads) page to find release tars.

**PyPI Wheel**: <https://pypi.org/project/apache-skywalking/1.4.0/>

**DockerHub Image**: <https://hub.docker.com/r/apache/skywalking-python>

## Highlights
* The PyPI package of 1.3.0, and the Docker images of 1.3.0 and 1.2.0 (Python 3.9 and 3.10), miss the generated protocol files, so the agent does not load. **Users of these should upgrade.** 1.4.0 requires Python 3.10 or newer, so users of the Python 3.9 image also need to upgrade Python.
* **Behavior change:** the gRPC protocol ignores `http_proxy` and `https_proxy` now. An agent which reaches OAP only through an HTTP proxy loses the connection after the upgrade.
* gRPC failover over multiple OAP backends, and TLS/mTLS for the gRPC and HTTP protocols.

## What's Changed
* feat: native gRPC multi-backend failover via pick_first by @songzhendong in https://github.com/apache/skywalking-python/pull/415
* feat: gRPC/HTTP collector TLS and mTLS by @songzhendong in https://github.com/apache/skywalking-python/pull/419
* fix: keep long-lived aiohttp ClientSession across async HTTP reports by @songzhendong in https://github.com/apache/skywalking-python/pull/422
* fix: await aiohttp server handler on collector-address skip by @songzhendong in https://github.com/apache/skywalking-python/pull/423
* fix: include the generated protocol in the wheel, bump up to 1.4.0 by @wu-sheng in https://github.com/apache/skywalking-python/pull/439
* fix: report URLs in tags and peers consistently without userinfo by @wu-sheng in https://github.com/apache/skywalking-python/pull/440

## New Contributors
* @songzhendong made their first contribution in https://github.com/apache/skywalking-python/pull/415

**Full Changelog**: https://github.com/apache/skywalking-python/compare/v1.3.0...v1.4.0
