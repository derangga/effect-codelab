---
title: HTTP Auth API
order: 1
theme: applications
level: intermediate
icon: Shield
prereq: Assumes the Basic Effect track
summary: Eight chapters that build a backend on sqlite for registration, login and user profiles, with input validation, hashed passwords, and an endpoint protected by a JSON Web Token.
---

This track builds a small backend with three endpoints. `POST /register`
creates an account. `POST /login` returns a token. `GET /me` returns the
signed-in user, and refuses anyone without a valid token.

Three endpoints are enough, because they cover the problems every real service
has:

- input you cannot trust
- a secret you must not leak
- a password you must never store as written
- a rule about who is allowed in

The database is sqlite. It is a single file, and you do not need to run a
database server.

This track is documentation. It describes a project but does not include one,
so nothing here is built inside this repository. Every code block is compiled
when this site builds. If an example does not typecheck, the build fails, so
the broken example never reaches you.

The HTTP, schema and SQL modules come from `effect/http`, `effect/http-api`,
`effect/schema` and `effect/sql`. They are part of the `effect` package itself,
not a separate package. Before you build on them, you should know how much
Effect promises not to change them.

## How stable these modules are

Effect v4 is stable. Its core follows semantic versioning (semver), so a minor
release will not break code that uses `Effect` or `Layer`. The HTTP, schema and
SQL modules are the exception. Their type documentation tags their exports
`@stability unstable`. The
[`4.0.0` release notes](https://github.com/Effect-TS/effect/releases/tag/effect%404.0.0)
say what that tag means: an API with it "may have breaking changes in minor
releases".

The tag is about how the API may change, not about whether the code works.
Michael Arnaldi, who maintains Effect, said it directly:

> That said as for anything in Effect unstable means the api might change, not
> that it's not ready for prod

![A post by Michael Arnaldi reading: That said as for anything in Effect unstable means the api might change, not that it's not ready for prod](/images/effect-unstable-reason.webp)

[Michael Arnaldi's post on X](https://x.com/MichaelArnaldi/status/2090043454193639661),
19 August 2026.

So plan for a rename, not a rewrite. A later release may move a function or
change an argument, and the compiler will show you exactly where. Nothing in
this track is a prototype, or a preview of a real implementation that arrives
later. This is the implementation. Only the names in the API may still change.

That is also why every version below is pinned to an exact number. You should
upgrade when you decide to, not by surprise in the middle of a chapter.

## Set up a project

This track runs on [Bun](https://bun.sh), so install Bun first, whichever
package manager you use. The project needs two things that are built into Bun:
the sqlite driver and password hashing. You can install the packages with any
package manager, so pick the one you already use.

### 1. Create the project and install the packages

Every `effect` and `@effect/*` package shares one version number, and the
versions must match exactly. If you mix them, you do not get a warning. You get
a type error in a confusing place.

`--exact` matters. With a version range, an update can change the types, and
code that compiled yesterday stops compiling. The HTTP and SQL modules may
change in a minor release.

`typescript@7.0.2` is the rewritten TypeScript compiler. It still installs a
command called `tsc`. When you run `tsc --version` through your package
manager, it should print `Version 7.0.2`.

`jose` is the only dependency here that is not part of Effect or Bun. It signs
and verifies the token in
[Signing the token](/learn/http-auth-api/05-signing-the-token). Effect has
nothing for JSON Web Tokens (JWT), and you should not write that code yourself.

#### Tab: bun

```sh
mkdir effect-auth-api
cd effect-auth-api
bun init -y
bun add --exact effect@4.1.5
bun add --exact @effect/platform-bun@4.1.5
bun add --exact @effect/sql-sqlite-bun@4.1.5
bun add --exact jose@6.2.12
bun add -d --exact @effect/tsgo@0.45.0 typescript@7.0.2 @types/bun@1.4.2
```

#### Tab: npm

```sh
mkdir effect-auth-api
cd effect-auth-api
npm init -y
npm install --save-exact effect@4.1.5 @effect/platform-bun@4.1.5 @effect/sql-sqlite-bun@4.1.5 jose@6.2.12
npm install --save-dev --save-exact @effect/tsgo@0.45.0 typescript@7.0.2 @types/bun@1.4.2
```

#### Tab: pnpm

```sh
mkdir effect-auth-api
cd effect-auth-api
pnpm init
pnpm add --save-exact effect@4.1.5 @effect/platform-bun@4.1.5 @effect/sql-sqlite-bun@4.1.5 jose@6.2.12
pnpm add --save-dev --save-exact @effect/tsgo@0.45.0 typescript@7.0.2 @types/bun@1.4.2
```

#### Tab: yarn

```sh
mkdir effect-auth-api
cd effect-auth-api
yarn init -y
yarn add --exact effect@4.1.5 @effect/platform-bun@4.1.5 @effect/sql-sqlite-bun@4.1.5 jose@6.2.12
yarn add --dev --exact @effect/tsgo@0.45.0 typescript@7.0.2 @types/bun@1.4.2
```

### 2. Turn on strict mode

Effect reads your types to work out how your code can fail and what it depends
on. Without `strict`, those results are wrong in ways that are hard to see. In
`tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "skipLibCheck": true,
    "noEmit": true,
    "types": ["bun"],
    "plugins": [{ "name": "@effect/language-service" }]
  },
  "include": ["src"]
}
```

You must keep `strict` on. The plugin is the Effect language service, which you
installed above as `@effect/tsgo`. It catches mistakes in Effect code that
TypeScript alone cannot see. The plugin only loads if your editor uses the
TypeScript version in your project. In VS Code, run
`TypeScript: Select TypeScript Version` and choose `Use Workspace Version`.

### 3. Set the signing secret

The app reads one environment variable, and does not start without it. Put it
in `.env`:

```sh
JWT_SECRET=change-me-to-something-long-and-random
```

[Signing the token](/learn/http-auth-api/05-signing-the-token) explains how
the app reads this value and why, and why the value never appears in a log.

### 4. Check that it works

Put this in `src/main.ts`:

```ts twoslash
import { Effect } from 'effect'

const program = Effect.gen(function* () {
  yield* Effect.log('Effect is set up')
  return 1 + 1
})

Effect.runPromise(program).then(console.log)
```

Run it with Bun, whichever package manager you used to install the packages:
`bun run src/main.ts`. You should see a log line with a timestamp, and then
`2`.

## Project structure

All your code goes in seven files under `src`. You do not need to create them
now. Each file appears in the chapter that first needs it. Every code block
names its file on the first line, like `// src/domain.ts`, so you always know
where the code belongs.

```
effect-auth-api/
├── .env              JWT_SECRET, and nothing else
├── package.json
├── tsconfig.json
└── src/
    ├── domain.ts     schemas and branded types
    ├── errors.ts     every failure the service can answer with, and its status
    ├── api.ts        the HttpApi value: endpoints, groups, middleware declarations
    ├── repo.ts       UserRepo, the only file in the project that writes SQL
    ├── auth.ts       hashing, tokens, and the middleware implementations
    ├── handlers.ts   one function per endpoint
    └── main.ts       the layer graph, and the line that starts the server
```

The files are split this way for a reason, not just to look tidy. Notice two
pairs before you start.

`api.ts` holds what a client is allowed to know. `auth.ts` holds what only the
server may see. That is why the middleware is declared in `api.ts` and
implemented in `auth.ts`. Middleware is code that runs on a request before the
endpoint's own code, for example to check a token.
[The middleware](/learn/http-auth-api/06-the-middleware) explains the full
reason. In short, a frontend should never be able to import the file that holds
your signing secret.

`repo.ts` is the only file that writes SQL. `handlers.ts` is the only file that
answers requests, with one handler for each endpoint. A handler is the function
that answers a request. Neither file knows how the other works, so if you
replace sqlite, you change one file and no handlers.

`errors.ts` is different from the rest. It groups code by what it is, which is
errors, not by what it does. If each error lived in the file that raises it, you
would have to look in five places to learn what a caller can receive. In one
file, it is a list you can read in ten seconds, with every status the
service returns in one view.

## How the chapters work

Each chapter starts with a problem, builds one idea, and shows a common mistake
with that idea.

Read them in order.
[Email and password](/learn/http-auth-api/02-email-and-password) ends with a
problem on purpose.
[Hashing the password](/learn/http-auth-api/04-hashing-the-password) solves it.

## Roadmap

1. [The API as a value](/learn/http-auth-api/01-the-api-as-a-value)
2. [Email and password](/learn/http-auth-api/02-email-and-password)
3. [The user table](/learn/http-auth-api/03-the-user-table)
4. [Hashing the password](/learn/http-auth-api/04-hashing-the-password)
5. [Signing the token](/learn/http-auth-api/05-signing-the-token)
6. [The middleware](/learn/http-auth-api/06-the-middleware)
7. [Me and the public user](/learn/http-auth-api/07-me-and-the-public-user)
8. [Bonus: API docs with Scalar](/learn/http-auth-api/08-bonus-scalar)

## What this track leaves out

Real authentication needs more than three endpoints. Here is what this track
leaves out, so you know what you still have to think about:

- Refresh tokens and logout. A token here works for one hour and then stops. To
  end a session early, you need to keep a list of revoked (cancelled) tokens.
  That is a database design question, not an Effect question.
- Password reset and email verification. Both need to send email, so they would
  need a chapter about an email provider.
- Rate limiting on login, which means limiting how often someone can try.
  Without it, anyone can keep guessing passwords all day and get a 401 for each
  wrong guess. The limit belongs in front of the endpoint, as middleware shaped
  like the one that protects `/me`.
- CORS and roles. CORS (Cross-Origin Resource Sharing) controls which websites
  can call your API from a browser. It takes one layer (one piece of setup), and
  roles take one check. Neither teaches anything that the rest of the track does not.

None of these are Effect problems. You would solve them the same way in any
framework. They are missing because of length, not because they are hard.

## Where to go next

The [Fullstack Monorepo](/learn/fullstack-monorepo) track uses the same HTTP
modules to build a frontend as well as a backend. Its client is generated from
the API, not written by hand. The [Anti-patterns](/learn/anti-patterns) track
collects the habits that undo the benefits of everything here.
