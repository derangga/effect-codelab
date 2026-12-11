---
title: Metrics from spans
order: 7
slug: 07-metrics-from-spans
summary: How the collector turns spans into series for request rate, errors and duration, what Prometheus calls them, and the three queries the dashboard uses.
---

A trace explains one request. The next question is about all requests: how many
logins fail per minute, and is that more than usual? One trace cannot answer
that, and you do not want to open a thousand traces to count them.

The usual answer is to add counters to the code. You add one to a counter when a
login fails, add one to another counter when it succeeds, and put a timer around
the handler. That works, but it means more code in every handler, and you might
forget one.

This API does not need that. Every request is already a span, and a span records
three things that a metric needs: that the request happened, how long it took,
and whether it failed. Every span passes through the collector, so the collector
can count them there. You do not change any line of the API in this chapter.

## The connector

You already wrote the config that does this in [the stack's configs](/learn/observability/02-the-stacks-configs).
Here is that part again, on its own:

```yaml
connectors:
  spanmetrics:
    metrics_flush_interval: 15s
    dimensions:
      - name: http.route
      - name: http.response.status_code
    histogram:
      explicit:
        buckets: [5ms, 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, 2.5s, 5s]
```

A connector links two pipelines. The traces pipeline lists `spanmetrics` as one
of its exporters, so the connector receives every span. The metrics pipeline lists
it as one of its receivers, so that pipeline takes whatever the connector
produces. For each span, the connector does two things.

First, it adds one to a counter named `calls`. A counter is a number that only
goes up. Second, it records how long the span took in a histogram named
`duration`. A histogram does not keep each value. Instead, it counts how many
values fall into each range, such as "between 50 and 100 milliseconds". Each
range is called a bucket. The `buckets` list sets these ranges, so it decides how
precise your answers about latency (how long requests take) can be.

Labels split every counter and histogram into separate series. A label is a name
with a value, and a series is the data for one combination of them. By default,
the connector splits by service name, span name, span kind and status. The
`dimensions` list adds more labels, taken from span attributes. This way you can
tell routes and HTTP statuses apart, and the span names do not need to include
them. `metrics_flush_interval` is how often the connector sends its totals on.
The default is one minute, and a chart that moves only once a minute is hard to
read.

## What Prometheus stores

The connector names its metrics `traces.span.metrics.calls` and
`traces.span.metrics.duration`. Prometheus does not allow dots in a name, so its
OTLP endpoint rewrites the names as it stores the data. Dots become underscores,
a counter gets `_total` at the end, and a histogram gets its unit added to its
name. The result is four series names:

```
traces_span_metrics_calls_total
traces_span_metrics_duration_milliseconds_bucket
traces_span_metrics_duration_milliseconds_count
traces_span_metrics_duration_milliseconds_sum
```

Label names follow the same rule: dots become underscores. Here is one real
series, for the login requests that got a 401:

```
traces_span_metrics_calls_total{
  span_name="http.server POST",
  span_kind="SPAN_KIND_SERVER",
  http_route="/login",
  http_response_status_code="401",
  status_code="STATUS_CODE_OK",
  service_name="effect-auth-api",
  job="effect-auth-api"
}
```

Notice two things. First, `status_code` is `STATUS_CODE_OK` on a 401, for the
reason given in the last chapter: the server span turns red only when the server
itself breaks. Second, `job` is a copy of the service name, which Prometheus adds
by itself.

You can ask Prometheus to list its metric names. This is a quick way to check
that the data from the connector is arriving:

```sh
curl -s 127.0.0.1:9090/api/v1/label/__name__/values
```

It prints exactly the four names above. In this setup, Prometheus does not scrape
anything (it does not go and fetch metrics from other programs), so it has no
metrics about itself. Those four are all it has.

## Three queries

PromQL is the query language of Prometheus. Three parts of it are enough for
everything on the dashboard.

`rate(x[1m])` takes a counter and returns how much it grows per second, averaged
over the last minute. A raw counter only goes up, so it is not useful on a chart.
The rate is what you actually want to see. The time window must include several of
the connector's flushes, which happen every 15 seconds. That is why one minute
works and ten seconds does not.

`sum by (label) (...)` adds series together and keeps only the labels you name.
For example, three series for one route, split by status, become one number for
that route.

`histogram_quantile(0.95, ...)` uses the buckets to estimate the time that 95% of
requests stayed under. This value is called the 95th percentile, or p95. The
function needs the `le` label, which is the upper limit of each bucket, so your
`sum by` has to keep `le`.

The first query is the request rate for each route:

```
sum by (http_route) (
  rate(traces_span_metrics_calls_total{span_kind="SPAN_KIND_SERVER"}[1m])
)
```

The `span_kind` filter is important. Without it, the query counts every span, and
one login alone creates six of them, so the numbers come out several times too
high. The server spans are the ones that stand for requests.

The second query is failed logins per second:

```
sum(
  rate(traces_span_metrics_calls_total{
    span_name="AuthHandlers.login", status_code="STATUS_CODE_ERROR"
  }[1m])
)
```

This query reads the handler span from the last chapter, because that is the span
where a failed login becomes an error. This is also why the naming rule
mattered: `AuthHandlers.login` is a label value that you filter on, so it has to
be the same string everywhere.

The third query is the 95th percentile latency for each route:

```
histogram_quantile(0.95,
  sum by (le, http_route) (
    rate(traces_span_metrics_duration_milliseconds_bucket{
      span_kind="SPAN_KIND_SERVER"
    }[1m])
  )
)
```

## Run the queries

These three queries are the whole dashboard. This script runs them against the
HTTP API of Prometheus, so you can see the numbers before you have a chart. Save
it as `observability/query.ts`:

```ts twoslash
// observability/query.ts
import { Effect, Schema } from 'effect'

const queries = {
  'requests per second, by route':
    'sum by (http_route) (rate(traces_span_metrics_calls_total{span_kind="SPAN_KIND_SERVER"}[1m]))',
  'failed logins per second':
    'sum(rate(traces_span_metrics_calls_total{span_name="AuthHandlers.login",status_code="STATUS_CODE_ERROR"}[1m]))',
  'p95 latency in ms, by route':
    'histogram_quantile(0.95, sum by (le, http_route) (rate(traces_span_metrics_duration_milliseconds_bucket{span_kind="SPAN_KIND_SERVER"}[1m])))',
}

const PrometheusResult = Schema.Struct({
  data: Schema.Struct({
    result: Schema.Array(
      Schema.Struct({
        metric: Schema.Record(Schema.String, Schema.String),
        value: Schema.Tuple([Schema.Number, Schema.String]),
      }),
    ),
  }),
})

const run = Effect.fn('run')(function* (title: string, expr: string) {
  const url = `http://127.0.0.1:9090/api/v1/query?query=${encodeURIComponent(expr)}`
  const { data } = yield* Effect.tryPromise(() =>
    fetch(url).then((response) => response.json()),
  ).pipe(Effect.flatMap(Schema.decodeUnknownEffect(PrometheusResult)))

  console.log(title)
  if (data.result.length === 0) console.log('  no data yet')
  for (const { metric, value } of data.result) {
    const label = Object.values(metric).join(' ') || 'total'
    console.log(`  ${label.padEnd(12)} ${Number(value[1]).toFixed(2)}`)
  }
})

const program = Effect.forEach(
  Object.entries(queries),
  ([title, expr]) => run(title, expr),
  { discard: true },
)

Effect.runPromise(program)
```

The rates only mean something after a minute of traffic. Send some requests, then
wait for the next flush:

```sh
for i in $(seq 1 20); do
  curl -s -X POST 127.0.0.1:3000/login -H 'content-type: application/json' \
    -d '{"email":"ada@example.com","password":"wrong"}' -o /dev/null
  curl -s -X POST 127.0.0.1:3000/login -H 'content-type: application/json' \
    -d '{"email":"ada@example.com","password":"Secret1"}' -o /dev/null
  sleep 2
done
sleep 20
bun observability/query.ts
```

```
requests per second, by route
  /register    0.02
  /me          0.02
  /login       0.84
failed logins per second
  total        0.43
p95 latency in ms, by route
  /me          NaN
  /register    NaN
  /login       97.50
```

Your numbers will be different, but the pattern should be the same. `/login` gets
almost all of the traffic. Failed logins happen at about half the rate of all
logins, because the loop sent one wrong password for every right one.
`/register` and `/me` show a very small rate, from the single request that each
got in the last minute, and `NaN` ("not a number") for p95. That is not an error.
With no recent requests, there are no samples to take a percentile of, and `NaN`
is how PromQL says so.

The p95 for `/login` is close to 100 milliseconds, although each login took about
60. The buckets cause this. Every login falls into the bucket from 50 to 100
milliseconds. Prometheus does not know where each one sits inside that bucket, so
it assumes they are spread evenly. That puts the estimate near the top of the
bucket. Smaller buckets around the times you care about give a more precise
answer, but they create more series.

A request that matches no route, such as a mistyped URL, has no `http.route`. It
shows up as a row with no label.

## What people get wrong

Using these numbers as exact figures. They are calculated from spans, so they
have three limits. A rate is an average over the time window. A percentile is an
estimate within a bucket. And the counters live in the collector's memory, so a
restart sets them back to zero. `rate` handles that reset without a spike, but a
total that you read yourself does not.

If you need an exact count, count it in your code with Effect's `Metric` module.
The exporter from [exporting](/learn/observability/04-exporting) sends those
metrics too, once `OTEL_METRICS_EXPORTER=otlp` is set.

## Next

Each of the three queries deserves a chart.
[The dashboard](/learn/observability/08-the-dashboard) sets them up as a Grafana
dashboard loaded from a JSON file. It also shows how to edit the dashboard in the
browser and copy the change back into the file.
