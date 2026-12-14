# tull

Authentication for Fors programs. *Tull* is Swedish for customs: the post at
the border that checks who you are before letting you through.

- Sign-up and sign-in with an email and a password (stored as an Argon2id
  hash).
- Sessions: a random token in an HttpOnly cookie, or sent as a bearer token.
  Only the token's SHA-256 hash is stored, so a leaked database can't be used
  to sign in. A session lasts 30 days and is renewed while it's used.
- Signing out, on one device or everywhere.
- An HTTP handler answering sign-up, sign-in, sign-out and the current
  session as JSON.
- Users, accounts and sessions kept by a store behind traits (`UserStore`,
  `AccountStore`, `SessionStore`), so any database can hold them. SQLite comes
  with it.

Sign-in with other providers (OAuth and OpenID Connect), email verification,
password reset, two-factor codes and passkeys are planned.

## Setting up

```fors
use pkg.tull
use std.sqlite

sqlite.open("app.db")? >> tull.sqlite_store? >> tull.auth -> auth
```

`tull.sqlite_store` makes its tables (`tull_users`, `tull_accounts`,
`tull_sessions`) when they aren't there. In tests, `sqlite.memory()` gives a
fresh database each time.

`tull.auth(store)` takes the defaults, and `with` changes them:

| Field | Default | |
| --- | --- | --- |
| `cookie` | `"tull_session"` | the cookie's name |
| `secure_cookie` | `true` | send the cookie over HTTPS only; `false` for plain HTTP in development |
| `session_days` | `30` | how long a session lasts, renewed once half has passed |
| `min_password` | `8` | the shortest password |
| `base` | `"/auth"` | where the handler answers |

## The handler

`tull.handler(auth)` answers, as JSON:

| Request | Answer |
| --- | --- |
| `POST /auth/sign-up` `{"email", "password", "name"?}` | 201 and the session, its cookie set; 409 when the email is taken, 422 when the email or password won't do |
| `POST /auth/sign-in` `{"email", "password"}` | 200 and the session, its cookie set; 401 when they're wrong |
| `POST /auth/sign-out` | 204, ending the session and removing its cookie |
| `GET /auth/session` | 200 and the session, or 401 |

A session answers as `{"user": {…}, "expires_at": "…", "token": "…"}`, the token
only after signing up or in, for a client that sends it as a bearer token.
Errors are `application/problem+json`.

With sluss, mount it and let handlers take the signed-in user:

```fors
use pkg.sluss
use pkg.tull

struct Me: json.Jsonable { id: string, email: string }

impl sluss.FromRequest for Me {
  fn from_request(request: http.Request): Result[Me, http.Response] {
    request >> tull.signed_in(auth) >> match {
      Ok(found) { found ?? return Err(sluss.problem(401, "sign in")) }
      Err(_) { return Err(sluss.problem(500, none)) }
    } -> signed
    Ok(Me(id: signed.user.id, email: signed.user.email))
  }
}

fn me(user: Me): Me { user }

sluss.app(services)
  >> sluss.mount("/auth/*rest", tull.handler(auth))
  >> sluss.get("/me", me)
  >> sluss.serve(8080)
```

With plain `std.http`: `router >> http.route("/auth/*rest", tull.handler(auth))`.

## Without the handler

The same steps are functions, for forms and flows of a program's own:
`tull.sign_up(auth, email, password, name)` and `tull.sign_in(auth, email,
password)` give a `SignedIn` (the user, the token and the session) or an
`AuthError`; `response >> tull.with_session(auth, signed)` sets the cookie and
`tull.without_session` removes it; `request >> tull.signed_in(auth)` reads the
session a request carries; `tull.sign_out(auth, token)` and
`tull.sign_out_everywhere(auth, user_id)` end sessions. `tull.describe` puts an
error in words.

An unknown email and a wrong password give the same error and take as long, so
nobody can find out which emails have accounts.

## Other databases

A store is anything implementing the three traits:

```fors
impl tull.UserStore for MyStore {
  fn create_user(store: MyStore, user: tull.User): Result[none, tull.StoreError] { … }
  fn user_by_id(store: MyStore, id: string): Result[tull.User?, tull.StoreError] { … }
  fn user_by_email(store: MyStore, email: string): Result[tull.User?, tull.StoreError] { … }
}
```

`create_user` and `create_account` give `Err(tull.Taken)` when the email, or
the provider's account, is taken already.

## Using it

In your `fors.project`:

```fors
dependencies: ["tull": Dependency(git: "https://github.com/forslang/tull", version: "0.1.0")],
```

The tests are in `tests/`: `fors test tests` runs them.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.
