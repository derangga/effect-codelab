---
title: Email and password
order: 2
slug: 02-email-and-password
summary: Write three password rules as three separate checks with their own messages, report them all at once, and find a surprise when you connect them to an endpoint.
---

The rules are ordinary. A password must have at least six characters, an
uppercase letter, and a number. People usually write it like this.

```js
const ok = /^(?=.*[A-Z])(?=.*[0-9]).{6,}$/.test(password)
if (!ok) throw new Error('Password is not strong enough')
```

It works, but it is frustrating for the person who signs up. They type `banana`
and get that sentence. They add a capital B and get the same sentence. They add
a number, and finally they get in. That is three tries, and the service never
said which rule they broke. The regex knows, but it has no way to tell anyone.

This chapter fixes that, and then finds a bigger problem.

## A check is a condition with a message

Start with one rule. A check is a condition that you attach to a schema. The
schema rejects any value that fails it.

```ts twoslash
import { Schema } from 'effect'

const Password = Schema.String.pipe(
  Schema.check(Schema.isMinLength(6, { message: 'Password must be at least 6 characters' })),
)
```

`Schema.String` is the starting schema. `Schema.check` makes it stricter. The
second argument to `isMinLength` holds the message. The message stays with the
rule. You do not write it at the place where you test the rule.

That is why this is better than the regex. The condition and its explanation are
one thing, so they cannot get out of step.

## Three rules, three messages

`Schema.check` accepts as many checks as you give it.

```ts twoslash
// src/domain.ts
import { Schema } from 'effect'

export const Password = Schema.String.pipe(
  Schema.check(
    Schema.isMinLength(6, { message: 'Password must be at least 6 characters' }),
    Schema.isPattern(/[A-Z]/, { message: 'Password must contain an uppercase letter' }),
    Schema.isPattern(/[0-9]/, { message: 'Password must contain a digit' }),
  ),
)
```

Now you have three rules, and each one has its own sentence. The next step is to
get those sentences out.

## Read the failure

Checking a value can fail, so it is an Effect. An Effect is a value that
describes a step to run, and that step can succeed or fail. Checking unknown
input against a schema is called decoding. `Schema.decodeUnknownEffect` turns a
schema into a function that takes any value. It either gives you a valid value
or fails.

```ts twoslash
import { Effect, Schema, SchemaIssue } from 'effect'

const Password = Schema.String.pipe(
  Schema.check(
    Schema.isMinLength(6, { message: 'Password must be at least 6 characters' }),
    Schema.isPattern(/[A-Z]/, { message: 'Password must contain an uppercase letter' }),
    Schema.isPattern(/[0-9]/, { message: 'Password must contain a digit' }),
  ),
)
// ---cut---
const decode = Schema.decodeUnknownEffect(Password)
const format = SchemaIssue.makeFormatterDefault()

const program = decode('banana').pipe(
  Effect.catchTag('SchemaError', (error) =>
    Effect.log(format(error.issue)),
  ),
)
```

Run that and you get one line:

```
Password must contain an uppercase letter
```

Only one message, not three. The password is also missing a number, and nothing
told you. That is the same problem the regex had.

## Ask for all the failures

By default, decoding stops at the first failure. You can ask it to collect all
of them.

```ts twoslash
import { Effect, Schema, SchemaIssue } from 'effect'

const Password = Schema.String.pipe(
  Schema.check(
    Schema.isMinLength(6, { message: 'Password must be at least 6 characters' }),
    Schema.isPattern(/[A-Z]/, { message: 'Password must contain an uppercase letter' }),
    Schema.isPattern(/[0-9]/, { message: 'Password must contain a digit' }),
  ),
)
// ---cut---
const decodeAll = Schema.decodeUnknownEffect(Password, { errors: 'all' })
const format = SchemaIssue.makeFormatterStandardSchemaV1()

const program = decodeAll('abc').pipe(
  Effect.catchTag('SchemaError', (error) =>
    Effect.log(format(error.issue).issues.map((issue) => issue.message)),
  ),
)
```

Now all three messages arrive together:

```
[ "Password must be at least 6 characters",
  "Password must contain an uppercase letter",
  "Password must contain a digit" ]
```

The caller needs one try instead of three. That is the whole reason to use three
checks instead of one regex, and `{ errors: 'all' }` is the option that makes
it work.

Watch out for two details here. First, the failure is a `SchemaError`, and the
formatter wants the `issue` inside it, not the error itself. Second, the `path`
of each issue is an array of keys, not a string. You get `['password']`, not
`'password'`. This matters as soon as you validate a whole object instead of one
field.

## Add a brand to email

Email gets a check too, plus one more thing.

```ts twoslash
// src/domain.ts
import { Schema } from 'effect'

export const Email = Schema.String.pipe(
  Schema.check(
    Schema.isPattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/, { message: 'Not a valid email' }),
  ),
  Schema.brand('Email'),
)

export type Email = typeof Email.Type
//          ^?
```

A brand is a label on a type that makes it different from the type it is built
on. `Email` is still a string while the program runs. But TypeScript no longer
accepts just any string where it expects an `Email`. Take a function with the
parameters `(email: Email, name: string)`. You cannot pass its arguments in the
wrong order. Without the brand, that mistake passes the typecheck and causes
real trouble later.

[The user table](/learn/http-auth-api/03-the-user-table) needs this brand for a
different reason, so add it now.

## Connect the checks to a server

Three things must happen before a request can reach these checks:

1. The payload has to use them.
2. A handler has to answer the endpoint.
3. A server has to be listening.

In `src/domain.ts`, each field in the payload takes one word:

```ts twoslash
import { Schema } from 'effect'

const Password = Schema.String.pipe(
  Schema.check(
    Schema.isMinLength(6, { message: 'Password must be at least 6 characters' }),
    Schema.isPattern(/[A-Z]/, { message: 'Password must contain an uppercase letter' }),
    Schema.isPattern(/[0-9]/, { message: 'Password must contain a digit' }),
  ),
)

const Email = Schema.String.pipe(
  Schema.check(
    Schema.isPattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/, { message: 'Not a valid email' }),
  ),
  Schema.brand('Email'),
)
// ---cut---
// src/domain.ts, replacing the plain strings from the last chapter
export const RegisterPayload = Schema.Struct({
  name: Schema.String,
  email: Email,
  password: Password,
})

export const LoginPayload = Schema.Struct({
  email: Email,
  password: Schema.String,
})
```

`LoginPayload` keeps a plain string for the password on purpose. Login checks a
password. It does not choose one. An account created before the rules became
stricter must still be able to log in.

Next, create a new file, `src/handlers.ts`. A group does not build until every
endpoint in it has a handler. You cannot write any of the three yet, so each
handler just says that it is not written.

```ts twoslash
// @filename: src/domain.ts
import { Schema } from 'effect'

export const RegisterPayload = Schema.Struct({
  name: Schema.String,
  email: Schema.String,
  password: Schema.String,
})
export type RegisterPayload = typeof RegisterPayload.Type

export const PublicUser = Schema.Struct({
  id: Schema.String,
  name: Schema.String,
  email: Schema.String,
})

export const LoginPayload = Schema.Struct({
  email: Schema.String,
  password: Schema.String,
})
export type LoginPayload = typeof LoginPayload.Type

export const LoginResult = Schema.Struct({ token: Schema.String })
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
// @filename: src/api.ts
import { HttpApi, HttpApiEndpoint, HttpApiGroup, HttpApiSchema } from 'effect/http-api'
import { LoginPayload, LoginResult, PublicUser, RegisterPayload } from './domain'
import { EmailAlreadyTaken, InvalidCredentials } from './errors'

export const register = HttpApiEndpoint.post('register', '/register', {
  payload: RegisterPayload,
  success: PublicUser.pipe(HttpApiSchema.status(201)),
  error: EmailAlreadyTaken,
})

export const login = HttpApiEndpoint.post('login', '/login', {
  payload: LoginPayload,
  success: LoginResult,
  error: InvalidCredentials,
})

export const me = HttpApiEndpoint.get('me', '/me', { success: PublicUser })

export const authGroup = HttpApiGroup.make('auth').add(register, login, me)

export const AuthApi = HttpApi.make('AuthApi').add(authGroup)
// @filename: src/handlers.ts
// ---cut---
// src/handlers.ts
import { Effect } from 'effect'
import { HttpApiBuilder } from 'effect/http-api'
import { AuthApi } from './api'

export const AuthHandlers = HttpApiBuilder.group(AuthApi, 'auth', (handlers) =>
  handlers
    .handle('register', () => Effect.die('register is not written yet'))
    .handle('login', () => Effect.die('login is not written yet'))
    .handle('me', () => Effect.die('me is not written yet')),
)
```

`Effect.die` crashes on purpose. You replace these three lines one at a time,
starting in
[Hashing the password](/learn/http-auth-api/04-hashing-the-password). That
chapter also explains `HttpApiBuilder.group`. For now, the lines are there so
that you have something to run.

The last step is the server. `src/main.ts` still holds the `1 + 1` code from the
setup steps. Replace the whole file:

```ts twoslash
// @filename: src/domain.ts
import { Schema } from 'effect'

export const RegisterPayload = Schema.Struct({
  name: Schema.String,
  email: Schema.String,
  password: Schema.String,
})
export type RegisterPayload = typeof RegisterPayload.Type

export const PublicUser = Schema.Struct({
  id: Schema.String,
  name: Schema.String,
  email: Schema.String,
})

export const LoginPayload = Schema.Struct({
  email: Schema.String,
  password: Schema.String,
})
export type LoginPayload = typeof LoginPayload.Type

export const LoginResult = Schema.Struct({ token: Schema.String })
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
// @filename: src/api.ts
import { HttpApi, HttpApiEndpoint, HttpApiGroup, HttpApiSchema } from 'effect/http-api'
import { LoginPayload, LoginResult, PublicUser, RegisterPayload } from './domain'
import { EmailAlreadyTaken, InvalidCredentials } from './errors'

export const register = HttpApiEndpoint.post('register', '/register', {
  payload: RegisterPayload,
  success: PublicUser.pipe(HttpApiSchema.status(201)),
  error: EmailAlreadyTaken,
})

export const login = HttpApiEndpoint.post('login', '/login', {
  payload: LoginPayload,
  success: LoginResult,
  error: InvalidCredentials,
})

export const me = HttpApiEndpoint.get('me', '/me', { success: PublicUser })

export const authGroup = HttpApiGroup.make('auth').add(register, login, me)

export const AuthApi = HttpApi.make('AuthApi').add(authGroup)
// @filename: src/handlers.ts
import { Effect } from 'effect'
import { HttpApiBuilder } from 'effect/http-api'
import { AuthApi } from './api'

export const AuthHandlers = HttpApiBuilder.group(AuthApi, 'auth', (handlers) =>
  handlers
    .handle('register', () => Effect.die('register is not written yet'))
    .handle('login', () => Effect.die('login is not written yet'))
    .handle('me', () => Effect.die('me is not written yet')),
)
// @filename: src/main.ts
// ---cut---
// src/main.ts
import { Layer } from 'effect'
import { HttpRouter } from 'effect/http'
import { HttpApiBuilder } from 'effect/http-api'
import { BunHttpServer, BunRuntime } from '@effect/platform-bun'
import { AuthApi } from './api'
import { AuthHandlers } from './handlers'

const ApiLive = HttpApiBuilder.layer(AuthApi).pipe(Layer.provide(AuthHandlers))

const ServerLive = HttpRouter.serve(ApiLive).pipe(
  Layer.provide(BunHttpServer.layer({ port: 3000, hostname: '127.0.0.1' })),
)

BunRuntime.runMain(Layer.launch(ServerLive))
```

Every value in that file is a layer, which is Effect's word for a recipe that
builds one piece of the running program. There are two to notice for now.
`HttpApiBuilder.layer` connects the handlers to the API declaration, and
`BunHttpServer.layer` is the server they run on.
[Me and the public user](/learn/http-auth-api/07-me-and-the-public-user) goes
through the finished version of this file line by line. It also explains why the
code sets the hostname and does not leave it to Bun.

Start the server:

```sh
bun run --watch src/main.ts
```

You should see this:
```
INFO (#2): Listening on http://127.0.0.1:3000
```

`--watch` restarts the server when you save a file. The rest of the track
assumes you leave it running.

If another program already uses port 3000, you get this instead, and the process
stops:

```
ERROR (#2): Error: Failed to start server. Is port 3000 in use?
```

It is right to stop. A server that cannot listen has nothing useful to do. So a
port that is already taken causes a defect, a failure that your code is not
meant to catch. The `Effect.die` in your placeholder handlers causes a defect
too. [Typed errors and recovery](/learn/basic-effect/03-typed-errors) explains
the difference between defects and other errors. To fix it, stop the program
that uses the port, or change the number in `main.ts`. The usual cause is a
`--watch` command still running in another tab.

## What the caller gets

Send the server a bad request.

```sh
curl -i -X POST 127.0.0.1:3000/register \
  -H 'content-type: application/json' \
  -d '{"name":"Ada","email":"nope","password":"abc"}'
```

This is the entire response.

```
HTTP/1.1 400 Bad Request
Date: Mon, 14 Sep 2026 07:12:42 GMT
Content-Length: 0

```

There is no body. It is not a shorter body or a general message. It is zero
bytes, with no content type. The four messages you just wrote exist, but the
caller gets none of them.

They went to the server log instead, and only the first one:

```
HttpApiSchemaError: Payload {
  [cause]: SchemaError: Not a valid email
    at ["email"]
}
```

It gets worse. Send a request with no `password` field at all, and you get
exactly the same response. The caller cannot tell the difference between a rule
they broke and a field they forgot.

## What people get wrong

People assume that because they wrote the messages, the caller receives them.
The messages are real and correct. But by default they go to a server log, and
the person filling in your signup form cannot read it. The mistake is to write
good validation messages and never check what a client receives. It is easy to
make, because everything looks right from the server side.

You do not fix it with more schemas. You fix it with one piece of setup code
that applies to the whole API. It makes more sense to add it next to a working
endpoint, so it comes later.

## Next

[The user table](/learn/http-auth-api/03-the-user-table) stores users in a
sqlite table, using these two schemas, and builds a repository for it. A
repository is the code that reads and writes the table. Then
[Hashing the password](/learn/http-auth-api/04-hashing-the-password) puts a body
back into that empty 400 response.
