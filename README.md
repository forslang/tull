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
- Verifying an email and resetting a password through links sent by email.
  tull makes the links and checks them; your program sends the emails, the way
  it likes.
- Rate limits on the handler's requests: per client, per client and email
  when signing in, and per address for emails sent.
- Users, accounts, sessions, the links sent and the rate limits' counts kept
  by a store behind traits (`UserStore`, `AccountStore`, `SessionStore`,
  `VerificationStore`, `RateLimitStore`), so any database can hold them.
  SQLite comes with it.

- Checking access tokens an identity provider signs (any OpenID Connect
  provider, or issuer publishing a JWKS): ES256, EdDSA and RS256.

- Signing in through any OpenID Connect provider (the authorization code flow
  with PKCE), linking a provider's account to a user by a checked email.

Two-factor codes and passkeys are planned.

## Setting up

```fors
use pkg.tull
use std.sqlite

sqlite.open("app.db")? >> tull.sqlite_store? >> tull.auth -> auth
```

`tull.sqlite_store` makes its tables (`tull_users`, `tull_accounts`,
`tull_sessions`, `tull_verifications`, `tull_rate_limits`) when they aren't there. In tests, `sqlite.memory()` gives a
fresh database each time.

`tull.auth(store)` takes the defaults, and `with` changes them:

| Field | Default | |
| --- | --- | --- |
| `cookie` | `"tull_session"` | the cookie's name |
| `secure_cookie` | `true` | send the cookie over HTTPS only; `false` for plain HTTP in development |
| `session_days` | `30` | how long a session lasts, renewed once half has passed |
| `min_password` | `8` | the shortest password |
| `base` | `"/auth"` | where the handler answers |
| `url` | `""` | the handler's address as browsers see it, for links in emails (see below) |
| `send_verification`, `send_reset` | `none` | functions sending emails (see below) |
| `reset_page` | `"/reset-password"` | your page for choosing a new password |
| `verify_hours`, `reset_minutes` | `24`, `60` | how long the links work |
| `limits` | `tull.Limits()` | the handler's rate limits (see below) |
| `proxies` | `0` | how many proxies of your own are in front of the app, to find the client's address |

## The handler

`tull.handler(auth)` answers, as JSON:

| Request | Answer |
| --- | --- |
| `POST /auth/sign-up` `{"email", "password", "name"?}` | 201 and the session, its cookie set; 409 when the email is taken, 422 when the email or password won't do |
| `POST /auth/sign-in` `{"email", "password"}` | 200 and the session, its cookie set; 401 when they're wrong |
| `POST /auth/sign-out` | 204, ending the session and removing its cookie |
| `GET /auth/session` | 200 and the session, or 401 |
| `POST /auth/send-verification` `{"return_to"?}` | 204, a link to verify the signed-in user's email sent; 401 when not signed in |
| `GET /auth/verify-email?token=…` | the link in the email: the email verified, and a redirect to its `return_to` (or to `error_page?error=invalid_token`) |
| `POST /auth/verify-email` `{"token"}` | 200 and the user; 400 when the link won't do |
| `POST /auth/request-password-reset` `{"email"}` | 202, a reset link sent if the email has a user |
| `POST /auth/reset-password` `{"token", "password"}` | 204, the password set and every session of the user ended; 400 when the link won't do, 422 when the password won't |

A session answers as `{"user": {…}, "expires_at": "…", "token": "…"}`, the token
only after signing up or in, for a client that sends it as a bearer token.
Errors are `application/problem+json`.

With sluss, mount it, and give the services a function making the signed-in
user from a request, so handlers can take one:

```fors
use pkg.sluss
use pkg.tull

struct Me: json.Jsonable { id: string, email: string }

struct Services {
  me: fn(http.Request): Result[Me, http.Response]
}

fn services[S: tull.UserStore + tull.SessionStore](auth: tull.Auth[S]): Services {
  Services(
    me: fn(request) {
      request >> tull.signed_in(auth) >> match {
        Ok(found) { found ?? return Err(sluss.problem(401, "sign in")) }
        Err(_) { return Err(sluss.problem(500, none)) }
      } -> signed
      Ok(Me(id: signed.user.id, email: signed.user.email))
    },
  )
}

fn me(user: Me): Me { user }

sqlite.open("app.db")? >> tull.sqlite_store? >> tull.auth -> auth
sluss.app(services(auth))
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

## Verifying emails and resetting passwords

tull doesn't send email. Give it functions that do, through whatever your
program uses (an HTTP API such as Postmark's or Resend's, SMTP, or a log while
developing). Each one is given an `EmailLink`: the user, the link to put in the
email, and the token in the link.

```fors
fn send_verification(link: tull.EmailLink): Result[none, string] {
  # send link.url to link.user.email; Err with why it couldn't
}

auth with(
  url: "https://app.example.com/auth",
  send_verification: send_verification,
  send_reset: send_reset,
  reset_page: "/reset-password",
) -> auth
```

- **Verifying.** Signing up through the handler sends a link (with sign-up's
  `return_to`), and `POST /auth/send-verification` sends another. The link
  goes to the handler (`{url}/verify-email?token=…`), which marks the email
  verified and redirects to `return_to`. A user whose email is verified can be
  linked to a provider's account with the same email (see below). If sending
  fails, the sign-up still works and the failure is logged.
- **Resetting.** `POST /auth/request-password-reset` sends a link to
  `reset_page` with `?token=…`. That page is yours: it asks for the new password
  and posts it with the token to `/auth/reset-password`. Resetting also
  verifies the email, since the link reached it. It ends every session of the
  user, so whoever knew the old password is signed out. A user who has only
  signed in through providers gets a password this way.

A link works once and lasts `verify_hours` (24) or `reset_minutes` (60). A new
link replaces the one before it, and a link stops working if the user's email
changes. The store keeps only the token's hash.

A reset requested for an email without an account answers the same way, and
nothing is sent. Sending an email takes time, though, so that difference could
show in how long the request takes. Have `send_reset` only queue the email,
sending it on a channel to a task that does the sending, and it returns at once
either way.

Without the handler, `tull.send_verification_email(auth, user, return_to)`,
`tull.verify_email(auth, token)`, `tull.request_password_reset(auth, email)` and
`tull.reset_password(auth, token, password)` do the same. Since the
`EmailLink` carries the token, the email can instead link to a page of your
own that hands the token to these functions or to the JSON routes.

## Rate limits

The handler limits how often it can be asked, and answers 429 past a limit,
with `Retry-After` saying in how many seconds to try again:

| Limit | Default | Counted by |
| --- | --- | --- |
| `requests` | 30 a minute | the client: every POST (sign-up, sign-in, the email routes) |
| `sign_in` | 10 in 10 minutes | the client and the email together |
| `emails` | 3 an hour | the email address: links to verify sent, resets asked for |

Signing in is counted per client and email together. Guessing one account's
password from one address is slow, and someone else guessing can't lock the
account's owner out. Resets are counted whether the email has an account or
not, so a 429 doesn't tell either. Change a limit, or turn it off with
`none`:

```fors
auth with(limits: tull.Limits(sign_in: tull.Limit(max: 5, seconds: 300), requests: none))
```

The client is the address the request came from. Behind proxies of your own
(a load balancer, Traefik, a CDN), that is the nearest proxy's, so say how
many there are: `auth with(proxies: 1)` behind Traefik. The client is then
read from `X-Forwarded-For` (see Fors's `http.client_address`), and an
address a client writes into that header itself isn't taken. Without
`proxies`, every request behind a proxy has the proxy's address, and the
per-client limits count all clients together.

The counts are kept in the store, so they hold across restarts and across
several instances of the app sharing a database. A window starts with the
first request after the previous window ended. Only a hash of each key is
kept, not the addresses or emails themselves. `tull.rate_limit(auth, key,
limit)` limits a flow of your own the same way:

```fors
auth >> tull.rate_limit("export:{user.id}", tull.Limit(max: 5, seconds: 3600))?
```

## Signing in through a provider

Users can sign in through any OpenID Connect provider (Google, Microsoft,
Keycloak, an app of your own built on Better Auth). Register a client with it,
with `{your site}/auth/callback/{id}` as its redirect URI, and give the auth
the provider, discovered when the program starts:

```fors
tull.Provider(
  id: "lexlink",
  issuer: tull.Issuer(url: "https://lexlink.example.com/api/auth"),
  client_id: "my-app",
  client_secret: "CLIENT_SECRET" >> env.get,
  redirect_uri: "https://app.example.com/auth/callback/lexlink",
) >> tull.discover_provider? -> lexlink

auth with(providers: [lexlink], error_page: "/sign-in") -> auth
```

A link to `/auth/sign-in/lexlink?return_to=/dashboard` sends the user to the
provider; it sends them back to `/auth/callback/lexlink`, and the handler signs
them in and sends them on to `/dashboard`. `return_to` is a path on your site;
anything else is `/`. When signing in fails, the handler sends them to the
`error_page` with `?error=` and `provider_failed` (refused, or anything not
right), `email_taken`, `unknown_provider` or `server_error`, and logs why as a
warning.

What it checks:

- the state the provider sends back is this sign-in's, kept in a cookie for
  ten minutes (HttpOnly, SameSite=Lax, sent only to the redirect URI's path,
  so it works behind `sluss.base_path` or a proxy taking a prefix off);
- the code is exchanged with a PKCE verifier (S256) and the client's secret
  (HTTP Basic; a provider without `client_secret` is a public client);
- the ID token is signed by the provider's keys (fetched again once if it
  names a key they lack), from its issuer, for this client, not expired, and
  holds this sign-in's nonce.

Who signed in becomes a user like this:

- the user whose account with this provider (its `sub`) it is;
- else, when the provider says the email is checked (`email_verified`) and a
  user has it whose email is checked too, that user, the provider's account
  linked to them;
- else a new user, their email checked if the provider says so.

A user who has the email but whose own email isn't checked isn't linked: whoever
signed up with a password may not own the email, and linking would let them
keep a way into the account. That is `email_taken`.

The same steps are functions for flows of your own:
`tull.begin_provider_sign_in(auth, id, return_to)` gives the redirect,
`tull.finish_provider_sign_in(auth, id, request)` gives who signed in and where
to send them, and `tull.sign_in_as(auth, id, who)` signs in a
`tull.ProviderUser` however you got one.

## Tokens from an identity provider

An API whose clients sign in somewhere else (an OpenID Connect provider such as
Keycloak, Auth0, Google, or an app of your own built on Better Auth) checks the
access tokens they send against the provider's published keys:

```fors
tull.Issuer(url: "https://id.example.com", audience: "https://api.example.com") -> issuer
issuer >> tull.discover? -> keys

struct Caller: json.Jsonable { sub: string, scope: string? = none }

request >> tull.bearer ?? "" >> tull.verify_token(keys, issuer) -> caller: Result[Caller, tull.TokenError]
```

`tull.discover` reads the provider's discovery document
(`{url}/.well-known/openid-configuration`) and fetches the keys its `jwks_uri`
names; give `jwks_url` to fetch them directly, or build a key set from a JWKS
document with `tull.key_set`.

A provider rotates its keys now and then, so a server keeps them up to date
with `tull.keep_keys`: it fetches them first (an `Err` at once when it can't),
then runs the rest of the program with them, fetching them again once they are
10 minutes old (`cache_minutes`), and when a token names a key they don't have,
at most every 30 seconds (`cooldown_seconds`). A fetch that fails keeps the
keys there were. `tull.verify_with` checks a token with them:

```fors
struct Services { caller: fn(http.Request): Result[Caller, http.Response] }

fn services(keys: tull.KeptKeys): Services {
  Services(caller: fn(request) {
    request >> tull.bearer ?? return Err(sluss.problem(401, "sign in")) -> token
    token >> tull.verify_with(keys) -> checked: Result[Caller, tull.TokenError]
    checked >> results.map_error(fn(e) { sluss.problem(401, e >> tull.describe_token_error) })
  })
}

fn me(caller: Caller): Caller { caller }

tull.keep_keys(issuer, fn(keys) {
  sluss.app(services(keys)) >> sluss.get("/me", me) >> sluss.serve(8080)
})?
```

`tull.verify_token` accepts a token when one of the keys signed it (its `kid`
and algorithm must match; `none` and HS256 are refused), its `iss` is the
issuer's URL, its `aud` holds the audience (when one is given), and it is
within its `exp` and `nbf` (with a minute's leeway for clocks that differ). Its
claims are read as the type wanted where it's used. A `TokenError` says what
was wrong; `tull.describe_token_error` puts it in words for a 401.

`tull.sign_token(claims, keys, kid)` signs claims with a key pair of your own
(ES256 or EdDSA), for an issuer of your own or for tests.

## Other databases

A store is anything implementing the five traits:

```fors
impl tull.UserStore for MyStore {
  fn create_user(store: MyStore, user: tull.User): Result[none, tull.StoreError] { … }
  fn user_by_id(store: MyStore, id: string): Result[tull.User?, tull.StoreError] { … }
  fn user_by_email(store: MyStore, email: string): Result[tull.User?, tull.StoreError] { … }
  fn update_user(store: MyStore, user: tull.User): Result[none, tull.StoreError] { … }
}
```

`AccountStore` also finds an account by its provider and the provider's id for
the user (`account_by_provider`), and changes one (`update_account`, for a new
password). `VerificationStore` keeps the links sent by email:
`take_verification` gives the one with the token's hash and purpose *and
removes it*, so a link works once (in SQL, `delete … returning *`). `RateLimitStore`
counts requests: `count_request(store, key, now, seconds)` counts one at
`now` (Unix seconds) in the key's window, starting a new window if the last
has ended, and gives the count so far and when the window ends. `create_user` and `create_account` give `Err(tull.Taken)` when the email, or
the provider's account, is taken already.

## Using it

In your `fors.project`:

```fors
dependencies: ["tull": Dependency(git: "https://github.com/forslang/tull", version: "0.5.0")],
```

tull needs Fors 0.1.4 or later, for `http.client_address`.

The tests are in `tests/`: `fors test tests` runs them.

## License

Licensed under either of [Apache License, Version 2.0](LICENSE-APACHE) or
[MIT license](LICENSE-MIT), at your option.
