---
title: Exporting
order: 4
slug: 04-exporting
summary: Add one layer to main.ts that sends every span and log record to the collector, then use the first trace to see which spans the API is still missing.
---

The stack is running, but the API does not know it exists. The API builds spans
and then throws them away. Its logs go to the console and nowhere else. You need
only one layer to send both out, and very little else changes.

The layer is `Otlp.layerFromConfig`. It builds three
[exporters](/learn/observability/01-traces-logs-metrics): one for traces, one for
logs and one for metrics. It reads where to send the data from environment
variables. You already wrote those in
[Running the stack](/learn/observability/03-running-the-stack).

## The layer

`Otlp.layerFromConfig` cannot work alone. It needs two things.

First, it needs an HTTP client, which is the code that makes the requests,
because OTLP is plain HTTP. `FetchHttpClient.layer` is an HTTP client built on
the `fetch` function that Bun already has.

Second, it needs a serialization, which decides how a batch of spans turns into
bytes in the request body. `OtlpSerialization.layerJson` writes JSON. The
collector's HTTP port accepts JSON, and you can read it in a network trace if you
ever need to. There is also a protobuf version, `layerProtobuf`, which sends
fewer bytes over the network.

Combine the three layers into `TelemetryLive`, then give it to the server. The
highlighted lines are the only change to `src/main.ts`:

```ts twoslash
// @filename: src/domain.ts
import { Schema } from 'effect'
import { Model } from 'effect/schema'

export const UserId = Schema.String.pipe(Schema.brand('UserId'))

export const Email = Schema.String.pipe(
  Schema.check(
    Schema.isPattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/, { message: 'Not a valid email' }),
  ),
  Schema.brand('Email'),
)

export const Password = Schema.String.pipe(
  Schema.check(Schema.isMinLength(6, { message: 'Too short' })),
)

export const RegisterPayload = Schema.Struct({
  name: Schema.String,
  email: Email,
  password: Password,
})
export type RegisterPayload = typeof RegisterPayload.Type

export const LoginPayload = Schema.Struct({
  email: Email,
  password: Schema.String,
})
export type LoginPayload = typeof LoginPayload.Type

export const LoginResult = Schema.Struct({ token: Schema.String })

export class User extends Model.Class<User>('User')({
  id: Model.UuidV7Insert(UserId),
  name: Schema.String,
  email: Email,
  passwordHash: Model.Sensitive(Schema.String),
  createdAt: Model.DateTimeInsert,
}) {}
// @filename: src/errors.ts
import { Schema } from 'effect'

export class EmailAlreadyTaken extends Schema.TaggedError<EmailAlreadyTaken>()(
  'EmailAlreadyTaken',
  { email: Schema.String },
  { httpApiStatus: 409 },
) {}

export class InvalidCredentials extends Schema.TaggedError<InvalidCredentials>()(
  'InvalidCredentials',
  {},
  { httpApiStatus: 401 },
) {}

export class ValidationFailed extends Schema.TaggedError<ValidationFailed>()(
  'ValidationFailed',
  {
    issues: Schema.Array(
      Schema.Struct({ path: Schema.String, message: Schema.String }),
    ),
  },
  { httpApiStatus: 400 },
) {}

export class Unauthorized extends Schema.TaggedError<Unauthorized>()(
  'Unauthorized',
  { message: Schema.String },
  { httpApiStatus: 401 },
) {}

export class InternalError extends Schema.TaggedError<InternalError>()(
  'InternalError',
  { message: Schema.String },
  { httpApiStatus: 500 },
) {}
// @filename: src/api.ts
import { Context } from 'effect'
import {
  HttpApi,
  HttpApiEndpoint,
  HttpApiGroup,
  HttpApiMiddleware,
  HttpApiSchema,
  HttpApiSecurity,
} from 'effect/http-api'
import {
  LoginPayload,
  LoginResult,
  RegisterPayload,
  User,
  UserId,
} from './domain'
import {
  EmailAlreadyTaken,
  InternalError,
  InvalidCredentials,
  Unauthorized,
  ValidationFailed,
} from './errors'

export class CurrentUser extends Context.Service<
  CurrentUser,
  { readonly userId: typeof UserId.Type }
>()('CurrentUser') {}

export class Authorization extends HttpApiMiddleware.Service<
  Authorization,
  { provides: CurrentUser; requires: never }
>()('Authorization', {
  security: { bearer: HttpApiSecurity.bearer },
  error: Unauthorized,
}) {}

export const register = HttpApiEndpoint.post('register', '/register', {
  payload: RegisterPayload,
  success: User.json.pipe(HttpApiSchema.status(201)),
  error: EmailAlreadyTaken,
})

export const login = HttpApiEndpoint.post('login', '/login', {
  payload: LoginPayload,
  success: LoginResult,
  error: InvalidCredentials,
})

export const me = HttpApiEndpoint.get('me', '/me', {
  success: User.json,
}).middleware(Authorization)

export class ErrorHandler extends HttpApiMiddleware.Service<ErrorHandler>()(
  'ErrorHandler',
  { error: ValidationFailed },
) {}

export class CrashHandler extends HttpApiMiddleware.Service<CrashHandler>()(
  'CrashHandler',
  { error: InternalError },
) {}

export const AuthApi = HttpApi.make('AuthApi')
  .add(HttpApiGroup.make('auth').add(register, login, me))
  .middleware(ErrorHandler)
  .middleware(CrashHandler)
// @filename: src/repo.ts
import { Context, Effect, Layer } from 'effect'
import { SqlClient, SqlModel, SqlSchema } from 'effect/sql'
import { Email, User } from './domain'

export class UserRepo extends Context.Service<UserRepo>()('UserRepo', {
  make: Effect.gen(function* () {
    const sql = yield* SqlClient.SqlClient
    const repository = yield* SqlModel.makeRepository(User, {
      tableName: 'users',
      spanPrefix: 'UserRepo',
      idColumn: 'id',
    })
    const findByEmail = SqlSchema.findOneOption({
      Request: Email,
      Result: User,
      execute: (email) => sql`SELECT * FROM users WHERE email = ${email}`,
    })
    return { ...repository, findByEmail } as const
  }),
}) {
  static readonly layer = Layer.effect(this, this.make)
}
// @filename: src/auth.ts
import { Config, Context, Effect, Layer, Redacted, Schema } from 'effect'
import { password } from 'bun'
import { SignJWT, jwtVerify } from 'jose'
import { UserId } from './domain'

export class PasswordHasher extends Context.Service<PasswordHasher>()('PasswordHasher', {
  make: Effect.sync(() => ({
    hash: (plain: string) => Effect.promise(() => password.hash(plain)),
    verify: (plain: string, hashed: string) =>
      Effect.promise(() => password.verify(plain, hashed)),
  })),
}) {
  static readonly layer = Layer.effect(this, this.make)
}

export class Tokens extends Context.Service<Tokens>()('Tokens', {
  make: Effect.gen(function* () {
    const secret = yield* Config.Redacted('JWT_SECRET')
    const key = new TextEncoder().encode(Redacted.value(secret))

    const issue = (userId: string) =>
      Effect.promise(() =>
        new SignJWT({})
          .setProtectedHeader({ alg: 'HS256' })
          .setSubject(userId)
          .setIssuedAt()
          .setExpirationTime('1h')
          .sign(key),
      )

    const verify = (token: string) =>
      Effect.tryPromise(() => jwtVerify(token, key, { requiredClaims: ['exp'] }))

    return { issue, verify } as const
  }),
}) {
  static readonly layer = Layer.effect(this, this.make)
}

import { SchemaIssue } from 'effect'
import { HttpApiMiddleware } from 'effect/http-api'
import { ErrorHandler } from './api'
import { ValidationFailed } from './errors'

const format = SchemaIssue.makeFormatterStandardSchemaV1()

export const ErrorHandlerLayer = HttpApiMiddleware.layerSchemaErrorTransform(
  ErrorHandler,
  (schemaError) =>
    Effect.fail(
      new ValidationFailed({
        issues: format(schemaError.cause.issue).issues.map((issue) => ({
          path: (issue.path ?? []).join('.'),
          message: issue.message,
        })),
      }),
    ),
)

import { Authorization, CurrentUser } from './api'
import { Unauthorized } from './errors'

export const AuthorizationLayer = Layer.effect(
  Authorization,
  Effect.gen(function* () {
    const tokens = yield* Tokens

    const verifyToken = Effect.fn('verifyToken')(
      function* (token: string) {
        const result = yield* tokens.verify(token)
        return yield* Schema.decodeUnknownEffect(UserId)(result.payload.sub)
      },
      Effect.catch(() => new Unauthorized({ message: 'Invalid token' })),
    )

    return Authorization.of({
      bearer: Effect.fn(function* (httpEffect, { credential }) {
        const userId = yield* verifyToken(Redacted.value(credential))

        return yield* Effect.provideService(httpEffect, CurrentUser, { userId })
      }),
    })
  }),
)

import { CrashHandler } from './api'
import { InternalError } from './errors'

export const CrashHandlerLayer = Layer.succeed(CrashHandler, (httpEffect) =>
  Effect.catchDefect(httpEffect, (defect) =>
    Effect.logError('Unhandled defect', defect).pipe(
      Effect.andThen(new InternalError({ message: 'Something went wrong' })),
    ),
  ),
)
// @filename: src/handlers.ts
import { Effect, Option } from 'effect'
import { RegisterPayload, User } from './domain'
import { EmailAlreadyTaken } from './errors'
import { UserRepo } from './repo'
import { PasswordHasher } from './auth'
import { LoginPayload } from './domain'
import { InvalidCredentials, Unauthorized } from './errors'
import { CurrentUser } from './api'
import { Tokens } from './auth'

export const register = Effect.fn('register')(
  function* (payload: RegisterPayload) {
    const users = yield* UserRepo
    const hasher = yield* PasswordHasher

    const existing = yield* users.findByEmail(payload.email)
    if (Option.isSome(existing)) {
      return yield* new EmailAlreadyTaken({ email: payload.email })
    }

    const passwordHash = yield* hasher.hash(payload.password)

    const row = yield* User.insert.makeEffect({
      name: payload.name,
      email: payload.email,
      passwordHash,
    })

    return yield* users.insert(row)
  },
  Effect.catch((error) =>
    error instanceof EmailAlreadyTaken ? Effect.fail(error) : Effect.die(error),
  ),
)

// A real argon2id hash of a password nobody has. Verifying against it costs the
// same as verifying a real account, so an unknown email takes as long to reject.
const NO_ACCOUNT_HASH =
  '$argon2id$v=19$m=65536,t=2,p=1$d9Ej3Ion8+LjpdeI7HcyisadM562uhpJSJ22JxZphhI$cSAOiN2Jmo7MHgrdmr7/4YK4UcnwvtFgSobWLeqIWc8'

export const login = Effect.fn('login')(
  function* (payload: LoginPayload) {
    const users = yield* UserRepo
    const hasher = yield* PasswordHasher
    const tokens = yield* Tokens

    const found = yield* users.findByEmail(payload.email)
    const hash = Option.isSome(found) ? found.value.passwordHash : NO_ACCOUNT_HASH

    const matches = yield* hasher.verify(payload.password, hash)
    if (Option.isNone(found) || !matches) {
      return yield* new InvalidCredentials()
    }

    return { token: yield* tokens.issue(found.value.id) }
  },
  Effect.catch((error) =>
    error instanceof InvalidCredentials ? Effect.fail(error) : Effect.die(error),
  ),
)

export const me = Effect.gen(function* () {
  const { userId } = yield* CurrentUser
  const users = yield* UserRepo

  return yield* users.findById(userId)
}).pipe(
  Effect.catchTag('NoSuchElementError', () =>
    Effect.fail(new Unauthorized({ message: 'Invalid token' })),
  ),
  Effect.catch((error) =>
    error instanceof Unauthorized ? Effect.fail(error) : Effect.die(error),
  ),
)

import { HttpApiBuilder } from 'effect/http-api'
import { AuthApi } from './api'

export const AuthHandlers = HttpApiBuilder.group(AuthApi, 'auth', (handlers) =>
  handlers
    .handle('register', ({ payload }) => register(payload))
    .handle('login', ({ payload }) => login(payload))
    .handle('me', () => me),
)
// @filename: src/main.ts
// ---cut---
// src/main.ts
import { Layer } from 'effect'
import { FetchHttpClient, HttpRouter } from 'effect/http' // [!code highlight]
import { HttpApiBuilder } from 'effect/http-api'
import { Otlp, OtlpSerialization } from 'effect/observability' // [!code highlight]
import { BunHttpServer, BunRuntime } from '@effect/platform-bun'
import { SqliteClient } from '@effect/sql-sqlite-bun'
import { AuthApi } from './api'
import {
  AuthorizationLayer,
  CrashHandlerLayer,
  ErrorHandlerLayer,
  PasswordHasher,
  Tokens,
} from './auth'
import { AuthHandlers } from './handlers'
import { UserRepo } from './repo'

const SqlLive = SqliteClient.layer({ filename: 'auth.db' })

const ServicesLive = Layer.mergeAll(
  UserRepo.layer,
  PasswordHasher.layer,
  Tokens.layer,
).pipe(Layer.provide(SqlLive))

const ApiLive = HttpApiBuilder.layer(AuthApi).pipe(
  Layer.provide(AuthHandlers),
  Layer.provide(AuthorizationLayer),
  Layer.provide(ErrorHandlerLayer),
  Layer.provide(CrashHandlerLayer),
  HttpRouter.provideRequest(ServicesLive),
  Layer.provide(Tokens.layer),
)

const TelemetryLive = Otlp.layerFromConfig().pipe( // [!code highlight:4]
  Layer.provide(OtlpSerialization.layerJson),
  Layer.provide(FetchHttpClient.layer),
)

const ServerLive = HttpRouter.serve(ApiLive).pipe(
  Layer.provide(BunHttpServer.layer({ port: 3000, hostname: '127.0.0.1' })),
  Layer.provide(TelemetryLive), // [!code highlight]
)

BunRuntime.runMain(Layer.launch(ServerLive))
```

You provide `TelemetryLive` to `ServerLive`, the outermost layer. That way, the
tracer and the logger are ready for everything the server runs. Where you put it
matters. If you provide it only to `ApiLive`, your handlers' spans are still
exported. But two things are not: the span the server opens around each request,
and the `Sent HTTP response` log line. The server creates both outside `ApiLive`.

If you added the Scalar docs in the bonus chapter, your `main.ts` has a few more
lines than this one. Keep them. You make the same change: add the two imports and
the two `Layer.provide` lines.

## What the environment variables do

`layerFromConfig` reads standard OpenTelemetry variables once, when the layer is
built. The four from the last chapter are enough:

| Variable | What it does |
| --- | --- |
| `OTEL_SERVICE_NAME` | The name that every span and log record carries. It is the `service_name` you will filter on in Loki. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | The collector's address. The exporter adds `/v1/traces` and `/v1/logs` itself. |
| `OTEL_TRACES_EXPORTER` | Set it to `otlp` to turn on trace export. |
| `OTEL_LOGS_EXPORTER` | Set it to `otlp` to turn on log export. |

We leave out `OTEL_METRICS_EXPORTER` on purpose. It would export the metrics that
an app defines with Effect's `Metric` module, and this app defines none. Its
metrics come from the collector, which calculates them from the spans.

Before you rely on this layer, you should know how it behaves in two cases.

If no variables are set, `layerFromConfig` installs nothing. Comment out the four
lines in `.env`, and the API behaves exactly as it did before this chapter, with
no errors and no network calls. That is why tests need no special setup. The
telemetry layer is always there, but it only does something when the variables
tell it to.

If a value is wrong, the layer fails when the process starts. Set
`OTEL_EXPORTER_OTLP_ENDPOINT=not-a-url`, and the API exits at once:

```
ERROR (#2): ConfigError: SchemaError(Expected a valid URL string
  at ["OTEL_EXPORTER_OTLP_ENDPOINT"])
```

You want to see a typo as soon as you deploy. A stack that is down is different:
it should not break your app. If the exporter cannot reach the collector, it
retries a few times and then drops the batch. The API keeps answering. A
telemetry outage never takes your service down.

## Send some requests

Restart the API so it uses the new layer, and leave it running. The `--watch`
flag restarts the API every time a file changes. The next chapters rely on that.

```sh
bun --watch src/main.ts
```

In another terminal, send the four requests from the end of the last track. The
last one uses a wrong password, so you have a failure to look at:

```sh
curl -s -X POST 127.0.0.1:3000/register -H 'content-type: application/json' \
  -d '{"name":"Ada","email":"ada@example.com","password":"Secret1"}'

TOKEN=$(curl -s -X POST 127.0.0.1:3000/login -H 'content-type: application/json' \
  -d '{"email":"ada@example.com","password":"Secret1"}' | jq -r .token)

curl -s 127.0.0.1:3000/me -H "authorization: Bearer $TOKEN"

curl -s -X POST 127.0.0.1:3000/login -H 'content-type: application/json' \
  -d '{"email":"ada@example.com","password":"wrong"}'
```

If you already ran the examples from that track, `register` answers with
`EmailAlreadyTaken`. That is fine. The user already exists, and the other
requests still work.

## Find the trace

Open Grafana at [http://127.0.0.1:3001](http://127.0.0.1:3001). Choose
**Explore** in the left menu, and pick **Tempo** as the data source. Make sure
the query type is **TraceQL**, which is Tempo's query language for traces. Paste
this query and press Shift and Enter:

```
{ resource.service.name = "effect-auth-api" }
```

The query selects every trace that has a span from your service. A table lists
them, newest first.

![Grafana Explore showing five traces from effect-auth-api: a failed login, a GET, a login, a register, and a sql.execute from startup](/images/observability-trace-list.webp)

From the top, the rows are: the login with the wrong password, `/me`, the
successful login, and `/register`. The last row is a `sql.execute` span on its
own. It is the `CREATE TABLE IF NOT EXISTS` statement that the repository runs
when the API starts. No request was running then, so this trace has only one
span.

All three `POST` rows are called `http.server POST`. That is the span the server
opens for every request, and its name includes only the method. The path is
stored on the span as an attribute, and the header of the trace view shows it.
Find the login whose header ends in `/login` with a 200, and click its trace ID.

![Grafana trace view of POST /login: three spans, http.server POST of 61ms, a login span of 60ms, and a sql.execute of 70 microseconds](/images/observability-first-trace.webp)

This view is a waterfall, and the most useful thing here is what is missing. The
request took 61 milliseconds, and the `login` span covers 60 of them. Its only
child is `sql.execute`, which took 70 microseconds. So about 60 milliseconds
inside `login` have no child span to explain them.

That time goes to checking the password and signing the token, and neither one
has a span. The tracer cannot show work that nobody named. `Effect.fn` with a
name makes a span. The password hasher and the token service use plain
functions, so they never appear. The repository's `findByEmail` is missing too.
And nothing in the trace tells you which user this was.

## What people get wrong

A common mistake is to set the endpoint and nothing else. Without
`OTEL_TRACES_EXPORTER=otlp`, the trace exporter stays off. The API starts as
usual, and Tempo stays empty. You get no error, because having no exporter is a
valid configuration. If no traces appear, check the two `*_EXPORTER` lines
before you check the collector.

## Next

You have a real trace, but half of it is missing.
[Filling the trace](/learn/observability/05-filling-the-trace) adds the missing
spans, makes the span names consistent, and adds the user id to the span without
recording the email.
