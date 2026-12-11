---
title: When login fails
order: 6
slug: 06-when-login-fails
summary: Follow one failed login from its 401 to the span that failed, then to its log record and back, using the two links Grafana makes between them.
---

Somebody says they cannot log in. All you have is a rough time and a status
code. In most systems, you cannot find out more than that. Here, an id ties
traces and logs together, so those two facts are enough to start searching.

This chapter follows one failed login through everything the last four chapters
set up. It changes nothing in the API, and it ends with a small script. First,
send a wrong password, so you have something to follow:

```sh
curl -i -s -X POST 127.0.0.1:3000/login -H 'content-type: application/json' \
  -d '{"email":"ada@example.com","password":"wrong"}'
```

```
HTTP/1.1 401 Unauthorized
Content-Type: application/json
Date: Thu, 01 Oct 2026 10:17:09 GMT
Content-Length: 29

{"_tag":"InvalidCredentials"}
```

## The span that failed

Open the newest trace in Tempo, the same way as before. This is the trace for
the wrong password. The `AuthHandlers.login` row is open to show its details:

![Grafana trace view of a failed POST /login. The server span shows a 401, AuthHandlers.login has a red error marker, and its details show status error and a userId attribute](/images/observability-failed-login.webp)

Two spans disagree about whether anything went wrong. That disagreement is
intended, and it tells you something.

The server span, `http.server POST`, has a green status. It also has the
attribute `http.response.status_code = 401`. OpenTelemetry has a convention for
HTTP servers: a 4xx status is not an error on the server's side. The server did
exactly what it should. A caller asked it to log somebody in with a wrong
password, and it said no. The failure belongs to the caller.

`AuthHandlers.login` has the red marker, with `Status: error`. Its work did
fail. The handler ended with `InvalidCredentials`, and a span takes its status
from how the code inside it finished. Open **Events** to see the failure by
name, as an `exception` event of type `InvalidCredentials`.

So the error status you are looking for is on the handler span, never on the
server span. To list every failed request in the last hour, ask Tempo with a
query in TraceQL, its query language:

```
{ resource.service.name = "effect-auth-api" && status = error }
```

## The account behind the failure

The details panel also shows the attribute from the last chapter,
`userId = 01a0f6ed-...`. It is the id of the account that the wrong password was
tried on. Now you can ask a more exact question than "did anything fail". You
can ask for every failed login on one account:

```
{ name = "AuthHandlers.login" && status = error && span.userId = "01a0f6ed-1b9c-7ec2-9934-ab47be6f5b27" }
```

Try to log in with an email that nobody registered. The trace has the same
shape, with the same five spans. `PasswordHasher.verify` also takes the same
time, because the handler checks the password against a dummy hash when the
email is unknown. The only difference is that `AuthHandlers.login` has no
`userId`. The caller cannot tell the two cases apart, either by the response or
by the timing. You can tell them apart, and that is how it should be.

One thing may look wrong: `PasswordHasher.verify` is green in a failed login.
It did not fail. It answered `false`, and a correct `false` is a success. The
login handler is the code that decided to reject the request.

## The log record

The server span is one half of what happened to this request. The other half is
a log line that you have already seen in the console:

```
INFO (#26) http.span=62ms: Sent HTTP response {
  "http.method": "POST",
  "http.url": "/login",
  "http.status": 401,
}
```

Since you set up [exporting](/learn/observability/04-exporting), the same record
also goes to Loki. In Grafana, open **Explore**, pick **Loki**, and run:

```
{service_name="effect-auth-api"} | http_status="401"
```

The part in braces selects log streams by label. A log stream is a group of log
lines that share the same labels, and `service_name` is the one label Loki
indexes. Everything after the `|` filters the lines in those streams. The status
is not a label. It is structured metadata: extra fields that Loki stores with a
line but does not index. Effect attached these fields to the record: the method,
the url, the status, and two that nobody wrote.

![Grafana Explore on Loki showing a Sent HTTP response log line expanded, with fields including http_status 401, http_url /login, span_id and trace_id, and an Open trace button under Links](/images/observability-log-to-trace.webp)

Those two are `trace_id` and `span_id`. When a line is written, Effect's logger
reads the span that is running at that moment. `Sent HTTP response` is written
inside the request's server span. So the record carries the id of its trace, and
the id of that exact span. You wrote no logging code for this. The line was
already there, and the exporter added the ids.

## The two links

The ids connect the two kinds of record. The data sources file from
[the stack's configs](/learn/observability/02-the-stacks-configs) turned them
into links.

To go from a trace to its logs, open the span details, as in the screenshot
above, and click **Logs for this span**. Loki opens beside Tempo with the query
already written: `{service_name="effect-auth-api"} | trace_id="..."`.

![Grafana split view with the failed login trace on the left and the Loki pane on the right, showing the one log line for that trace](/images/observability-trace-to-logs.webp)

To go from a log line back to its trace, expand the line, as above. Under
**Links**, the `trace_id` field has an **Open trace** button. It opens that trace
in Tempo.

Together, the two links make a loop, and you never have to type a query. Start
from whatever you have, such as a user's complaint, a log line in an alert, or a
spike on a chart. Then move from the log to the trace, or from the trace to the
log.

## Check the link yourself

Both links work because the `trace_id` in Loki is the same string as a trace id
in Tempo. This script does in code what you did by clicking. It asks Loki for the
newest 401, takes the `trace_id` from it, and asks Tempo for that trace. Save it
as `observability/last-failure.ts`:

```ts twoslash
// observability/last-failure.ts
import { Effect, Schema } from 'effect'

const LokiResult = Schema.Struct({
  data: Schema.Struct({
    result: Schema.Array(
      Schema.Struct({ stream: Schema.Record(Schema.String, Schema.String) }),
    ),
  }),
})

const TempoTrace = Schema.NullOr(
  Schema.Struct({
    batches: Schema.Array(
      Schema.Struct({
        scopeSpans: Schema.Array(
          Schema.Struct({
            spans: Schema.Array(Schema.Struct({ name: Schema.String })),
          }),
        ),
      }),
    ),
  }),
)

const getJson = (url: string) =>
  Effect.tryPromise(() => fetch(url).then((response) => response.json()))

const program = Effect.gen(function* () {
  const query = encodeURIComponent(
    '{service_name="effect-auth-api"} | http_status="401"',
  )
  const logs = yield* getJson(
    `http://127.0.0.1:3100/loki/api/v1/query_range?query=${query}&limit=1`,
  ).pipe(Effect.flatMap(Schema.decodeUnknownEffect(LokiResult)))

  const traceId = logs.data.result[0]?.stream.trace_id
  if (traceId === undefined) {
    return yield* Effect.fail('no 401 in the last hour, send a bad login first')
  }

  const trace = yield* getJson(
    `http://127.0.0.1:3200/api/traces/${traceId}`,
  ).pipe(Effect.flatMap(Schema.decodeUnknownEffect(TempoTrace)))

  if (trace === null) {
    return yield* Effect.fail(
      'Tempo has not finished ingesting that trace, run this again in a few seconds',
    )
  }

  const names = trace.batches.flatMap((batch) =>
    batch.scopeSpans.flatMap((scope) => scope.spans.map((span) => span.name)),
  )
  console.log(`Loki says the 401 belongs to trace ${traceId}`)
  console.log(`Tempo has that trace, with ${names.length} spans:`)
  for (const name of names) console.log(`  ${name}`)
})

Effect.runPromise(program)
```

```sh
bun observability/last-failure.ts
```

```
Loki says the 401 belongs to trace d518fb96f9943f655da6b9c1ad04f461
Tempo has that trace, with 5 spans:
  sql.execute
  UserRepo.findByEmail
  PasswordHasher.verify
  AuthHandlers.login
  http.server POST
```

The two `Schema.Struct` values describe only the parts of each response that the
script reads. The script ignores everything else in the JSON. If either response
changes shape, the script stops with a decoding error instead of printing
`undefined`.

The script can stop early in two ways, and you may well see both. If there was
no failed login in the last hour, it says
`no 401 in the last hour, send a bad login first`. If you run it just a few
seconds after the request, it can say that Tempo has not finished ingesting
(receiving and storing) the trace. Loki has the log line within a second, but a
trace takes longer to be ready in Tempo. That is why `TempoTrace` allows `null`.
During that time, Tempo can also answer with only the spans it has received so
far, so you may see fewer than five. Wait a few more seconds and run it again,
and you get all five.

## What people get wrong

Looking for failures on the server span. A search for `status = error` finds the
spans whose code failed, such as the handler's span. It never finds the server
span of a 401. A search for the 401 itself does find the server span, through its
status code. The two searches answer different questions. The first shows what
the code decided, and the second shows what the caller saw.

## Next

Traces and logs answer questions about one request. The next question is about
all of them: how many logins fail per minute, and is that normal?
[Metrics from spans](/learn/observability/07-metrics-from-spans) gets the answer
from the same spans, with no new code.
