---
title: Running the stack
order: 3
slug: 03-running-the-stack
summary: Start the collector, Tempo, Loki, Prometheus and Grafana with Docker or with Nix, then check that all five respond.
---

The config files describe five programs. Something has to start them, wait
until each one is ready, and stop them again. There are two common ways to do
that on a laptop. Docker runs each program in a container, an isolated space
with its own files and network. Nix runs the same programs directly on your
machine, in a shell that exists only inside this folder.

You need only one of them. Both read the same files from `observability/`,
store their data in the same `.data/` folder, and listen on the same ports. So
nothing after this chapter depends on which one you pick.

First, keep that stored data out of git. Add one line to `.gitignore`:

```sh
.data/
```

## Start the stack

Pick a tab. You can skip the other one unless you want it later.

#### Tab: Docker

Docker Compose lets you describe all five programs in one file. Save it as
`docker-compose.yml`:

```yaml title="docker-compose.yml"
services:
  tempo:
    image: grafana/tempo:2.7.2
    command: ["-config.file=/etc/observability/tempo.yaml", "-config.expand-env=true"]
    environment:
      BIND_ADDR: 0.0.0.0
      DATA_DIR: /data
    volumes:
      - ./observability:/etc/observability:ro
      - ./.data:/data
    ports:
      - "127.0.0.1:3200:3200"

  loki:
    image: grafana/loki:3.4.5
    command: ["-config.file=/etc/observability/loki.yaml", "-config.expand-env=true"]
    environment:
      BIND_ADDR: 0.0.0.0
      DATA_DIR: /data
    volumes:
      - ./observability:/etc/observability:ro
      - ./.data:/data
    ports:
      - "127.0.0.1:3100:3100"

  prometheus:
    image: prom/prometheus:v3.5.0
    command:
      - --config.file=/etc/observability/prometheus.yaml
      - --storage.tsdb.path=/data/prometheus
      - --web.enable-otlp-receiver
    volumes:
      - ./observability:/etc/observability:ro
      - ./.data:/data
    ports:
      - "127.0.0.1:9090:9090"

  otelcol:
    image: ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-contrib:0.124.0
    command: ["--config=/etc/observability/otelcol.yaml"]
    environment:
      BIND_ADDR: 0.0.0.0
      TEMPO_ENDPOINT: tempo:4417
      LOKI_ENDPOINT: http://loki:3100
      PROMETHEUS_ENDPOINT: http://prometheus:9090
    volumes:
      - ./observability:/etc/observability:ro
    ports:
      - "127.0.0.1:4317:4317"
      - "127.0.0.1:4318:4318"
      - "127.0.0.1:13133:13133"
    depends_on: [tempo, loki, prometheus]

  grafana:
    image: grafana/grafana:12.0.7
    environment:
      TEMPO_URL: http://tempo:3200
      LOKI_URL: http://loki:3100
      PROMETHEUS_URL: http://prometheus:9090
      GF_PATHS_DATA: /data/grafana
      GF_PATHS_PROVISIONING: /etc/observability/grafana/provisioning
      GF_SERVER_HTTP_PORT: "3001"
      GF_AUTH_ANONYMOUS_ENABLED: "true"
      GF_AUTH_ANONYMOUS_ORG_ROLE: Admin
      GF_AUTH_DISABLE_LOGIN_FORM: "true"
      GF_PLUGINS_PREINSTALL_DISABLED: "true"
    volumes:
      - ./observability:/etc/observability:ro
      - ./.data:/data
    ports:
      - "127.0.0.1:3001:3001"
    depends_on: [tempo, loki, prometheus]
```

An image is the package that a container starts from, and its tag names the
version. Every image tag here is exact, never `latest`, and each one is the
same release that the Nix tab uses. Only the collector's image comes from a
different place. Docker Hub never published `0.124.0` (its tags jump from
`0.123.0` to `0.126.0`), so the image comes from the project's own registry,
`ghcr.io`, with the same version number.

Each service mounts `observability/` at `/etc/observability` as read-only.
Tempo, Loki, Prometheus and Grafana also mount `.data/` at `/data`, which is
the `DATA_DIR` the configs expect. The `environment` blocks set the variables
from the last chapter: `BIND_ADDR: 0.0.0.0`, and the three kinds of host name.
Here the host names are service names, such as `tempo` and `loki`.

All the `ports` lines start with `127.0.0.1`. Without it, Docker would open
the ports on every network interface, and Grafana here has no login.
`depends_on` starts Tempo, Loki and Prometheus before the collector and
Grafana. But it only sets the order of starting. It does not wait for them to
be ready, so the collector keeps retrying until they are.

Start the stack with the first command, and stop it with the second:

```sh
docker compose up -d
docker compose down
```

`down` removes the containers and keeps `.data/`.

#### Tab: Nix

Nix needs two files. The first one says which programs to put in the shell.
Save it as `flake.nix`:

```nix title="flake.nix"
{
  description = "Local Grafana stack for backend-effect";

  inputs.nixpkgs.url = "github:NixOS/nixpkgs/ac62194c3917d5f474c1a844b6fd6da2db95077d";

  outputs = { self, nixpkgs }:
    let
      systems = [ "aarch64-darwin" "x86_64-darwin" "aarch64-linux" "x86_64-linux" ];
      forAll = f: nixpkgs.lib.genAttrs systems (system: f nixpkgs.legacyPackages.${system});
    in
    {
      devShells = forAll (pkgs: {
        default = pkgs.mkShell {
          packages = with pkgs; [
            bun
            process-compose
            opentelemetry-collector-contrib
            tempo
            grafana-loki
            prometheus
            grafana
          ];
          GRAFANA_HOME = "${pkgs.grafana}/share/grafana";
          PC_DISABLE_DOTENV = "1";
          shellHook = ''
            export DATA_DIR="$PWD/.data"
          '';
        };
      });
    };
}
```

A **flake** is a Nix project whose inputs are pinned, which means fixed to
exact versions. The only input here is `nixpkgs`, the Nix collection of
packages. It is pinned to a full commit instead of a branch name, because a
branch moves and a commit does not. So that one commit decides every version
below. The Docker tags in the other tab use these same numbers:

| Program | Version |
| --- | --- |
| `opentelemetry-collector-contrib` | 0.124.0 |
| `tempo` | 2.7.2 |
| `grafana-loki` | 3.4.5 |
| `prometheus` | 3.5.0 |
| `grafana` | 12.0.7 |

The Loki package is called `grafana-loki`. There is also a package called just
`loki`, but it is something unrelated.

`GRAFANA_HOME` points to Grafana's web files in the Nix store, the folder
where Nix keeps packages. Grafana needs to be told where they are. `shellHook`
runs when you enter the shell, and sets `DATA_DIR` to the full path of
`.data/`. `bun` is in the list so that you can run the API in the same shell.

`PC_DISABLE_DOTENV` is there for a less obvious reason. `process-compose` is a
program that starts and watches several other programs. By default, it reads
`.env` from the current folder and passes every variable in it to every
program it starts.

Your `.env` holds `JWT_SECRET`, which none of the five programs should see. It
will also hold the `OTEL_` lines below, and Tempo reads those standard
variables. Tempo would start sending its own spans to the collector. There,
the connector in [Metrics from
spans](/learn/observability/07-metrics-from-spans) would count them as if they
were requests. Setting `PC_DISABLE_DOTENV` to `1` makes `process-compose`
ignore `.env`.

The second file is for `process-compose`. Save it as `process-compose.yaml`:

```yaml title="process-compose.yaml"
version: "0.5"

environment:
  - TEMPO_ENDPOINT=localhost:4417
  - LOKI_ENDPOINT=http://localhost:3100
  - PROMETHEUS_ENDPOINT=http://localhost:9090
  - TEMPO_URL=http://localhost:3200
  - LOKI_URL=http://localhost:3100
  - PROMETHEUS_URL=http://localhost:9090

processes:
  tempo:
    command: tempo -config.file=observability/tempo.yaml -config.expand-env=true
    readiness_probe:
      http_get: { host: 127.0.0.1, port: 3200, path: /ready }
      initial_delay_seconds: 5
      period_seconds: 3
      failure_threshold: 30

  loki:
    command: loki -config.file=observability/loki.yaml -config.expand-env=true
    readiness_probe:
      http_get: { host: 127.0.0.1, port: 3100, path: /ready }
      initial_delay_seconds: 5
      period_seconds: 3
      failure_threshold: 30

  prometheus:
    command: >-
      prometheus
      --config.file=observability/prometheus.yaml
      --storage.tsdb.path=$DATA_DIR/prometheus
      --web.listen-address=127.0.0.1:9090
      --web.enable-otlp-receiver
    readiness_probe:
      http_get: { host: 127.0.0.1, port: 9090, path: /-/ready }
      period_seconds: 3
      failure_threshold: 30

  otelcol:
    command: otelcol-contrib --config=observability/otelcol.yaml
    depends_on:
      tempo: { condition: process_healthy }
      loki: { condition: process_healthy }
      prometheus: { condition: process_healthy }
    readiness_probe:
      http_get: { host: 127.0.0.1, port: 13133, path: / }
      period_seconds: 3
      failure_threshold: 30

  grafana:
    command: grafana server --homepath $GRAFANA_HOME
    environment:
      - GF_PATHS_DATA=$DATA_DIR/grafana
      - GF_PATHS_LOGS=$DATA_DIR/grafana/log
      - GF_PATHS_PLUGINS=$DATA_DIR/grafana/plugins
      - GF_PATHS_PROVISIONING=$PWD/observability/grafana/provisioning
      - GF_SERVER_HTTP_ADDR=127.0.0.1
      - GF_SERVER_HTTP_PORT=3001
      - GF_AUTH_ANONYMOUS_ENABLED=true
      - GF_AUTH_ANONYMOUS_ORG_ROLE=Admin
      - GF_AUTH_DISABLE_LOGIN_FORM=true
      - GF_PLUGINS_PREINSTALL_DISABLED=true
    depends_on:
      tempo: { condition: process_healthy }
      loki: { condition: process_healthy }
      prometheus: { condition: process_healthy }
    readiness_probe:
      http_get: { host: 127.0.0.1, port: 3001, path: /api/health }
      period_seconds: 3
      failure_threshold: 30
```

The `environment` block at the top holds the host names from the last chapter,
and here every one is `localhost`. Each process runs a program with the shared
config file, plus the flags for anything that file could not hold. Prometheus
gets two such flags. `--web.enable-otlp-receiver` turns on the OTLP endpoint
that the collector sends metrics to. `--storage.tsdb.path` makes it store its
data in `.data/`.

A `readiness_probe` is a request that `process-compose` repeats until it
succeeds. `depends_on` with `process_healthy` makes a process wait until the
probes of the processes it depends on have succeeded. So the collector and
Grafana both wait for the three backends.

Grafana has the most settings. The `GF_PATHS_*` variables move its database,
logs and plugins into `.data/`. `GF_PATHS_PROVISIONING` must be a full path
built from `$PWD`. Grafana reads a relative path from its install folder in
the Nix store, and finds nothing there. `GF_PLUGINS_PREINSTALL_DISABLED` stops
Grafana from downloading extra apps at startup. The last four settings give
everyone admin access with no login form, on `127.0.0.1:3001`.

Nix only sees files that git tracks, so add the three before you use them:

```sh
git add flake.nix process-compose.yaml
```

Then enter the shell and start everything. The first time, `nix develop`
downloads the programs from a binary cache, a server with ready-built
packages. This takes a few minutes. It also writes `flake.lock`, which records
the exact versions of the inputs. Add that file to git too, so that the lock
stays with the project.

```sh
nix develop
process-compose up
```

`process-compose up` shows the five processes in your terminal. To stop them,
run `process-compose down` from a second terminal in the same folder. If you
prefer plain log output, pass `-t=false` to `up`.

### The environment lines

Go back to `.env`, which already holds `JWT_SECRET`, and add four lines.
Nothing reads them yet. You use them in
[Exporting](/learn/observability/04-exporting).

```sh
OTEL_SERVICE_NAME=effect-auth-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://127.0.0.1:4318
OTEL_TRACES_EXPORTER=otlp
OTEL_LOGS_EXPORTER=otlp
```

These are the standard OpenTelemetry names, so they mean the same thing to any
OpenTelemetry tool. The endpoint is the collector's HTTP port from the port
plan.

### Check that it is up

Tempo and Loki take about 20 seconds to get ready, so a check right after
startup reports them as down. Save this as `observability/check-stack.ts` and
run it:

```ts twoslash
// observability/check-stack.ts
import { Effect } from 'effect'

const services = [
  { name: 'collector', url: 'http://127.0.0.1:13133/' },
  { name: 'tempo', url: 'http://127.0.0.1:3200/ready' },
  { name: 'loki', url: 'http://127.0.0.1:3100/ready' },
  { name: 'prometheus', url: 'http://127.0.0.1:9090/-/ready' },
  { name: 'grafana', url: 'http://127.0.0.1:3001/api/health' },
]

const probe = (service: (typeof services)[number]) =>
  Effect.tryPromise(() => fetch(service.url)).pipe(
    Effect.map((response) => response.ok),
    Effect.timeout('2 seconds'),
    Effect.orElseSucceed(() => false),
    Effect.map((up) => ({ name: service.name, up })),
  )

const program = Effect.gen(function* () {
  const results = yield* Effect.forEach(services, probe, {
    concurrency: 'unbounded',
  })
  for (const { name, up } of results) {
    console.log(`${up ? 'up  ' : 'DOWN'} ${name}`)
  }
  const down = results.filter((result) => !result.up)
  if (down.length > 0) {
    return yield* Effect.fail(`not ready: ${down.map((r) => r.name).join(', ')}`)
  }
})

Effect.runPromise(program)
```

```sh
bun observability/check-stack.ts
```

```
up   collector
up   tempo
up   loki
up   prometheus
up   grafana
```

The script checks all five programs at the same time and gives each one two
seconds to answer. If a program is down or too slow, the script reports it as
`DOWN` instead of waiting forever. If any program is down, the script ends
with the names of those programs and a non-zero exit code, which means it
failed.

Open [http://127.0.0.1:3001](http://127.0.0.1:3001). Grafana opens without a
login, and **Connections > Data sources** lists Loki, Prometheus and Tempo.
All three were created from the YAML in the last chapter.

## What people get wrong

People change a config file and expect the running stack to notice. Tempo,
Loki, the collector and Prometheus read their files only once, at startup.
With Docker, run `docker compose restart` after you edit one. With Nix,
`process-compose process restart` runs a program again, but keeps the
process-compose file it loaded at the start. So if you edit
`process-compose.yaml` itself, run `process-compose down` and then `up`.

## Next

Five programs are running, but nothing is sending them data yet.
[Exporting](/learn/observability/04-exporting) adds the one layer that makes
the API send its first trace, and shows what that trace is missing.
