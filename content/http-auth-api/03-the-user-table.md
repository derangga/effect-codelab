---
title: The user table
order: 3
slug: 03-the-user-table
summary: One declaration gives you the table, the insert and the response, plus a repository over sqlite that cannot hand a password hash to a caller.
---

You have to store a user somewhere, and the obvious place for the SQL is the
handler that needs it. That works until a second handler needs the same query.
It also never survives a change of database.

So the SQL goes behind a repository: an object with a few named methods, such
as `insert` and `findById`. The rest of the code calls them without knowing
that there is a database at all. This is the argument for
[services](/learn/basic-effect/06-services), applied to storage. A service is
an object that your code asks for by name instead of building it itself.

## Talking to sqlite

Sqlite keeps a database in a single file, so to connect you only name the file.

```ts twoslash
// src/main.ts
import { SqliteClient } from '@effect/sql-sqlite-bun'

const SqlLive = SqliteClient.layer({ filename: 'auth.db' })
//    ^?
```

That is a layer, which is Effect's word for a recipe that builds something the
rest of the program can ask for. Look at the two `never`s in the type. They say
that this layer cannot fail, and that it needs nothing else to be built. Sqlite
really is that simple to start.

The layer goes in `main.ts` rather than `repo.ts` because which database to use
is a choice about this deployment, not about users. The repository asks for a
database and does not care which file it is. That is why a test can give it a
different one. Nothing uses `SqlLive` yet. The last section of this chapter
passes it to the repository.

## One row, three shapes

A user row has five columns, and you need it in three different shapes:

- what the table holds, including the password hash.
- what you supply when you insert a row. This is the same thing without the id
  and the timestamp, because those are generated.
- what a response is allowed to contain. This is the row without the password
  hash.

Writing each one out is not hard, and it is a good habit to state a shape
explicitly instead of inferring it. Here are two of the three:

```ts twoslash
import { Schema } from 'effect'
// ---cut---
const UserRow = Schema.Struct({
  id: Schema.String,
  name: Schema.String,
  email: Schema.String,
  passwordHash: Schema.String,
  createdAt: Schema.String,
})

const PublicUser = Schema.Struct({
  id: Schema.String,
  name: Schema.String,
  email: Schema.String,
  createdAt: Schema.String,
})
```

The cost is not the typing. The cost is that nothing connects the two shapes.
If you add a `phone` column, that is one decision, but you have to write it
twice, in two files. You can get the second edit wrong in two ways, and neither
one gives you an error. If you leave `phone` out of the response, the field
never appears. If you copy the row too faithfully, the password hash appears.
No test fails, and the build does not fail either.

## One declaration, every shape

`Model.Class` declares the fields once and derives the other shapes from them.
First, the id gets a brand of its own, built the same way as `Email` in [Email
and password](/learn/http-auth-api/02-email-and-password). Then a user id and
any other string are no longer interchangeable.

```ts twoslash
import { Schema } from 'effect'

const Email = Schema.String.pipe(
  Schema.check(
    Schema.isPattern(/^[^\s@]+@[^\s@]+\.[^\s@]+$/, { message: 'Not a valid email' }),
  ),
  Schema.brand('Email'),
)
// ---cut---
// src/domain.ts
import { Model } from 'effect/schema'

export const UserId = Schema.String.pipe(Schema.brand('UserId'))

export class User extends Model.Class<User>('User')({
  id: Model.UuidV7Insert(UserId),
  name: Schema.String,
  email: Email,
  passwordHash: Model.Sensitive(Schema.String),
  createdAt: Model.DateTimeInsert,
}) {}
```

The `Model` import goes at the top of `domain.ts` with the other import, and
the rest goes below `Email`. Unlike `Email`, `UserId` has no check on it. There
is no format to test, because nobody writes an id by hand. The code generates
every id there will ever be.

Three of those field wrappers do the main work:

- `Model.Sensitive` means the field belongs to the database and never appears
  in JSON.
- `Model.UuidV7Insert` generates an id when you insert. Version 7 uuids sort by
  the time they were made, so rows come back in creation order with no extra
  work.
- `Model.DateTimeInsert` records the time when the row is written.

This is why the brand matters. `Model.UuidV7Insert` does not just prefer a
branded schema, it requires one. If you give it a plain `Schema.String`, the
code does not compile.

## The derived schemas

`User` is now four schemas under one name.

```ts twoslash
import { Schema } from 'effect'
import { Model } from 'effect/schema'

const UserId = Schema.String.pipe(Schema.brand('UserId'))
const Email = Schema.String.pipe(Schema.brand('Email'))

class User extends Model.Class<User>('User')({
  id: Model.UuidV7Insert(UserId),
  name: Schema.String,
  email: Email,
  passwordHash: Model.Sensitive(Schema.String),
  createdAt: Model.DateTimeInsert,
}) {}
// ---cut---
type UserJson = typeof User.json.Type
//   ^?
```

There is no `passwordHash` in this type. That is not because a handler leaves
it out. The type does not have that field at all. [Me and the public
user](/learn/http-auth-api/07-me-and-the-public-user) uses exactly this schema
as the response for `/me`. The compiler then enforces the rule that you would
otherwise have to remember yourself.

That means you can remove something. The `PublicUser` that you wrote in
`domain.ts` in [The API as a value](/learn/http-auth-api/01-the-api-as-a-value)
was a first sketch of this shape. `User.json` is the same idea, but derived
instead of typed by hand. Delete `PublicUser` from `domain.ts`, and change
`api.ts` to use `User.json` where it used `PublicUser`. The two endpoints that
use it are `register` and `me`. The file now looks like this:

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

export const LoginPayload = Schema.Struct({
  email: Email,
  password: Schema.String,
})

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
// @filename: src/api.ts
// ---cut---
// src/api.ts, with PublicUser gone
import { HttpApi, HttpApiEndpoint, HttpApiGroup, HttpApiSchema } from 'effect/http-api'
import { LoginPayload, LoginResult, RegisterPayload, User } from './domain'
import { EmailAlreadyTaken, InvalidCredentials } from './errors'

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

export const me = HttpApiEndpoint.get('me', '/me', { success: User.json })

export const authGroup = HttpApiGroup.make('auth').add(register, login, me)

export const AuthApi = HttpApi.make('AuthApi').add(authGroup)
```

Now no hand written copy of a user is left.

## The table that matches

Both generated fields are encoded as text, so both columns are text. A uuid is
a string like `01a09ec8-ebe4-778e-916a-e09205d04a03`, and a timestamp is a
string like `2026-09-14T07:19:22.855Z`.

```sql
-- run from src/repo.ts when the layer starts
CREATE TABLE IF NOT EXISTS users (
  id           TEXT PRIMARY KEY,
  name         TEXT NOT NULL,
  email        TEXT NOT NULL UNIQUE,
  passwordHash TEXT NOT NULL,
  createdAt    TEXT NOT NULL
)
```

The column names are exactly the field names, so they are in camel case here.
The `UNIQUE` on email makes the database itself reject a duplicate signup. A
check in your code is not enough, because two requests that arrive at the same
time can both pass it.

In this track, running that statement when the layer starts is the only
migration step, meaning the only step that sets up or changes the structure of
the database. It has a clear limit: it can create a table, but it can never
change one. The first time you need to change a column, use `SqliteMigrator`
and a folder of numbered files instead.

## The repository

Most of the methods are the same four that every table needs, so they are
generated from the model.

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
// @filename: src/repo.ts
// ---cut---
// src/repo.ts
import { Effect } from 'effect'
import { SqlModel } from 'effect/sql'
import { User } from './domain'

const repository = Effect.gen(function* () {
  return yield* SqlModel.makeRepository(User, {
    tableName: 'users',
    spanPrefix: 'UserRepo',
    idColumn: 'id',
  })
})
```

That gives you `insert`, `update`, `findById` and `delete`.

It cannot give you the query that this API actually needs. To log somebody in,
you have to find them by email. No generator can guess that, so you write it
yourself.

The finished file puts three things together: the table, the generated methods,
and the one query written by hand.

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
```

`UserRepo.layer` is what the rest of the application asks for, and it is the
only thing this file exports. Nothing outside the file knows that there is SQL
in it.

`findOneOption` returns an `Option`, which is either `Some` with a user or
`None` with nothing. That matters in [Signing the
token](/learn/http-auth-api/05-signing-the-token), because an unknown email is
a normal result of a login attempt, not an error. The related function
`findOne` treats a missing row as a failure instead, and so does the generated
`findById`.

## Connecting it to the server

`SqlLive` and `UserRepo.layer` are both recipes, and so far nothing has asked
for either one. You connect them in `main.ts`.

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
// @filename: src/api.ts
import { HttpApi, HttpApiEndpoint, HttpApiGroup, HttpApiSchema } from 'effect/http-api'
import {
  LoginPayload,
  LoginResult,
  RegisterPayload,
  User,
} from './domain'
import { EmailAlreadyTaken, InvalidCredentials } from './errors'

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

export const me = HttpApiEndpoint.get('me', '/me', { success: User.json })

export const AuthApi = HttpApi.make('AuthApi').add(
  HttpApiGroup.make('auth').add(register, login, me),
)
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
import { Layer } from 'effect'
import { HttpRouter } from 'effect/http'
import { HttpApiBuilder } from 'effect/http-api'
import { BunHttpServer, BunRuntime } from '@effect/platform-bun'
import { SqliteClient } from '@effect/sql-sqlite-bun'
import { AuthApi } from './api'
import { AuthHandlers } from './handlers'
// ---cut---
// src/main.ts, the ApiLive from the last chapter with the repository added
import { UserRepo } from './repo'

const SqlLive = SqliteClient.layer({ filename: 'auth.db' })

const ApiLive = HttpApiBuilder.layer(AuthApi).pipe(
  Layer.provide(AuthHandlers),
  HttpRouter.provideRequest(UserRepo.layer.pipe(Layer.provide(SqlLive))),
)
```

`SqlLive` goes to `UserRepo.layer` rather than to the application, because only
the repository needs a database. `provideRequest` is the version of
`Layer.provide` that reaches a handler. Effect tracks what a handler asks for
as a separate kind of requirement, and a plain `Layer.provide` does not satisfy
it. If you use `Layer.provide` here instead, the compiler keeps asking for
`UserRepo` once a handler uses it. The layer is still built only once, when the
server starts. No handler asks for `UserRepo` yet, so no response changes.

But something on disk does change. If the `--watch` command from [Email and
password](/learn/http-auth-api/02-email-and-password) is still running, saving
`main.ts` restarted the server. If not, start it:

```sh
bun run --watch src/main.ts
```

The server keeps that terminal busy, so look at the database from a second one:

```sh
sqlite3 auth.db '.schema users'
```

```
CREATE TABLE users (
      id           TEXT PRIMARY KEY,
      name         TEXT NOT NULL,
      ...
    );
```

The file and the table both appeared at startup, because building `UserRepo` is
what runs that `CREATE TABLE` statement.

## What people get wrong

A common mistake is to call `insert` with only the fields you have.

```ts
yield* repo.insert({ name, email, passwordHash })
```

That does not compile. The error is confusing, because it asks for `id` and
`createdAt`, the two fields that the model was supposed to generate. The model
generates them in a constructor, not in `insert`.

```ts
const row = yield* User.insert.makeEffect({ name, email, passwordHash })
yield* repo.insert(row)
```

It always takes two steps. `makeEffect` gives you an effect rather than a plain
value, because a test may want to control how the id is generated and what time
the clock shows. That is how a repository test can produce the same row twice.

## Next

You now have a table, and a way to write to it and read from it. We have not
yet said what goes in the `passwordHash` column, and the answer is definitely
not the password. [Hashing the
password](/learn/http-auth-api/04-hashing-the-password) answers that question,
writes the register handler, and gives the empty 400 response from [Email and
password](/learn/http-auth-api/02-email-and-password) its body back.
