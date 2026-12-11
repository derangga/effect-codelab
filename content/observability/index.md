---
title: Observability
order: 2
theme: applications
level: intermediate
icon: Activity
prereq: Assumes the HTTP Auth API track
summary: Add traces, logs and metrics to the HTTP Auth API and read them in a local Grafana, in eight chapters with every config file and two ways to run the stack.
---

The HTTP Auth API works, but you cannot see what happens inside it. When
`POST /login` takes 300 milliseconds, nothing tells you where the time went:
the database, the password hash or the token. When a login fails, all you get
is a 401 and a line in the console.

This track fixes that. By the end, every request leaves a trace that you can
open as a waterfall chart. It also leaves a log line that links to that trace.
And a dashboard shows the request rate, the failed logins and how long
requests take.

Data like this, which a program records about itself while it runs, is called
**telemetry**. A small stack of programs on your machine receives it, stores
it and shows it: an OpenTelemetry collector, Tempo, Loki, Prometheus and
Grafana. [Traces, logs and
metrics](/learn/observability/01-traces-logs-metrics) explains these words and
what each program does.

Two things are missing on purpose. First, the app has no code for metrics. The
collector turns spans into metrics for you, and [Metrics from
spans](/learn/observability/07-metrics-from-spans) shows how. Second, the app
uses no OpenTelemetry package at all. The code that sends the telemetry is
already inside `effect`.

This track is documentation, like the one before it. Nothing here is built
inside this repository. This site compiles every TypeScript block when it
builds, and every config file was run before it was written down.

## How stable the exporter is

It is less stable than the rest of Effect. The exporter lives in
`effect/observability`, and every export there has the `@stability unstable`
tag. The HTTP modules in the [HTTP Auth API](/learn/http-auth-api) track have
the same tag. The [`4.0.0` release
notes](https://github.com/Effect-TS/effect/releases/tag/effect%404.0.0) say
what it means: an API with this tag "may have breaking changes in minor
releases".

Read the tag the same way here. It says that a name or an argument may change.
It does not say that the code is unfinished. If a release renames
`Otlp.layerFromConfig`, the compiler points at the line you need to fix. Every
version is also fixed exactly, in the lockfile, in the Docker tags and in the
Nix flake. So you upgrade only when you choose to.

## What you need

You need the finished [HTTP Auth API](/learn/http-auth-api) from the previous
track, running with Bun. This track starts where its last chapter, [Me and the
public user](/learn/http-auth-api/07-me-and-the-public-user), leaves the
project. You do not install anything new with `bun add`.

You also need one of two ways to run five services on your machine:

- Docker, with the compose plugin. Any recent Docker Desktop or OrbStack has
  it.
- Nix, with flakes turned on. It gives you the same five programs without
  containers, in a shell that exists only inside this folder.

Pick the one you already have. Both use the same config files, so every URL in
this track is the same with either one. [Running the
stack](/learn/observability/03-running-the-stack) has a tab for each.

## The project layout

Six files you already have will change, and everything else is new. You do not
need to create anything now. Each file appears in the chapter that first needs
it.

```
effect-auth-api/
├── .env                                   gains the OTEL_ lines
├── .gitignore                             gains .data/
├── docker-compose.yml                     Docker path
├── flake.nix                              Nix path
├── flake.lock                             Nix path, written by Nix
├── process-compose.yaml                   Nix path
├── .data/                                 what the five services store, never committed
├── observability/
│   ├── otelcol.yaml                       the collector
│   ├── tempo.yaml                         traces
│   ├── loki.yaml                          logs
│   ├── prometheus.yaml                    metrics
│   ├── spans.ts                           what Effect records with nothing installed
│   ├── ports.ts                           a check that no two services share a port
│   ├── check-stack.ts                     a check that all five are up
│   ├── last-failure.ts                    follows a 401 from Loki to Tempo
│   ├── query.ts                           the three queries, run against Prometheus
│   ├── check-dashboard.ts                 a check that every panel has data
│   └── grafana/provisioning/
│       ├── datasources/datasources.yaml
│       └── dashboards/                    dashboards.yaml and auth-api.json
└── src/
    ├── main.ts                            the exporter goes in
    ├── auth.ts                            spans on the hasher and the tokens
    ├── repo.ts                            a span on findByEmail
    └── handlers.ts                        renamed spans, and the user id
```

Neither Docker nor Nix starts the API itself. The API runs directly on your
machine, as it did in the last track, and sends its telemetry to the stack. So
you can still edit your code and reload it the same way as before.

## How the chapters work

Each chapter starts with a problem, builds one idea, and ends with something
you can run. Read them in order, because each one starts with the project as
the previous chapter left it.

The first three chapters do not change your code. They explain the words,
write the config files, and start the stack. The next five change the API, one
idea each, and check the result in Grafana.

## Roadmap

1. [Traces, logs and metrics](/learn/observability/01-traces-logs-metrics)
2. [The stack's configs](/learn/observability/02-the-stacks-configs)
3. [Running the stack](/learn/observability/03-running-the-stack)
4. [Exporting](/learn/observability/04-exporting)
5. [Filling the trace](/learn/observability/05-filling-the-trace)
6. [When login fails](/learn/observability/06-when-login-fails)
7. [Metrics from spans](/learn/observability/07-metrics-from-spans)
8. [The dashboard](/learn/observability/08-the-dashboard)

## What this track leaves out

A stack on your laptop is not ready for production. These are the main gaps:

- Alerting. Grafana can send you an alert when failed logins suddenly rise.
  That needs a contact point and a rule, and neither one teaches you anything
  about Effect.
- Sampling and retention. This stack keeps every request, and everything stays
  in `.data/` until you delete it. A busy service keeps only some of its
  traces and deletes the rest after a while.
- Security. Grafana here has no login, gives everyone admin rights, and
  listens only on `127.0.0.1`. That is right for one laptop and wrong for
  anything shared.
- Effect's own `Metric` module. You can define your own counters and gauges,
  and they work with this exporter too. This track does not use them, because
  spans already carry what the dashboard needs.

## Where to go next

If you want the same API with a frontend and a typed client, see the
[Fullstack Monorepo](/learn/fullstack-monorepo) track. If you want to see the
habits that undo all of this, the [anti-patterns](/learn/anti-patterns) track
collects them.
