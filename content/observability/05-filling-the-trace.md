---
title: Filling the trace
order: 5
slug: 05-filling-the-trace
summary: Add spans for the steps the first trace missed, name every span Service.method, and add the user id to the span without recording the email.
---

The first trace did not tell you much. The request took 61 milliseconds, the
`login` span took 60 of them, and its only child took just 70 microseconds. The
trace has three problems, and each one has a small fix.

First, some steps have no span at all: hashing the password, signing the token,
and looking up the user by email. Second, some span names will cause confusion
as the code grows. `login` and `register` say what a function does, but not
where it lives, while the repository's spans have names like `UserRepo.insert`.
Third, the trace of a failed login cannot tell you whose account it was.

## One naming rule

Give every span a name in the form `Service.method`. The name is the first thing
you read in a waterfall. Later, it also becomes a label on every metric. So the
name has to tell you where to look. `findById` could belong to the repository or
to a handler. `UserRepo.findById` can only mean one thing.

The repository already follows this rule, and you did not have to do anything
extra. In the earlier track, you passed `spanPrefix: 'UserRepo'` to
`SqlModel.makeRepository`. That is why you get spans named `UserRepo.insert` and
`UserRepo.findById`. Now you will make the rest of the code follow the same rule.

## Naming a function

When you give `Effect.fn` a string first, it makes a span every time the
function runs. You have already used it with a generator function. It can also
wrap a plain function that returns an effect, so the password hasher and the
token service need only small changes:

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
// @filename: src/auth.ts
// ---cut---
// src/auth.ts
import {
  Config,
  Context,
  Effect,
  Layer,
  Redacted,
  Schema,
  SchemaIssue,
} from 'effect'
import { password } from 'bun'
import { HttpApiMiddleware } from 'effect/http-api'
import { Authorization, CrashHandler, CurrentUser, ErrorHandler } from './api'
import { jwtVerify, SignJWT } from 'jose'
import { InternalError, Unauthorized, ValidationFailed } from './errors'
import { UserId } from './domain'

export class PasswordHasher extends Context.Service<PasswordHasher>()(
  'PasswordHasher',
  {
    make: Effect.gen(function* () {
      const hash = Effect.fn('PasswordHasher.hash')((plain: string) => // [!code highlight:3]
        Effect.promise(() => password.hash(plain)),
      )

      const verify = Effect.fn('PasswordHasher.verify')( // [!code highlight:4]
        (plain: string, hashed: string) =>
          Effect.promise(() => password.verify(plain, hashed)),
      )

      return { hash, verify } as const
    }),
  },
) {
  static readonly layer = Layer.effect(this, this.make)
}

export class Tokens extends Context.Service<Tokens>()('Tokens', {
  make: Effect.gen(function* () {
    const secret = yield* Config.Redacted('JWT_SECRET')
    const key = new TextEncoder().encode(Redacted.value(secret))

    const issue = Effect.fn('Tokens.issue')((userId: string) => // [!code highlight:10]
      Effect.promise(() =>
        new SignJWT({})
          .setProtectedHeader({ alg: 'HS256' })
          .setSubject(userId)
          .setIssuedAt()
          .setExpirationTime('1h')
          .sign(key),
      ),
    )

    const verify = Effect.fn('Tokens.verify')((token: string) => // [!code highlight:5]
      Effect.tryPromise(() =>
        jwtVerify(token, key, { requiredClaims: ['exp'] }),
      ),
    )

    return { issue, verify } as const
  }),
}) {
  static readonly layer = Layer.effect(this, this.make)
}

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

export const AuthorizationLayer = Layer.effect(
  Authorization,
  Effect.gen(function* () {
    const tokens = yield* Tokens

    const verifyToken = Effect.fn('Authorization.verifyToken')( // [!code highlight]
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

export const CrashHandlerLayer = Layer.succeed(CrashHandler, (httpEffect) =>
  Effect.catchDefect(httpEffect, (defect) =>
    Effect.logError('Unhandled defect', defect).pipe(
      Effect.andThen(new InternalError({ message: 'Something went wrong' })),
    ),
  ),
)
```

Look at the highlighted lines. Each function is the same as before, but now it
sits between `Effect.fn('...')(` and a closing parenthesis. The function bodies
did not change, so their errors did not change either. If a promise rejects, the
three `Effect.promise` calls still turn that into a defect, which is Effect's
word for an unexpected error. `Tokens.verify` uses `Effect.tryPromise`, so it
still fails with a typed error. A span records what happened. It does not catch
anything.

`verifyToken` already had a span, named `verifyToken`. Its new name is
`Authorization.verifyToken`, after the middleware it belongs to.

The `bearer` function a few lines below has no span, and it does not need one. It
calls `Effect.fn` with only a function body and no name. As
[Traces, logs and metrics](/learn/observability/01-traces-logs-metrics)
explained, the tracer cannot see a function with no name. The spans for
`verifyToken` and the `Tokens` call inside it already show everything that
`bearer` does.

`findByEmail` is different, because you did not write the function yourself.
`SqlSchema.findOneOption` returns it, and it is a function that takes a request
and returns an effect. So you can pass it to `Effect.fn` as it is:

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
// ---cut---
// src/repo.ts
import { Context, Effect, Layer } from 'effect'
import { SqlClient, SqlModel, SqlSchema } from 'effect/sql'
import { Email, User } from './domain'

export class UserRepo extends Context.Service<UserRepo>()('UserRepo', {
  make: Effect.gen(function* () {
    const sql = yield* SqlClient.SqlClient

    yield* sql`CREATE TABLE IF NOT EXISTS users (
      id           TEXT PRIMARY KEY,
      name         TEXT NOT NULL,
      email        TEXT NOT NULL UNIQUE,
      passwordHash TEXT NOT NULL,
      createdAt    TEXT NOT NULL
    )`

    const repository = yield* SqlModel.makeRepository(User, {
      tableName: 'users',
      spanPrefix: 'UserRepo',
      idColumn: 'id',
    })

    const findByEmail = Effect.fn('UserRepo.findByEmail')( // [!code highlight:7]
      SqlSchema.findOneOption({
        Request: Email,
        Result: User,
        execute: (email) => sql`SELECT * FROM users WHERE email = ${email}`,
      }),
    )

    return { ...repository, findByEmail } as const
  }),
}) {
  static readonly layer = Layer.effect(this, this.make)
}
```

## Naming the handlers, including a value

The handlers change in the same way, with one exception. `register` and `login`
are functions, so you only change the name. `Effect.fn('register')` becomes
`Effect.fn('AuthHandlers.register')`, and `login` changes the same way.

`me` is not a function. It is an effect value that takes no arguments, so
`Effect.fn` has no function to wrap. Instead, you create its span with
`Effect.withSpan`, which can name any effect value. Put it at the end of the
effect's `pipe`. Use `Effect.fn` for functions and `Effect.withSpan` for values.
The tracer treats both the same way.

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
// ---cut---
// src/handlers.ts
import { Effect, Option } from 'effect'
import { HttpApiBuilder } from 'effect/http-api'
import { AuthApi, CurrentUser } from './api'
import { PasswordHasher, Tokens } from './auth'
import { LoginPayload, RegisterPayload, User } from './domain'
import { EmailAlreadyTaken, InvalidCredentials, Unauthorized } from './errors'
import { UserRepo } from './repo'

export const register = Effect.fn('AuthHandlers.register')( // [!code highlight]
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

export const login = Effect.fn('AuthHandlers.login')( // [!code highlight]
  function* (payload: LoginPayload) {
    const users = yield* UserRepo
    const hasher = yield* PasswordHasher
    const tokens = yield* Tokens

    const found = yield* users.findByEmail(payload.email)
    if (Option.isSome(found)) { // [!code highlight:3]
      yield* Effect.annotateCurrentSpan('userId', found.value.id)
    }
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
  yield* Effect.annotateCurrentSpan('userId', userId) // [!code highlight]
  const users = yield* UserRepo

  return yield* users.findById(userId)
}).pipe(
  Effect.catchTag('NoSuchElementError', () =>
    Effect.fail(new Unauthorized({ message: 'Invalid token' })),
  ),
  Effect.catch((error) =>
    error instanceof Unauthorized ? Effect.fail(error) : Effect.die(error),
  ),
  Effect.withSpan('AuthHandlers.me'), // [!code highlight]
)

export const AuthHandlers = HttpApiBuilder.group(AuthApi, 'auth', (handlers) =>
  handlers
    .handle('register', ({ payload }) => register(payload))
    .handle('login', ({ payload }) => login(payload))
    .handle('me', () => me),
)
```

## Adding the user id to the span

`Effect.annotateCurrentSpan('userId', ...)` adds an attribute to the span that is
running now. In `login`, that is `AuthHandlers.login`. In `me`, it is
`AuthHandlers.me`. After a request fails, the trace is the evidence you have.
With a user id on it, you know more than "somebody failed to log in". You know
which account it was.

You record the id, but not the email, and that is on purpose. An attribute is
stored with the trace. Anyone with access to Grafana can search for it. It is
copied every time the data is exported, and it is kept as long as the trace is. A
user id is only a key, and it means nothing without your database. An email
address is personal data. In a failed login, it is also just whatever the caller
typed. People do paste passwords into the wrong field. If your trace saves that
field, it saves the password.

That is also why the annotation is inside `if (Option.isSome(found))`. If the
email is unknown, there is no user, so the span gets no `userId`, and nothing
from the request's input is recorded at all.

Effect's own defaults are careful in the same way. A `sql.execute` span stores
the SQL statement with `?` in place of the values, so the email in the
`findByEmail` query never reaches the trace. The server span records the request
headers, but it replaces the `Authorization` value with `<redacted>`. So a bearer
token does not leak either.

## Look at the trace again

`bun --watch` restarted the API when you saved the files. Send the four requests
from the last chapter again. Then find the trace of the successful login and open
it:

![Grafana trace view of POST /login with six spans: http.server POST of 57ms, AuthHandlers.login, UserRepo.findByEmail with a sql.execute under it, PasswordHasher.verify of 55ms, and Tokens.issue of 954 microseconds](/images/observability-filled-trace.webp)

Now there are six spans, and you can see where the missing 60 milliseconds went.
`PasswordHasher.verify` takes 55 of the 57 milliseconds. Looking up the user took
143 microseconds, and signing the token took 954. Password hashing is slow on
purpose, as [Hashing the password](/learn/http-auth-api/04-hashing-the-password)
explained. Now you can see how much of each login it takes.

The traces for the other endpoints are complete too. In a `/register` trace,
`AuthHandlers.register` has three children: `UserRepo.findByEmail`,
`PasswordHasher.hash` and `UserRepo.insert`. In a `/me` trace,
`Authorization.verifyToken` has the child `Tokens.verify`, and
`AuthHandlers.me` has the child `UserRepo.findById`.
`Authorization.verifyToken` and `AuthHandlers.me` are siblings, which means they
sit side by side under the same parent. That is because the middleware finishes
its check before the handler starts.

## What people get wrong

A common mistake is to record whatever is easy to reach, without asking if it is
safe. In `login`, the payload is right there, and
`Effect.annotateCurrentSpan('email', payload.email)` is only one line. It works.
But it saves every email address anyone types, and every password pasted into the
wrong box, in a system where you do not control how long data is kept. If you
want to know who it was, record the id. If you have no id, you do not know who it
was, and the trace should say exactly that.

## Next

The trace for a successful login is now complete. But the login you will really
need to investigate is a failed one.
[When login fails](/learn/observability/06-when-login-fails) follows a failed
login from the 401 response to its span, to its log line, and back.
