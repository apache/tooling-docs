Title: Code the services share
license: https://www.apache.org/licenses/LICENSE-2.0

# Code the services share

The [board and people services](/board-and-people-services.html) share two things: a library they run, and the
files they are developed with.

## asfauthz

[apache/tooling-authz](https://github.com/apache/tooling-authz), the Python package `asfauthz`: the authorization
code that every service runs.

- **The roles**: who holds which role, asked by uid, and the vocabulary every service checks.
- **The service tokens**: the key pairs, the JWTs and the checks of [how the services trust each
  other](/service-identity.html).
- **The Quart integration**: the checks on a route (`require_role`, `callable_by`, `callable_only_by`), the
  `/.well-known/jwks.json` route, the client one service asks another with, the session, and the security headers.
- **The check of a service's url**: an origin only, and plain `http` only to a loopback address.

Sign-in, OAuth and MFA are not in it: they stay with
[asfquart](https://github.com/apache/infrastructure-asfquart) and Infra.

It is not published to PyPI. Each service installs it as a uv git dependency, pinned to one commit, so a change to
it reaches a service when the service moves its pin.

## tooling-devkit

[apache/tooling-devkit](https://github.com/apache/tooling-devkit) holds the developer files the services share:
the rules for AI coding agents (`AGENTS.shared.md`), the guard that holds them, the commands, the scripts that run
everything in a container, and the CI helpers: the quality ratchet, the behaviour snapshot and the fast test stage.

- **Each service takes a copy** of these files at a commit of the kit, named in its `devkit.lock`
  (`scripts/devkit-sync.sh`).
- **CI fails on drift**: a copy that differs from the kit fails the service's check, so a fix is made in the kit
  and reaches every service.
- **What differs on purpose** goes in the service's `devkit.conf`, or in a file of its own.

The kit is for the repositories of the migration from Whimsy and the monolithic BAT: tooling-agenda, tooling-roster,
tooling-directory, tooling-secretary-records and tooling-authz. It is not for Apache Tooling repositories in
general. This is decision D-18 in [apache/tooling-migration](https://github.com/apache/tooling-migration).
