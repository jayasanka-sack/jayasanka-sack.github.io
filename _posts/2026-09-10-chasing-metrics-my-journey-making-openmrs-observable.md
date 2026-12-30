---
title: "Chasing Metrics: My Journey Making OpenMRS Observable"
description: "Ever run a system in production and had absolutely no idea why it suddenly slowed to a crawl?"
image: /assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/05.webp
---

Ever run a system in production and had absolutely no idea why it suddenly slowed to a crawl? No CPU graph to check, no memory trend to squint at, just vibes and a support ticket that says “it’s slow”? That was OpenMRS for a long time. And it’s the itch that got me started on this whole project.

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/01.webp)

I wanted OpenMRS to actually tell us how it’s doing. JVM health, CPU, RAM, garbage collection, the works. But I quickly learned that “just add monitoring” is one of those tasks that sounds like a weekend project and turns into a multi-phase journey. So here’s that journey, in three parts.

## Phase 1: Just Show Me Something

I started with the most basic question I could ask myself: what if implementers could just spin up OpenMRS and immediately see a dashboard, with zero setup?

No config files to write, no external services to provision, just metrics and dashboards that show up out of the box. I reached for **cAdvisor** and a **JVM/JMX exporter** to pull CPU, memory, and other resource stats straight out of the running containers, and wired all of it into **Grafana** so there’d actually be something worth looking at. I threw in pre-built alerting rules too, because what’s the point of metrics if nobody gets pinged when things go sideways?

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/02.webp)

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/03.webp)

You can try it out here: [https://github.com/openmrs/openmrs-distro-referenceapplication/pull/1054](https://github.com/openmrs/openmrs-distro-referenceapplication/pull/1054)

I also wrote up two wiki pages so nobody would be left guessing:

- A non-technical guide for anyone who just wants to read the dashboards: [https://openmrs.atlassian.net/wiki/spaces/docs/pages/1217134605/Monitoring+Stack+Non-technical+User+Guide](https://openmrs.atlassian.net/wiki/spaces/docs/pages/1217134605/Monitoring+Stack+Non-technical+User+Guide)
- A technical architecture reference for anyone who wants to know how the sausage is made: [https://openmrs.atlassian.net/wiki/spaces/docs/pages/1216053310/Monitoring+Stack+Technical+architecture+reference](https://openmrs.atlassian.net/wiki/spaces/docs/pages/1216053310/Monitoring+Stack+Technical+architecture+reference)

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/04.webp)

It felt great. Metrics were flowing, dashboards were live, alerts were armed. But then a question kept nagging at me: what about implementations that already run their own monitoring stack? Not everyone wants Prometheus and Grafana bolted onto their setup. Some teams already have a whole observability pipeline they’re happy with. Phase 1 didn’t have an answer for them, and I couldn’t just leave it there.

## Phase 2: Teaching OpenMRS a Universal Language

Here’s the problem I ran into almost immediately. Every monitoring tool has its own idea of what a metric should look like. Prometheus wants it one way. Datadog wants it another way. New Relic has its own opinion too. They’re all technically describing the same thing, CPU usage, memory, request latency, but none of them actually speak to each other. It’s like asking three people to describe the same event, except one’s speaking pirate, one’s speaking emoji, and one’s just yelling symbols.

If OpenMRS picked a side and exported metrics in just one of these formats, we’d be locking every implementer into that choice. Want to use something else? Tough luck, go write your own translator.

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/05.webp)

So the real question wasn’t “which monitoring tool should OpenMRS support.” It was “how do we stop making that a question at all.”

Turns out, there’s already an answer to that. Someone had the exact same problem years before I did, and built a common language for it.

That language is **OpenTelemetry**, or OTel for short. If you haven’t run into it before, think of OTel as a common format for telemetry data (metrics, traces, logs) that most modern monitoring tools already know how to read, whether that’s Prometheus, Datadog, New Relic, or something else entirely. Instead of OpenMRS being locked into one specific stack, it could just “speak OTel” and let whoever’s running it plug in whatever backend they already trust.

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/06.webp)

Here’s the fun part: getting **OpenMRS core** itself to emit metrics this way turned out to be refreshingly simple from the user’s side. Set the environment variable `OMRS_OTEL_ENABLED=true`, and OpenMRS core starts exporting JVM metrics to whatever OTLP endpoint you point it at. That's it. No custom integration, no bespoke exporter to write. Anyone running Prometheus, a commercial APM tool, or their own custom pipeline can just grab the data.

Core PR: [https://github.com/openmrs/openmrs-core/pull/6522](https://github.com/openmrs/openmrs-core/pull/6522)

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/07.webp)

I didn’t want to leave the people using our bundled setup behind either, so I updated the reference application distro to use **Alloy** to collect that OTel data and feed it into our existing Prometheus and Grafana setup. The pitch became something like this:

> *OpenMRS exports standard OTel. Grab it however you like, or just use our bundled setup.*

Distro PR: [https://github.com/openmrs/openmrs-distro-referenceapplication/pull/1069](https://github.com/openmrs/openmrs-distro-referenceapplication/pull/1069)

Progress, right? Except I’d solved half the problem. Phase 2 covered JVM and application metrics beautifully, but what about the infrastructure-level usage metrics from Phase 1, the container CPU and RAM numbers coming out of cAdvisor? Those still weren’t available over OTel. So if you wanted to bring your own monitoring backend, you’d only ever get part of the picture. Close, but not quite there.

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/08.webp)

## Phase 3: One Pipe, Two Doors

This is where things stand right now, and it’s the phase I’m most excited about.

The idea is to restructure the O3 monitoring setup so that **Alloy** becomes the single, common telemetry collection layer for everything, JVM metrics, application metrics, and container metrics alike, with two deployment modes sitting on top of it.

**Mode 1: Bundled monitoring (the default)**

No configuration needed. Spin it up and get the same monitoring experience you’d expect:

```
OpenMRS + cAdvisor → Alloy → Prometheus → Grafana
```

**Mode 2: External OpenTelemetry**

For implementations that already have their own observability infrastructure, Prometheus and Grafana simply won’t start. Alloy exports the same application, JVM, and container metrics via OTLP instead:

```
OpenMRS + cAdvisor → Alloy → OTLP → your collector or backend
```

One small detail I’m proud of: in bundled mode, cAdvisor metrics stay Prometheus-native the entire way through Alloy, instead of doing a pointless Prometheus to OTel to Prometheus round trip. Why convert data twice when you don’t have to? In external mode, that’s when Alloy actually converts everything to OTel before it goes out the door.

The proposed Compose structure keeps the two concerns cleanly separated:

- `docker-compose.monitoring.yml`: the common cAdvisor and Alloy collection layer
- `docker-compose.grafana.yml`: the optional bundled Prometheus, Grafana, Loki, and blackbox layer

![](/assets/img/thoughts/chasing-metrics-my-journey-making-openmrs-observable/09.webp)

At the end of the day, the goal hasn’t changed since Phase 1. I want anyone who spins up OpenMRS to get a great monitoring experience by default, and I want anyone with their own observability setup to be able to plug in without fighting the system. Nobody should have to choose between “easy” and “flexible.”

This has been a fun problem to chew on across three phases, and it’s still evolving. If you’re curious, want to test it, or have opinions on how it should work, the PRs are linked above and I’d love to hear from you.
