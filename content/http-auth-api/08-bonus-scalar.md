---
title: 'Bonus: API docs with Scalar'
order: 8
slug: 08-bonus-scalar
summary: Turn the API value from the start of the track into a page where you can register, log in and call /me, without writing any documentation.
---

[The API as a value](/learn/http-auth-api/01-the-api-as-a-value) described the
whole service as a value. So far, only the server code has used it: the compiler
checked your handlers against it. Nothing else has used it.

That value knows every path, every method, every field of every payload, every
success shape, and every failure with its status. That is already most of a
documentation page, and you do not have to write any of it twice.

## OpenAPI describes the API as JSON

The step in between is OpenAPI, a standard way to describe an HTTP API as a JSON
document. Documentation pages, client generators and testing tools all read it.
Effect generates it from the API value. The document and the server come from
the same declaration, so the document is never out of date.

To get it, give a path when you build the API.

```ts
// src/main.ts, one new option on the ApiLive from the last chapter
const ApiLive = HttpApiBuilder.layer(AuthApi, {
  openapiPath: '/openapi.json',
}).pipe(/* the same provides as before, unchanged */)
```

Open that path and you see the whole service as JSON. A program can use it
easily, but it is hard for a person to read.

## Show it as a page with Scalar

Scalar is a tool that turns that JSON into a readable page. You add it with one
more layer.

```ts twoslash
import { Schema } from 'effect'
import { HttpApi, HttpApiEndpoint, HttpApiGroup } from 'effect/http-api'

const AuthApi = HttpApi.make('AuthApi').add(
  HttpApiGroup.make('auth').add(
    HttpApiEndpoint.get('me', '/me', { success: Schema.String }),
  ),
)
// ---cut---
// src/main.ts, with HttpApiScalar added to the import from 'effect/http-api'
import { HttpApiBuilder, HttpApiScalar } from 'effect/http-api'

const DocsLive = HttpApiScalar.layer(AuthApi, { path: '/docs' })
//    ^?
```

Add it next to the API layer, in the code that serves them:

```ts twoslash
import { Layer, Schema } from 'effect'
import { HttpRouter } from 'effect/http'
import {
  HttpApi,
  HttpApiBuilder,
  HttpApiEndpoint,
  HttpApiGroup,
  HttpApiScalar,
} from 'effect/http-api'
import { BunHttpServer } from '@effect/platform-bun'

const AuthApi = HttpApi.make('AuthApi').add(
  HttpApiGroup.make('auth').add(
    HttpApiEndpoint.get('me', '/me', { success: Schema.String }),
  ),
)

const AuthHandlers = HttpApiBuilder.group(AuthApi, 'auth', (handlers) =>
  handlers.handle('me', () => Layer.launch as never),
)

const ApiLive = HttpApiBuilder.layer(AuthApi, {
  openapiPath: '/openapi.json',
}).pipe(Layer.provide(AuthHandlers))

const DocsLive = HttpApiScalar.layer(AuthApi, { path: '/docs' })
// ---cut---
// src/main.ts
const ServerLive = HttpRouter.serve(Layer.mergeAll(ApiLive, DocsLive)).pipe(
  Layer.provide(BunHttpServer.layer({ port: 3000, hostname: '127.0.0.1' })),
)
```

Restart the server, open `http://127.0.0.1:3000/docs`, and you see the page. If
you prefer a different look, use `HttpApiSwagger.layer` with the same
arguments. It shows the same document in a different style.

## Explain what things are for

Generated documentation with no written explanations is only a list of data
shapes. The reader can see that `/register` takes an email and a password. They
cannot see that there are password rules. They also cannot see that a second
signup with the same email returns a 409 and does not overwrite the account.

Annotations add those explanations, next to the things they describe. An
annotation is extra information that you attach to part of the API. Add three of
them to the end of the `AuthApi` chain you already have.

```ts twoslash
// @filename: src/errors.ts
import { Schema } from 'effect'

export class ValidationFailed extends Schema.TaggedError<ValidationFailed>()(
  'ValidationFailed',
  {
    issues: Schema.Array(
      Schema.Struct({ path: Schema.String, message: Schema.String }),
    ),
  },
  { httpApiStatus: 400 },
) {}

export class InternalError extends Schema.TaggedError<InternalError>()(
  'InternalError',
  { message: Schema.String },
  { httpApiStatus: 500 },
) {}
// @filename: src/api.ts
import { HttpApi, HttpApiGroup, HttpApiMiddleware } from 'effect/http-api'
import { InternalError, ValidationFailed } from './errors'

const authGroup = HttpApiGroup.make('auth')

class ErrorHandler extends HttpApiMiddleware.Service<ErrorHandler>()(
  'ErrorHandler',
  { error: ValidationFailed },
) {}

class CrashHandler extends HttpApiMiddleware.Service<CrashHandler>()(
  'CrashHandler',
  { error: InternalError },
) {}
// ---cut---
// src/api.ts, with OpenApi added to the import from 'effect/http-api'
import { OpenApi } from 'effect/http-api'

export const AuthApi = HttpApi.make('AuthApi')
  .add(authGroup)
  .middleware(ErrorHandler)
  .middleware(CrashHandler)
  .annotate(HttpApi.PayloadParseOptions, { errors: 'all' })
  .annotate(OpenApi.Title, 'Auth API')
  .annotate(OpenApi.Version, '1.0.0')
  .annotate(
    OpenApi.Description,
    'Register an account, log in for a token, and read your own profile.',
  )
```

Endpoints and groups have the same `annotate` method. So you can put a sentence
that explains the 409 on the endpoint that returns it. This is the cheapest
documentation you will ever write, because it sits in the file that people
already edit when they change the behaviour.

## Send a token from the page

`/me` needs a token. If a documentation page cannot send one, you can read about
`/me` but you cannot try it.

This page can send one. The middleware declares
`security: { bearer: HttpApiSecurity.bearer }`, and that declaration is not only
for the server. It is part of the API value, so it appears in the OpenAPI
document. Scalar then knows that this endpoint takes a bearer token, and shows
an Authorize button for it.

You do not need to turn anything on. Declaring the middleware was enough.

Now you can use the whole service from one page:

1. Open `/docs`.
2. Find `POST /register` and send a name, an email and a password. You get a 201
   with your new user, and no password hash in it.
3. Try again with a password like `abc` and read the 400. All three password
   rules come back at once. This is the validation from
   [Email and password](/learn/http-auth-api/02-email-and-password) working
   together with the fix from
   [Hashing the password](/learn/http-auth-api/04-hashing-the-password).
4. Send `POST /login` with the same details and copy the token from the
   response.
5. Click Authorize and paste the token.
6. Send `GET /me`. You get your user back.
7. Click Authorize again, clear the token, and send `GET /me` once more. You get
   a 401.

That is seven steps without `curl`, and every step uses the real server.

## What people get wrong

The first mistake is to add the docs layer, see a page appear, and stop. A page
without annotations lists endpoints using the names that someone gave the
schemas. That is fine for the person who chose the names, but it does not help
anyone else. The main point of this chapter is the annotations, not the layer.

The second mistake is to save the generated document and share the copy. The
document is generated from your code. If you commit a copy, you create a second
version that goes out of date as soon as someone changes an endpoint. That is
exactly the problem that generating it should solve.

## What you have now

The service is about 350 lines of code. It:

- validates input and explains what it rejected
- never stores a password
- gives out a token that nobody can forge
- refuses a request without a token
- cannot return a password hash, even by mistake

Each of these comes from a type or a declaration, not from a rule that someone
has to remember to follow.

Here are three things to do next.

First, the [Fullstack Monorepo](/learn/fullstack-monorepo) track takes the same
API value and generates a typed client from it, so a frontend calls `login` and
nobody writes a URL or a `fetch` call.

Second, add tests, which this track did not cover. `HttpApiTest` runs the real
handlers without opening a network connection or a port. You choose the database
by swapping the repository layer.
[Effect-native testing and review](/learn/basic-effect/09-testing) shows the
approach on a smaller service.

Third, read the [Anti-patterns](/learn/anti-patterns) track. It collects the
habits that quietly undo all of this. It is a faster read after you have built
something that does it right.
