---
title: The hosted live demo retires on Dec. 31st, 2026
date: 2026-12-20
author: SkyWalking Team
description: "Run the same Showcase on your own machine with the new Showcase skill for AI agents."
endTime: 2026-12-31T23:59:59Z
buttonText: Read the announcement
---

This is an official announcement from the SkyWalking team.

The hosted live demo at [demo.skywalking.apache.org](https://demo.skywalking.apache.org/), its Horizon UI and its
Grafana, will be shut down at the end of **Dec. 31st, 2026** (UTC). Until then it keeps running as it does today,
and the `skywalking` / `skywalking` account keeps working.

## What replaces it

The live demo has always been a hosted copy of the [SkyWalking Showcase](https://github.com/apache/skywalking-showcase),
the music application, OpenTelemetry Astronomy Shop and monitored middleware that show SkyWalking's features end to end.
The Showcase is not going away. What changes is who runs it: from now on, you run it, and your AI coding agent can do the
work for you.

The new **Showcase skill** is an [Agent Skill](https://agentskills.io/) that ships in the Showcase repository. Install it
in Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, or any other agent that reads Agent Skills, then start
with:

> What can I install with the Showcase?

It lists the features you can choose from. Pick the ones you want, for example:

> OpenTelemetry tracing and MySQL monitoring, on my laptop.

The skill:

1. **Lets you choose**: it lists the Showcase features you can install, on Docker or on Kubernetes, and asks which ones
   you want to see.
2. **Checks** your machine: make and git, with Docker or with kubectl and Helm, and how much CPU and memory they
   can use.
3. **Deploys** your picks: it fits them to your machine, shows you the exact `make` command, runs `make deploy.docker`
   or `make deploy.kubernetes`, and waits until OAP, its storage, and Horizon are ready.
4. **Opens** what you deployed, such as Horizon, Grafana, and the Astronomy Shop, with the demo sign-in.
5. **Investigates** with you: it connects to Horizon over [MCP](/docs/skywalking-horizon-ui/next/operate/mcp/) with a
   read-only token, so you can ask "which service is the slowest, and why?" and get an answer from your own live data.
6. **Cleans up** with `make undeploy.docker` or `make undeploy.kubernetes` and the same features. On Kubernetes,
   cert-manager stays, and so does Prometheus if you added it.

See [Get started](/get-started/#showcase-skill) for the install commands for each agent.

## Why

A shared, public demo can only offer one fixed set of features, read-only, to everyone at once. Running the Showcase
yourself gives you the features you care about, the platform you use (Docker Compose or Kubernetes), and full access to
change and break things. And because Horizon speaks MCP, your own agent can investigate your Showcase with you, which a
public instance cannot offer.

You do not need an agent: `make deploy.docker` in the Showcase repository still deploys the same Showcase by hand, as
described in the [Showcase documentation](/docs/skywalking-showcase/next/readme/).

## What stops working after Dec. 31st, 2026

- `demo.skywalking.apache.org` and `demo.skywalking.apache.org:3000` no longer answer.
- Links to the live demo in older blog posts and events will stop working. Those posts stay as they were written.

Questions and feedback are welcome on [GitHub Discussions](https://github.com/apache/skywalking/discussions) and the
dev mailing list, dev@skywalking.apache.org.
