---
title: The dashboard
order: 8
slug: 08-the-dashboard
summary: The three queries as a Grafana dashboard loaded from a file, shown in full, and how to edit it in the browser and copy the change back into the file.
---

The queries from the last chapter work, but a query is not something you keep
open on a second monitor to watch. A chart is. Grafana can show the three queries
as a dashboard, which is a page of charts. The only question is where to keep
that dashboard.

By default, you build a dashboard by clicking in the browser, and Grafana keeps
it in its own database. If you delete `.data/`, or give the project to a
colleague, the dashboard is gone. So this one is a file. Grafana reads it when it
starts. It already knows where to look, because the dashboards file from
[the stack's configs](/learn/observability/02-the-stacks-configs) points at the
folder that it sits in. A dashboard loaded from a file like this is called a
provisioned dashboard.

## The file

Save the new file next to the dashboards file, as
`observability/grafana/provisioning/dashboards/auth-api.json`:

```json title="observability/grafana/provisioning/dashboards/auth-api.json"
{
  "uid": "auth-api",
  "title": "Auth API",
  "tags": [
    "auth-api"
  ],
  "timezone": "browser",
  "schemaVersion": 41,
  "version": 1,
  "refresh": "10s",
  "time": {
    "from": "now-15m",
    "to": "now"
  },
  "panels": [
    {
      "id": 1,
      "type": "timeseries",
      "title": "Requests per second by route",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 9,
        "w": 8,
        "x": 0,
        "y": 0
      },
      "fieldConfig": {
        "defaults": {
          "unit": "reqps",
          "custom": {
            "lineWidth": 2,
            "fillOpacity": 0
          }
        },
        "overrides": []
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "sum by (http_route) (rate(traces_span_metrics_calls_total{span_kind=\"SPAN_KIND_SERVER\"}[1m]))",
          "legendFormat": "{{http_route}}"
        }
      ]
    },
    {
      "id": 2,
      "type": "timeseries",
      "title": "Failed logins per second",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 9,
        "w": 8,
        "x": 8,
        "y": 0
      },
      "fieldConfig": {
        "defaults": {
          "unit": "reqps",
          "custom": {
            "lineWidth": 2,
            "fillOpacity": 0
          }
        },
        "overrides": []
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "sum(rate(traces_span_metrics_calls_total{span_name=\"AuthHandlers.login\",status_code=\"STATUS_CODE_ERROR\"}[1m]))",
          "legendFormat": "failed logins"
        }
      ]
    },
    {
      "id": 3,
      "type": "timeseries",
      "title": "p95 latency by route",
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus"
      },
      "gridPos": {
        "h": 9,
        "w": 8,
        "x": 16,
        "y": 0
      },
      "fieldConfig": {
        "defaults": {
          "unit": "ms",
          "custom": {
            "lineWidth": 2,
            "fillOpacity": 0
          }
        },
        "overrides": []
      },
      "targets": [
        {
          "refId": "A",
          "datasource": {
            "type": "prometheus",
            "uid": "prometheus"
          },
          "expr": "histogram_quantile(0.95, sum by (le, http_route) (rate(traces_span_metrics_duration_milliseconds_bucket{span_kind=\"SPAN_KIND_SERVER\"}[1m])))",
          "legendFormat": "{{http_route}}"
        }
      ]
    }
  ]
}
```

The file is long because JSON is wordy, but it has only a few ideas in it. The
top level describes the dashboard: `uid` sets its address, `refresh` is how often
the charts reload, and `time` is the time range they show when you open it. Do
not change `uid` later, because the URL `http://127.0.0.1:3001/d/auth-api` is
built from it.

Each entry in `panels` is one chart. `type: "timeseries"` means a line chart over
time. `gridPos` places the chart on a grid that is 24 columns wide. `w: 8` is one
third of the width, so three panels with `x` set to 0, 8 and 16 fill one row.
`datasource` points at the Prometheus data source by the fixed `uid` that the
data sources file gave it.

Inside a panel, `targets` holds the queries. Each `expr` is a query from the last
chapter, character for character. `legendFormat` uses a label to name each line:
with `{{http_route}}`, the legend under the chart shows `/login` for the line of
that route. `fieldConfig.defaults.unit` sets how values are shown, so `reqps`
reads as "req/s" and `ms` as milliseconds. `fillOpacity: 0` leaves the area under
each line empty, so you can still read routes whose lines overlap.

Grafana picks up a new file in about ten seconds, with no restart. Send some
traffic with the loop from the last chapter, then open the dashboard:

![The Auth API dashboard in Grafana with three panels: requests per second by route, failed logins per second, and p95 latency by route, each showing lines for /login, /me and /register](/images/observability-dashboard.webp)

You get three charts from three queries, with no application code behind them.
The line for failed logins follows the wrong passwords you send, and the p95 for
`/me` is far lower than the other two.

## Edit the dashboard in the browser

A file is a good place to keep a dashboard, but a poor place to design one.
Grafana's editor shows the result while you work, so the usual way to change a
chart is to change it there. The dashboards file allows this with the line
`allowUiUpdates: true`.

Click **Edit** at the top right. Open a panel's menu and choose **Edit** to change
its query, title or unit. Then use **Save dashboard**.

It is important to understand where that save goes. It goes into Grafana's
database, under `.data/grafana/`, and the JSON file does not change. Now the
database and the file are different, and Grafana uses the database version until
someone edits the file. If you reset `.data/`, Grafana loads the file again and
your change is lost.

To keep the change, export the dashboard from Grafana and put it in the file.
Open the dashboard, then choose **Export** and **Export as JSON**:

![The Export dashboard JSON drawer in Grafana showing the dashboard as JSON, with a switch for exporting to another instance and buttons to download, copy or cancel](/images/observability-export-json.webp)

Leave **Export the dashboard to use in another instance** off. When it is on,
Grafana replaces the data source references with placeholders that another
Grafana is expected to fill in. The panels here point at a data source by its
fixed `uid` on purpose.

Choose **Download file** or **Copy to clipboard**, and replace the contents of
`auth-api.json` with what you got. The exported file is much longer than the one
above: in a test run it had 328 lines, compared with 125. It is the same
dashboard, with every default that Grafana fills in now written out, and it works
as it is. Within ten seconds Grafana loads it, and from then on the file and the
database match.

Now `git diff` shows exactly what you changed in the chart, which is the reason
for all these steps.

## Check the dashboard against real data

A query in a JSON file can be wrong without anyone noticing, because a chart with
a typo in its query just stays empty. This script reads the dashboard back from
Grafana, runs the query of every panel against Prometheus, and reports the ones
that return nothing. Save it as `observability/check-dashboard.ts`:

```ts twoslash
// observability/check-dashboard.ts
import { Effect, Schema } from 'effect'

const Dashboard = Schema.Struct({
  dashboard: Schema.Struct({
    panels: Schema.Array(
      Schema.Struct({
        title: Schema.String,
        targets: Schema.Array(Schema.Struct({ expr: Schema.String })),
      }),
    ),
  }),
})

const Series = Schema.Struct({
  data: Schema.Struct({ result: Schema.Array(Schema.Unknown) }),
})

const getJson = (url: string) =>
  Effect.tryPromise(() => fetch(url).then((response) => response.json()))

const check = Effect.fn('check')(function* (title: string, expr: string) {
  const series = yield* getJson(
    `http://127.0.0.1:9090/api/v1/query?query=${encodeURIComponent(expr)}`,
  ).pipe(
    Effect.flatMap(Schema.decodeUnknownEffect(Series)),
    Effect.map((body) => body.data.result.length),
    Effect.orElseSucceed(() => 0),
  )
  console.log(`${series > 0 ? 'ok  ' : 'FAIL'} ${title} (${series} series)`)
  return series > 0
})

const program = Effect.gen(function* () {
  const { dashboard } = yield* getJson(
    'http://127.0.0.1:3001/api/dashboards/uid/auth-api',
  ).pipe(Effect.flatMap(Schema.decodeUnknownEffect(Dashboard)))

  const queries = dashboard.panels.flatMap((panel) =>
    panel.targets.map((target) => ({ title: panel.title, expr: target.expr })),
  )
  const results = yield* Effect.forEach(queries, (q) => check(q.title, q.expr))
  if (results.includes(false)) {
    return yield* Effect.fail('a panel query returned nothing, see FAIL above')
  }
})

Effect.runPromise(program)
```

Run it after you have sent some recent traffic:

```sh
bun observability/check-dashboard.ts
```

```
ok   Requests per second by route (3 series)
ok   Failed logins per second (1 series)
ok   p95 latency by route (3 series)
```

The script asks Grafana for the dashboard instead of reading the file. So it
checks what Grafana has loaded, including a change that you saved in the browser
and have not exported yet. A query that Prometheus rejects as invalid also counts
as no data, and shows as `FAIL`. So does a valid query that returns nothing
because there has been no traffic in the last minute. That is why you send some
requests first.

## What people get wrong

Saving in Grafana and expecting the file to change too. After you click
**Save dashboard**, the job feels finished and the chart looks right, but the
repository has not changed. The edit exists only in `.data/`. Someone else who
clones the project does not get it, and you lose it when you reset the stack.
Only the export makes the change permanent.

## Where to go from here

The API can now answer three questions that it could not answer before: why was
this request slow, what happened to this login, and how often do logins fail.
None of this needed a change to a handler, apart from a name and an attribute.

From here, you can point the stack at something real. To send the same data to a
hosted backend, you only change the addresses of the collector's three exporters,
and the API will not notice. If you want an app to put in front of this API, the
[Fullstack Monorepo](/learn/fullstack-monorepo) track builds one, with a typed
client and a React page.
