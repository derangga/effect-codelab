---
title: The API as a value
order: 1
slug: 01-the-api-as-a-value
summary: Describe the register, login and user profile endpoints as one value the compiler can read, before you write any handler.
---

This is how most backends describe an endpoint.

```js
app.post('/register', async (req, res) => {
  const { email, password, name } = req.body
  // ...
  res.status(201).json(user)
})
```

You cannot ask this code questions. What does `/register` accept? You have to
read how it uses the body. What does it return? You have to read further. What
can go wrong, and with which status? You cannot know without running it. The
only description of the endpoint is what the function does.

In this chapter, you write the description down as an ordinary value, before any
handler exists.

## An endpoint is five facts

Without the framework, every HTTP endpoint is the same five facts:

1. A method, like `POST`.
2. A path, like `/register`.
3. What comes in.
4. What goes out when it works.
5. How it can fail, and with which status.

In the code above, facts one and two are arguments to `app.post`. You have to
guess facts three and four from what the function does. Fact five is usually a
comment, or nothing. We will write all five in one place, where the compiler can
see them.

## Describe the data first

Facts three and four describe the shape of some data. In Effect, you describe a
shape with a schema. A schema is a value that gives you both a TypeScript type
and a check that runs while the program runs. You write one definition and it
does both jobs. The [Basic Effect](/learn/basic-effect) track shows how to
build schemas. Here we only use them.

```ts twoslash
// src/domain.ts
import { Schema } from 'effect'

export const RegisterPayload = Schema.Struct({
  name: Schema.String,
  email: Schema.String,
  password: Schema.String,
})

export type RegisterPayload = typeof RegisterPayload.Type
//          ^?

export const PublicUser = Schema.Struct({
  id: Schema.String,
  name: Schema.String,
  email: Schema.String,
})
```

Everything in `domain.ts` is exported, because `api.ts` will import it. The same
is true for every file in this project. No file keeps anything private, because
each one exists to be put together in `main.ts`.

`RegisterPayload` is what a caller sends. `PublicUser` is what the caller gets
back, and it holds no password in any form. It is a first draft.
[The user table](/learn/http-auth-api/03-the-user-table) replaces it with a
shape built from the database row, and tells you when it does.

For now, those fields are plain strings.
[Email and password](/learn/http-auth-api/02-email-and-password) turns them
into an email that must look like an email and a password that must follow
rules. When it does, nothing else in this chapter has to change. That is why the
shape lives in one named value.

## Describe failures the same way

Fact five works the same way. A failure is a value with a tag (a name that
identifies it), some fields, and the HTTP status it should produce.

Failures get their own file, `errors.ts`. Every failure this service can return
goes in it. When a handler fails and you want to know what the caller sees, you
look in one place, not five.

```ts twoslash
// src/errors.ts
import { Schema } from 'effect'

export class EmailAlreadyTaken extends Schema.TaggedError<EmailAlreadyTaken>()(
  'EmailAlreadyTaken',
  { email: Schema.String },
  { httpApiStatus: 409 },
) {}
```

The third argument holds the status. Because you declare it here, no handler
ever writes `res.status(409)`. Every place that can return this error agrees on
what it means.

## All five facts in one endpoint

Now all five facts fit in one expression.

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
// ---cut---
// src/api.ts
import { HttpApiEndpoint, HttpApiSchema } from 'effect/http-api'
import { PublicUser, RegisterPayload } from './domain'
import { EmailAlreadyTaken } from './errors'

export const register = HttpApiEndpoint.post('register', '/register', {
  payload: RegisterPayload,
  success: PublicUser.pipe(HttpApiSchema.status(201)),
  error: EmailAlreadyTaken,
})
```

`'register'` is the name of this endpoint in your code. It is separate from the
path that HTTP callers use. `HttpApiSchema.status(201)` says that a successful
register returns 201, not the default 200.

Nothing is being served yet. `register` is only a value in a variable. You can
log it or pass it to a function.

## Group the endpoints

Login needs two more shapes and one more failure. Each one goes in the file for
its kind. The shapes go in `domain.ts`:

```ts twoslash
import { Schema } from 'effect'
// ---cut---
// src/domain.ts
export const LoginPayload = Schema.Struct({
  email: Schema.String,
  password: Schema.String,
})

export type LoginPayload = typeof LoginPayload.Type

export const LoginResult = Schema.Struct({ token: Schema.String })
```

The failure goes in `errors.ts`:

```ts twoslash
import { Schema } from 'effect'
// ---cut---
// src/errors.ts
export class InvalidCredentials extends Schema.TaggedError<InvalidCredentials>()(
  'InvalidCredentials',
  {},
  { httpApiStatus: 401 },
) {}
```

Then add two more endpoints to `api.ts`, a group that holds all three, and the
API itself.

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
import { HttpApiEndpoint, HttpApiSchema } from 'effect/http-api'
import { PublicUser, RegisterPayload } from './domain'
import { EmailAlreadyTaken } from './errors'

export const register = HttpApiEndpoint.post('register', '/register', {
  payload: RegisterPayload,
  success: PublicUser.pipe(HttpApiSchema.status(201)),
  error: EmailAlreadyTaken,
})
// ---cut---
// src/api.ts, below the register endpoint
import { HttpApi, HttpApiGroup } from 'effect/http-api'
import { LoginPayload, LoginResult } from './domain'
import { InvalidCredentials } from './errors'

export const login = HttpApiEndpoint.post('login', '/login', {
  payload: LoginPayload,
  success: LoginResult,
  error: InvalidCredentials,
})

export const me = HttpApiEndpoint.get('me', '/me', { success: PublicUser })

export const authGroup = HttpApiGroup.make('auth').add(register, login, me)

export const AuthApi = HttpApi.make('AuthApi').add(authGroup)
```

`/me` has no declared error yet. The caller of `/me` must prove who they are,
and checking that proof is a job for middleware, which you add later. You
declare the failure then, in one place, instead of repeating it on every
endpoint that needs a login.

## What you get from this

The whole public side of the service is now a value. That gives you three
things, and the rest of the track uses them.

First, the compiler can check your handlers against it. It refuses to build a
server that forgets an endpoint, or answers one with the wrong shape.

Second, you can generate a documentation page from it. That is
[Bonus: API docs with Scalar](/learn/http-auth-api/08-bonus-scalar).

Third, you can generate a client from it, so a frontend calls `login` and nobody
writes a URL. This track does not build that client, but the
[Fullstack Monorepo](/learn/fullstack-monorepo) track does exactly that.

## What people get wrong

The first mistake is to write the handler first, and treat the declaration as
paperwork to fill in later. The declaration is the contract: the promise about
what goes in and what comes out. When you write it first, the handler has no
decisions left to make. That is why the handlers in this track are only three or
four lines each.

The second mistake causes a compile error, so it is useful to see it now.
`HttpApiSchema.status` works when you pipe it onto a schema value. You cannot
pipe it onto a class that you are still declaring.

```ts twoslash
// @errors: 2310 2506
import { Schema } from 'effect'
import { HttpApiSchema } from 'effect/http-api'

class TooManyRequests extends Schema.TaggedError<TooManyRequests>()(
  'TooManyRequests',
  {},
).pipe(HttpApiSchema.status(429)) {}
```

The class ends up referring to itself in the expression it extends. On an error
class, pass the status as the third argument instead, as `EmailAlreadyTaken`
does above.

## Next

All three fields on `RegisterPayload` are still plain strings. This means the
service currently accepts `""` as an email and `"a"` as a password.
[Email and password](/learn/http-auth-api/02-email-and-password) gives them
stricter types. It ends with a surprise about what a caller actually sees when
a value fails the rules.
