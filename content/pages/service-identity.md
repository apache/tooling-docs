Title: How the services trust each other
license: https://www.apache.org/licenses/LICENSE-2.0

# How the services trust each other

When one of the [board and people services](/board-and-people-services.html) asks another, the service that is
called must know who is asking. Each service proves it with a key pair of its own. Nothing is handed out, copied
between hosts or renewed by hand. This is decision D-2 in
[apache/tooling-migration](https://github.com/apache/tooling-migration).

## The keys

- **Each service has an Ed25519 key pair**, made the first time it signs, in its own state directory.
- **It publishes its public keys** at `/.well-known/jwks.json`, as a JWK Set, open to anyone. A key's id is
  `svc:<service>/<thumbprint>`, so the id says whose key it is: `svc:agenda`, `svc:roster`, `svc:directory`.
- **A key lasts 30 days.** A new one is published for two minutes before it signs, and the one it replaced is still
  published for a day, then deleted.

## A call

- **For each call, the caller signs a JWT** for the one service it calls: the caller as issuer, the service called
  as audience, five minutes to live, a random id. It sends it as `Authorization: Bearer <jwt>`.
- **The service called checks it** against the keys the caller publishes, at the url its configuration gives for
  that caller. That url is `https`, so that TLS proves the keys come from the caller's host; plain `http` is accepted
  only to a loopback address, for development and tests. The configuration is the trust: a key published anywhere
  else proves nothing.
- **Each JWT is good once**, and only within its five minutes. The service reads the caller's keys again every hour,
  so a key the caller deleted is trusted no longer.

A JWT that proves nothing - a bad signature, another audience, expired, used already, or a caller whose keys cannot
be read - is answered 401. A service that proves itself, but that the route does not name, is answered 403.

## Which routes let a service in

Only a route that names the services that may call it:

- `require_role(..., callers=(AGENDA, DIRECTORY))`: a person with one of the roles, or one of these services;
- `callable_by(AGENDA, ROSTER)`: anyone signed in, or one of these services;
- `callable_only_by(AGENDA)`: only these services, and nobody signed in.

A route that names no service reads no JWT. Each service's page lists who may call its routes:
[BAT core](/agenda-tool.html), [roster](/roster.html), [directory](/directory-service.html),
[secretary records](/secretary-records.html).

## Callers with no keys

A caller that publishes no keys, such as reporter.apache.org at BAT's `/integration`, gets a system token instead,
as [ATR](/trusted-releases.html) mints its system tokens. That is not built yet: today the proxy in front of
`/integration` authenticates each request
([tooling-agenda#1266](https://github.com/apache/tooling-agenda/issues/1266)).

## More

[service-identity.md](https://github.com/apache/tooling-agenda/blob/main/docs/service-identity.md) in
tooling-agenda describes the checks in full, which service a call is made as where several run in one process, and
what is not done yet. The code is `asfauthz.service_identity`, in the [shared code](/service-shared-code.html).
