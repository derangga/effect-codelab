---
title: Traces, logs and metrics
order: 1
slug: 01-traces-logs-metrics
summary: What a log record, a span, a trace and a metric are, how they travel, and what Effect already records before you install anything.
---

`POST /login` takes 300 milliseconds, and you want to know why. The console
gives you one line:

```
[10:21:44.062] INFO (#31) http.span=312ms: Sent HTTP response {
  "http.method": "POST",
  "http.url": "/login",
  "http.status": 200,
}
```

That is one number for the whole request. Did the time go to the database, the
password hash, or the token? The line cannot say, because the server wrote it
after all three had finished.

Observability means recording enough while your code runs that you can answer
that question later. It uses three kinds of record: logs, traces and metrics.
This chapter explains each one, easiest first. Then it shows how they get from
your process to a place where you can read them.

## A log record

You have seen this one before. A **log record**, or log for short, describes a
single event. It has a time, a severity such as `INFO` or `ERROR`, a message,
and some named fields. The line above is a log record, written by
`Effect.log`.

Logs are good at telling you what happened. They are bad at telling you which
request it happened to. If 50 logins arrive together, they write 50
`Sent HTTP response` lines, all mixed together. Nothing links a line to the
request that wrote it.

## A span

A **span** is one timed step of work. It has a name, a start time, a duration,
and a status of `ok` or `error`. It can also carry **attributes**, which are
named values that you attach, such as a user id.

Spans can sit inside other spans. The login handler is one step. The database
lookup is another step inside it, so the lookup is a **child** of the handler.
Each span records which span it sits inside. That outer span is its
**parent**.

## A trace

A **trace** is all the spans that belong to one request. They all share one
**trace id**, a random string of 32 characters. Each span also has its own
**span id**. Because each span knows its parent, together the spans form a
tree.

```mermaid
flowchart TD
  A["http.server POST (312ms)"] --> B["AuthHandlers.login (311ms)"]
  B --> C["UserRepo.findByEmail (2ms)"]
  C --> D["sql.execute (1ms)"]
  B --> E["PasswordHasher.verify (305ms)"]
  B --> F["Tokens.issue (3ms)"]
```

A trace viewer draws that tree as a **waterfall**: one bar for each span,
placed along a timeline. Here you can see that almost all of the 300
milliseconds goes to `PasswordHasher.verify`. The log line could not tell you
that, and this is why spans come first in this track.

## A metric

A **metric** is a number measured over time, not tied to any one request. For
example, how many logins arrive each second, how many of them fail, or how
long the slowest 5% take.

A trace explains one request, and a metric describes all of them together. A
trace will not tell you that failures tripled at noon. A metric will not tell
you why. You want both, and you move from one to the other.

## How they travel

Your process only creates these records. Something else has to store them and
show them. The code in your process that sends records out is called an
**exporter**.

The exporters in this track use **OTLP**, the OpenTelemetry protocol. It is
plain HTTP: the exporter sends a batch of JSON in a `POST` request to
`/v1/traces`, `/v1/logs` or `/v1/metrics`. OTLP is an open format, so any
program that understands it can receive the data.

The program that receives it is a **collector**. This is a small program whose
job is to accept OTLP, process the data, and pass it on. Here the collector
sends traces to Tempo, logs to Loki, and metrics to Prometheus. These three
are **backends**, programs that each store one kind of record. Grafana reads
from all three and shows you the data.

```mermaid
flowchart LR
  A["Your API"] -->|"OTLP"| B["Collector"]
  B --> C["Tempo (traces)"]
  B --> D["Loki (logs)"]
  B --> E["Prometheus (metrics)"]
  C --> F["Grafana"]
  D --> F
  E --> F
```

Why use a collector, instead of letting the API send data to each backend?
With a collector, your process speaks one protocol to one address. Every
decision about where data goes is in a config file, which you can change
without changing the code. The collector can also do something that none of
these backends does: it turns spans into metrics as they pass through.
[Metrics from spans](/learn/observability/07-metrics-from-spans) uses this.

## What Effect records with nothing installed

Effect records spans and logs even when there is no exporter. `Effect.fn` with
a name creates a span every time the function runs, and `Effect.log` writes a
log record. With no exporter, Effect builds the spans in memory and nobody
reads them. The logs go to the console. You can see this for yourself, because
`Effect.currentSpan` gives you the span that is running now, and you can read
its details.

Save this as `observability/spans.ts`:

```ts twoslash
// observability/spans.ts
import { Effect } from 'effect'

const findUser = Effect.fn('UserRepo.findByEmail')(function* (email: string) {
  yield* Effect.log('looking up a user')
  const span = yield* Effect.currentSpan
  return { name: span.name, traceId: span.traceId, spanId: span.spanId }
})

const login = Effect.fn('AuthHandlers.login')(function* (email: string) {
  const span = yield* Effect.currentSpan
  //    ^?
  yield* Effect.annotateCurrentSpan('attempt', 1)
  const child = yield* findUser(email)
  return {
    outer: {
      name: span.name,
      traceId: span.traceId,
      spanId: span.spanId,
      attributes: Object.fromEntries(span.attributes),
    },
    child,
  }
})

Effect.runPromise(login('ada@example.com')).then(console.log)
```

Run it with `bun observability/spans.ts`. The ids are different on every run,
but the structure stays the same:

```
[16:48:34.318] INFO (#1): looking up a user
{
  outer: {
    name: "AuthHandlers.login",
    traceId: "1ec13c1e8ca2f2077e5ed449ed0e2d07",
    spanId: "9990eaa9c4b8f1a1",
    attributes: {
      attempt: 1,
    },
  },
  child: {
    name: "UserRepo.findByEmail",
    traceId: "1ec13c1e8ca2f2077e5ed449ed0e2d07",
    spanId: "919c17e91e981876",
  },
}
```

You see two spans with the same trace id and two different span ids. The
attribute is on the span it was added to.

The log line is how a log record looks in the console. It shows no trace id on
screen. Once you attach an exporter, the record gets one, because the exporter
reads the running span when it writes the record. [When login
fails](/learn/observability/06-when-login-fails) follows that link from a log
to its trace.

`Effect.annotateCurrentSpan` adds an attribute to whichever span is running.
Here the code calls it inside `login`, so the attribute goes on
`AuthHandlers.login` and not on the child.

## What people get wrong

People think they need the whole stack before they can start. But your code
already creates the spans and the logs, and the stack only decides where they
go. That is why the next two chapters can build the stack without changing a
line of the API.

It is also why a function with no name gets no span. `Effect.fn` with only a
function body, like the `bearer` middleware in the last track, is a plain
function to the tracer, the part of Effect that records spans. A span needs a
name so that you can find it later. [Filling the
trace](/learn/observability/05-filling-the-trace) goes back and names the
functions that the API left without one.

## Next

You now know the words. [The stack's
configs](/learn/observability/02-the-stacks-configs) writes the config files
for the five programs that store and show these records. It also explains why
each port number was chosen.
