---
title: The middleware
order: 6
slug: 06-the-middleware
summary: One piece of code reads the bearer token and checks its signature and expiry, so every endpoint behind it can trust the caller.
---

`/me` needs to know who is asking. So does every endpoint you add after it. If
each handler works that out for itself, each one starts like this:

```js
const header = req.headers.authorization
const token = header?.slice('Bearer '.length)
if (!token) return res.status(401).end()
```

Three endpoints later, you have three copies of this code. One copy checks the
expiry, and the other two forgot to. The copy that someone wrote on a Friday
does `header.split(' ')[1]` and crashes on a request with no header at all.

The work is the same every time, so it should happen once, before the handler
runs. Code that runs in front of a handler like this is called middleware.

## Two separate pieces

You write an Effect middleware in two pieces, and it matters that they stay
separate.

The declaration says what the middleware needs from the request, what it gives
the handler and how it can fail. It lives next to the API, because it is part of
the contract. An endpoint behind this middleware needs a token, and a
documentation page should say so.

The implementation does the checking. It lives with the server code. Nothing
outside the server should ever see it, because this is the piece that holds the
secret.

## Declaring the middleware

Start with the failure, and put it in the same file as the other errors. One
error covers every way a request can fail to prove who sent it.

```ts twoslash
import { Schema } from 'effect'
// ---cut---
// src/errors.ts
export class Unauthorized extends Schema.TaggedError<Unauthorized>()(
  'Unauthorized',
  { message: Schema.String },
  { httpApiStatus: 401 },
) {}
```

Next, define what the handler receives. `CurrentUser` is a service with no
implementation of its own, because nothing builds it at startup. The middleware
creates it for each request, and it only exists behind the middleware.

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
// @filename: src/api.ts
// ---cut---
// src/api.ts
import { Context } from 'effect'
import { HttpApiMiddleware, HttpApiSecurity } from 'effect/http-api'
import { UserId } from './domain'
import { Unauthorized } from './errors'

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
```

Put both classes above the endpoints in `api.ts`. `me` is about to refer to
`Authorization`, and you cannot use a class before the line that declares it.

Three details in that declaration are easy to get wrong.

First, `provides` and `requires` go in the type argument, inside the angle
brackets, not in the options object below it. `provides` is what handlers get.
`requires` is what the middleware itself needs from somewhere else. This one
needs nothing, so it is `never`.

Second, `security` is a record of named schemes, not a single scheme. A scheme
is one way for a request to send its credential. With the bearer scheme, the
request sends a token in the `Authorization` header, after the word `Bearer`.
So you write `{ bearer: ... }`, not `HttpApiSecurity.bearer` on its own. You use
the name `bearer` again in the implementation.

Third, `HttpApiSecurity.bearer` is a value, not a function. Do not put
parentheses after it.

`CurrentUser` holds only an id. It could hold the whole user, copied into the
token, and then `/me` would not need the database at all. That sounds better
than it is. A token lives for an hour, so a name copied into it can be an hour
out of date. [Me and the public user](/learn/http-auth-api/07-me-and-the-public-user)
reads the row from the database instead.

## Implementing the middleware

The implementation is a layer that returns one function for each named scheme.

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

export const AuthApi = HttpApi.make('AuthApi')
  .add(HttpApiGroup.make('auth').add(register, login, me))
  .middleware(ErrorHandler)
// @filename: src/auth.ts
import { Config, Context, Effect, Layer, Redacted } from 'effect'
import { password } from 'bun'
import { SignJWT, jwtVerify } from 'jose'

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
// ---cut---
// src/auth.ts, below the error handler
import { Schema } from 'effect'
import { Authorization, CurrentUser } from './api'
import { UserId } from './domain'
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
```

The layer gets `Tokens` once, when it is built, not on every request. That is
why [Me and the public user](/learn/http-auth-api/07-me-and-the-public-user)
gives `Tokens` to this layer separately from the services that the handlers use.

`bearer` is the scheme name from the declaration. When `credential` reaches your
function, Effect has already taken it out of the `Authorization` header, removed
the `Bearer ` prefix and wrapped it in a `Redacted`.

[Signing the token](/learn/http-auth-api/05-signing-the-token) said that
incoming tokens are the ones that need `Redacted`, and here you get it for free.
A token that ends up in a log line by accident is worth as much as a password.
So it arrives wrapped, and you call `Redacted.value` when you deliberately want
to open it.

`httpEffect` is the handler, which has not run yet. If you return it with a
service attached, it runs. If you fail instead, it never runs at all.

## What verifying means

`verifyToken` is two lines and one catch, and the catch does more work than it
seems to. Three different things can go wrong, and all three end the same way.

First, the signature may not match. That means someone edited the token, or made
it with a different secret. Somebody is trying to trick your server.

Second, the signature can be correct, but the time in `exp` has already passed.
That means this was a real token an hour ago. Nobody is trying to trick anyone.
The user just took too long. It is still a 401, because otherwise a token would
never stop working. A token with no `exp` at all is refused the same way,
because `verify` tells `jose` to require that claim.

Third, the token can be valid but have no `sub` in it. That is why the code
passes the subject through `Schema.decodeUnknownEffect` instead of reading it
straight from the payload. A signed token is not automatically a token that this
service issued.

`jose` reports the first two problems as a rejected promise, which is why
[Signing the token](/learn/http-auth-api/05-signing-the-token) wraps `verify`
in `Effect.tryPromise`. If you wrap it in `Effect.promise` instead, the catch
never sees these failures. A bad token then gives a 500 instead of a 401.

## Adding it to one endpoint

`/me` is the only endpoint here where the caller must prove who they are.
Register and login are how a caller gets a token in the first place. If those
two required a token, nobody could ever get one. You can attach middleware to a
single endpoint, and that is the only change `api.ts` needs.

```ts
// src/api.ts, replacing the me endpoint
export const me = HttpApiEndpoint.get('me', '/me', {
  success: User.json,
}).middleware(Authorization)
```

`Unauthorized` never appears on `register` or `login`. You did not have to write
it on `me` either, because it came with the middleware.

The same call also works on a group, and then every endpoint in the group needs
a token. That is a good fit for an admin group where everything needs a token.
It is the wrong fit here, so do not make this change to `authGroup`.

```ts
// not this project, and not an edit to make
HttpApiGroup.make('admin').add(listUsers, deleteUser).middleware(Authorization)
```

Endpoints that you add to a group after that call do not get the middleware. It
is better to learn this now than to be surprised by it later.

## Providing it in main.ts

Now that an endpoint declares the middleware, the compiler makes you provide it.
Bun does not check types, so `bun run` would start anyway. Run the compiler
yourself with `bunx tsc --noEmit`, and it fails, because `AuthApi` needs an
`Authorization` and nothing in `main.ts` provides one. The error points at the
`BunRuntime.runMain` line:

```
src/main.ts: error TS2769: No overload matches this call.
  ...
    Argument of type 'Effect<never, ConfigError | SqlError | ServeError, Authorization>'
    is not assignable to parameter of type 'Effect<never, ConfigError | SqlError | ServeError, never>'.
      Type 'Authorization' is not assignable to type 'never'.
```

`AuthorizationLayer` provides it. Put it next to the other two layers, not
inside `provideRequest`. The middleware is part of the API itself, so you pass
it in with `Layer.provide`. `provideRequest` is only for what handlers ask for.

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

export const AuthApi = HttpApi.make('AuthApi')
  .add(HttpApiGroup.make('auth').add(register, login, me))
  .middleware(ErrorHandler)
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
// @filename: src/handlers.ts
import { Effect, Option } from 'effect'
import { RegisterPayload, User } from './domain'
import { EmailAlreadyTaken } from './errors'
import { UserRepo } from './repo'
import { PasswordHasher } from './auth'
import { LoginPayload } from './domain'
import { InvalidCredentials } from './errors'
import { Tokens } from './auth'
import { HttpApiBuilder } from 'effect/http-api'
import { AuthApi } from './api'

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

export const AuthHandlers = HttpApiBuilder.group(AuthApi, 'auth', (handlers) =>
  handlers
    .handle('register', ({ payload }) => register(payload))
    .handle('login', ({ payload }) => login(payload))
    .handle('me', () => Effect.die('me is not written yet')),
)
// @filename: src/main.ts
import { Layer } from 'effect'
import { HttpRouter } from 'effect/http'
import { HttpApiBuilder } from 'effect/http-api'
import { BunHttpServer, BunRuntime } from '@effect/platform-bun'
import { SqliteClient } from '@effect/sql-sqlite-bun'
import { AuthApi } from './api'
import { AuthHandlers } from './handlers'
import { UserRepo } from './repo'

const SqlLive = SqliteClient.layer({ filename: 'auth.db' })
// ---cut---
// src/main.ts, the ApiLive again, with the middleware added
import {
  AuthorizationLayer,
  ErrorHandlerLayer,
  PasswordHasher,
  Tokens,
} from './auth'

const ApiLive = HttpApiBuilder.layer(AuthApi).pipe(
  Layer.provide(AuthHandlers),
  Layer.provide(AuthorizationLayer),
  Layer.provide(ErrorHandlerLayer),
  HttpRouter.provideRequest(
    Layer.mergeAll(UserRepo.layer, PasswordHasher.layer, Tokens.layer).pipe(
      Layer.provide(SqlLive),
    ),
  ),
  Layer.provide(Tokens.layer),
)
```

The last line is easy to miss, because the error you get without it seems to
contradict the code. `AuthorizationLayer` asks for `Tokens` while it is being
built. The `Tokens` inside `provideRequest` is only there for the handlers.
`provideRequest` provides what a handler asks for and nothing else, so you have
to provide `Tokens` in both places. If you leave out the last line,
`bunx tsc --noEmit` reports the same kind of error as before, but this time it
names `Tokens`:

```
src/main.ts: error TS2769: No overload matches this call.
  ...
      Type 'Tokens' is not assignable to type 'never'.
```

The error looks wrong, because `Tokens.layer` is right there in the code. But
the two uses are separate. If you skip the compiler, `bun run` starts anyway and
then fails during startup:

```
Error: Service not found: Tokens
```

Restart the server. Now a request with no token, or with a made-up one, gets a
401 and never reaches the handler. A request with a real token gets past the
middleware and reaches the placeholder `me` handler, which still fails with a
500. [Me and the public user](/learn/http-auth-api/07-me-and-the-public-user)
writes the real one.

## The path of a request

```mermaid
flowchart TD
  A["GET /me arrives"] --> B["Bearer credential extracted as Redacted"]
  B --> C{"Signature matches?"}
  C -- "no" --> X["Unauthorized, 401"]
  C -- "yes" --> D{"exp still in the future?"}
  D -- "no" --> X
  D -- "yes" --> E["Provide CurrentUser with the id"]
  E --> F["Handler runs and can read CurrentUser"]
```

## What people get wrong

The first mistake is to put the implementation next to the declaration, in the
same file as the API. It compiles, and it works. Then somebody derives a client
from that API file, and the secret goes with it.

The second is to load data in the middleware. It is tempting, because the
middleware already knows who the caller is. Why not fetch their user, their
permissions and their settings there? Because then every protected endpoint pays
for all of that work, including the endpoints that need none of it. Verify in
the middleware. Load in the handler.

## Next

`/me` now needs a token, but it has nothing to return yet.
[Me and the public user](/learn/http-auth-api/07-me-and-the-public-user)
makes it return a shape that cannot contain a password hash. Then it combines
all the layers of the application into one graph and starts it.
