---
title: The stack's configs
order: 2
slug: 02-the-stacks-configs
summary: Every config file for the collector, Tempo, Loki, Prometheus and Grafana, written out in full, and the reason for each port number.
---

There are five programs, five config files, and two ways to run them. The next
chapter starts the programs with Docker or with Nix, and you should not have
to keep two sets of config files matching.

So you write the files once, here, and both runners, Docker and Nix, read the
same copies. The only things that differ between the two are addresses. Inside
Docker, the collector reaches Tempo at `tempo:4417`. With Nix, everything runs
directly on your machine, so the address is `localhost:4417`. Those few values
come from environment variables, and each runner sets its own.

Make the folders first:

```sh
mkdir -p observability/grafana/provisioning/datasources
mkdir -p observability/grafana/provisioning/dashboards
```

## The port plan

Ports are easy to get wrong, so decide on them before you read any file. With
Docker, each program has its own network and could use its default port. With
Nix, all five share your machine, and two programs that want the same default
port cannot both start. One plan has to work for both, so that every URL in
this track is the same with either one.

| Port | Program | What it is |
| --- | --- | --- |
| 3000 | your API | already taken, from the last track |
| 3001 | Grafana | its default is 3000, which the API uses |
| 4317 | collector | OTLP over gRPC |
| 4318 | collector | OTLP over HTTP, the one the API uses |
| 13133 | collector | health check, so a runner can ask if it is ready |
| 3200 | Tempo | its HTTP API |
| 4417 | Tempo | OTLP over gRPC, from the collector |
| 4418 | Tempo | OTLP over HTTP |
| 9096 | Tempo | its internal gRPC |
| 3100 | Loki | its HTTP API |
| 9095 | Loki | its internal gRPC |
| 9090 | Prometheus | its HTTP API |

Three of those changes need an explanation. Tempo can receive OTLP itself, and
by default it uses ports 4317 and 4318, the same two that the collector needs.
So Tempo's two ports move to 4417 and 4418. That leaves the standard numbers
for the collector, which is the program your API talks to. Also, Tempo and
Loki both use 9095 as the default for their internal gRPC port, so Tempo moves
to 9096.

Here is the plan as code, with a check that no two services share a port. Save
it as `observability/ports.ts`:

```ts twoslash
// observability/ports.ts
const ports = {
  api: 3000,
  grafana: 3001,
  tempoHttp: 3200,
  lokiHttp: 3100,
  prometheus: 9090,
  collectorGrpc: 4317,
  collectorHttp: 4318,
  collectorHealth: 13133,
  tempoOtlpGrpc: 4417,
  tempoOtlpHttp: 4418,
  tempoGrpc: 9096,
  lokiGrpc: 9095,
} as const

const owners = new Map<number, string>()
for (const [name, port] of Object.entries(ports)) {
  const taken = owners.get(port)
  if (taken !== undefined) {
    throw new Error(`${name} and ${taken} both want port ${port}`)
  }
  owners.set(port, name)
}

console.log(`${owners.size} ports, no two services share one`)
```

`bun observability/ports.ts` prints `12 ports, no two services share one`.
Change `tempoGrpc` back to `9095`, and the script stops with
`error: lokiGrpc and tempoGrpc both want port 9095`. Without this check, you
would find this problem under Nix, as a startup error from a program you did
not write.

## Three kinds of variable

The files below contain `${...}` placeholders, which each program replaces
with the value of an environment variable. There are three kinds of variable,
and it helps to know them before you read the files.

`BIND_ADDR` is the address a program listens on. It defaults to `127.0.0.1`,
so nothing outside your machine can reach the program. Docker sets it to
`0.0.0.0`, which means "all addresses". It has to, because inside a container
`127.0.0.1` means the container itself, so nothing else could connect. Docker
then publishes the ports only on your own machine's `127.0.0.1`, so they are
still closed to the outside.

`DATA_DIR` is the folder where Tempo, Loki and Prometheus store their data.
Docker mounts your `.data/` folder at `/data`, which means the container sees
it under that name. Nix uses the full path of the same folder. Either way, the
data ends up in `.data/`, and deleting that folder resets everything.

`TEMPO_ENDPOINT`, `LOKI_ENDPOINT`, `PROMETHEUS_ENDPOINT` and the three `*_URL`
variables hold the host names. They are the only values that differ between
the runners.

Each program has its own way to write a variable:

- The collector writes `${env:NAME}`.
- Tempo and Loki write `${NAME}`. They replace it only when started with
  `-config.expand-env=true`, which the next chapter passes.
- Grafana writes `$NAME`. To write a real dollar sign, you double it to `$$`.
  This matters in the data sources file below.

## The collector

The collector is the only address your API knows. Its config declares
everything it does in three lists: where data comes in, what happens to it,
and where it goes out.

```yaml title="observability/otelcol.yaml"
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: ${env:BIND_ADDR:-127.0.0.1}:4317
      http:
        endpoint: ${env:BIND_ADDR:-127.0.0.1}:4318

processors:
  batch: {}

connectors:
  # Turns every span into a call counter and a duration histogram.
  spanmetrics:
    metrics_flush_interval: 15s
    dimensions:
      - name: http.route
      - name: http.response.status_code
    histogram:
      explicit:
        buckets: [5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2.5s, 5s]

exporters:
  otlp/tempo:
    endpoint: ${env:TEMPO_ENDPOINT}
    tls:
      insecure: true
  otlphttp/loki:
    endpoint: ${env:LOKI_ENDPOINT}/otlp
  otlphttp/prometheus:
    endpoint: ${env:PROMETHEUS_ENDPOINT}/api/v1/otlp

extensions:
  health_check:
    endpoint: ${env:BIND_ADDR:-127.0.0.1}:13133

service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/tempo, spanmetrics]
    metrics:
      receivers: [otlp, spanmetrics]
      processors: [batch]
      exporters: [otlphttp/prometheus]
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/loki]
```

`receivers` is where data comes in. `otlp` listens on port 4317 for gRPC and
on 4318 for HTTP, and the API will use HTTP.

`exporters` is where data goes out, with one entry for each backend. The part
after the slash is only a name, so that `otlp/tempo` and `otlphttp/loki` can
be told apart in the pipelines. A pipeline is the route that one kind of data
takes through the collector.

Tempo accepts gRPC without encryption, so the config says `insecure: true`.
This only means "no TLS", on a connection that never leaves your machine. Loki
and Prometheus both accept OTLP over HTTP under a fixed path, `/otlp` and
`/api/v1/otlp`. The exporter adds `/v1/logs` or `/v1/metrics` after that path.

`connectors` is the unusual one. A connector is an exporter in one pipeline
and a receiver in another. This lets data cross from one signal to another,
where a signal means one of the three kinds of data: traces, metrics or logs.
`spanmetrics` is how spans become metrics, and [Metrics from
spans](/learn/observability/07-metrics-from-spans) explains it. The
`dimensions` list names the span attributes that become labels on those
metrics. A label is a named value that you can filter a metric by. Leave the
list as it is for now.

`service.pipelines` connects all the parts, and it is the place to look when
data goes missing. Traces go to Tempo and also, through `spanmetrics`, into
the metrics pipeline. Logs go to Loki. Metrics go to Prometheus. They come
from the connector and from anything the app sends directly, which for now is
nothing.

The `health_check` extension answers on port 13133, so a runner can ask
whether the collector is ready.

## Tempo

Tempo stores traces. Here it runs as a single program and saves to your local
disk, so its config is short.

```yaml title="observability/tempo.yaml"
stream_over_http_enabled: true

server:
  http_listen_address: ${BIND_ADDR:-127.0.0.1}
  http_listen_port: 3200
  grpc_listen_address: ${BIND_ADDR:-127.0.0.1}
  grpc_listen_port: 9096

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: ${BIND_ADDR:-127.0.0.1}:4417
        http:
          endpoint: ${BIND_ADDR:-127.0.0.1}:4418

storage:
  trace:
    backend: local
    wal:
      path: ${DATA_DIR}/tempo/wal
    local:
      path: ${DATA_DIR}/tempo/blocks
```

`distributor.receivers.otlp` sets the ports where Tempo receives traces, moved
to 4417 and 4418 as in the plan. `storage` keeps data under `DATA_DIR`. Spans
that just arrived go into a write-ahead log, a file that saves data as soon as
it comes in. Older spans go into blocks. `stream_over_http_enabled` lets
Grafana show search results while they are still arriving.

## Loki

Loki stores logs, and one part of its config matters more than the rest.

```yaml title="observability/loki.yaml"
auth_enabled: false

server:
  http_listen_address: ${BIND_ADDR:-127.0.0.1}
  http_listen_port: 3100
  grpc_listen_address: ${BIND_ADDR:-127.0.0.1}
  grpc_listen_port: 9095

common:
  instance_addr: 127.0.0.1
  path_prefix: ${DATA_DIR}/loki
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
  storage:
    filesystem:
      chunks_directory: ${DATA_DIR}/loki/chunks
      rules_directory: ${DATA_DIR}/loki/rules

schema_config:
  configs:
    - from: "2024-01-01"
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h

limits_config:
  allow_structured_metadata: true
```

`common` sets up Loki as a single program: one instance, a ring (Loki's list
of running instances) held in memory, and files on your local disk.
`grpc_listen_port` is the 9095 that Tempo gave up.

The part that matters is `schema_config` and `allow_structured_metadata`. Loki
groups logs into streams and indexes only a few labels for each stream. It
keeps everything else as **structured metadata**: values attached to each
record that you can search, but that Loki does not index.

Logs sent over OTLP arrive with fields like `trace_id` and `span_id`, and Loki
stores those as structured metadata. That needs schema `v13` and the `tsdb`
store, which is why the config spells out the schema instead of leaving it to
a default. These two ids are what link a log line to its trace, and nothing in
the later chapters works without them.

## Prometheus

Prometheus is different from the others. It takes almost all of its settings
from the command line, which the next chapter writes, so its file is nearly
empty.

```yaml title="observability/prometheus.yaml"
# Prometheus will not start without a config file. Nothing is scraped here,
# because the collector pushes its data in over OTLP.
global:
  evaluation_interval: 15s
```

The file exists because Prometheus refuses to start without one. It exits with
`Error loading config (--config.file=prometheus.yml)`. Normally this file
lists what to scrape, meaning where Prometheus should go to fetch metrics.
Here Prometheus scrapes nothing, because the collector pushes metrics to it
over OTLP. To accept them, Prometheus needs a command-line flag,
`--web.enable-otlp-receiver`, not a setting in this file.

## Grafana

You configure Grafana with environment variables and with **provisioning**, a
folder of YAML files that it reads at startup to create data sources and
dashboards. A data source is a connection from Grafana to a backend. So you do
not set anything up by clicking, and a fresh copy of the project starts with
everything in place.

The data sources come first.

```yaml title="observability/grafana/provisioning/datasources/datasources.yaml"
apiVersion: 1

datasources:
  - name: Tempo
    uid: tempo
    type: tempo
    access: proxy
    url: $TEMPO_URL
    jsonData:
      tracesToLogsV2:
        datasourceUid: loki
        spanStartTimeShift: -5m
        spanEndTimeShift: 5m
        customQuery: true
        query: '{service_name="$${__span.tags["service.name"]}"} | trace_id="$${__trace.traceId}"'

  - name: Loki
    uid: loki
    type: loki
    access: proxy
    url: $LOKI_URL
    jsonData:
      derivedFields:
        - name: trace_id
          matcherType: label
          matcherRegex: trace_id
          url: "$${__value.raw}"
          datasourceUid: tempo
          urlDisplayLabel: Open trace

  - name: Prometheus
    uid: prometheus
    type: prometheus
    access: proxy
    url: $PROMETHEUS_URL
    isDefault: true
```

Each data source has a fixed `uid`, so that other config can refer to it by
that name. The URLs are `$TEMPO_URL`, `$LOKI_URL` and `$PROMETHEUS_URL`, the
three that differ between runners.

The two blocks under `jsonData` create the links between traces and logs, and
they are the main reason to use provisioning at all.

`tracesToLogsV2` on Tempo adds a button to every span that opens Loki. The
`query` is what the button runs: it finds logs from the same service whose
`trace_id` matches the trace you are looking at.

The `$$` is the doubled dollar sign from earlier. Without it, Grafana would
read `${__trace.traceId}` as one of its own environment variables, find
nothing, and send an empty query. Written as `$$`, the text reaches Tempo's
own template, which fills in the real id.

`derivedFields` on Loki links in the other direction. It turns the `trace_id`
field of a log record into a link that opens that trace in Tempo.
`matcherType: label` means "look in the record's labels and structured
metadata", which is where the id is.

The second file is for dashboards. It tells Grafana which folder to load them
from.

```yaml title="observability/grafana/provisioning/dashboards/dashboards.yaml"
apiVersion: 1

providers:
  - name: auth-api
    type: file
    allowUiUpdates: true
    options:
      path: $GF_PATHS_PROVISIONING/dashboards
```

The `path` is the folder that contains this file, so Grafana loads any `.json`
file you put next to it as a dashboard. There are none yet, and [The
dashboard](/learn/observability/08-the-dashboard) writes the first one.
`allowUiUpdates: true` lets you edit a provisioned dashboard in the browser,
and that chapter shows how to copy your edit back into the file.

## What people get wrong

People write a host name into a shared file. For example, `localhost:4417` in
`otelcol.yaml` works with Nix but breaks with Docker. Inside the collector's
container, `localhost` means the collector itself, and Tempo is somewhere
else. You get a "connection refused" error while the stack runs, and nothing
in the file looks wrong. Any address of another program belongs in a variable,
and the runner sets it.

## Next

Six files now describe the stack, but nothing is running yet. [Running the
stack](/learn/observability/03-running-the-stack) starts it, with Docker or
with Nix, and checks that all five programs are up.
