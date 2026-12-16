Title: Board and people services
license: https://www.apache.org/licenses/LICENSE-2.0

# Board and people services

The Board Agenda Tool (BAT) began as one application that replaced part of
[Whimsy](https://whimsy.apache.org/). It is being split into services, and with them the rest of Whimsy's
board, roster, directory and secretary tools are being replaced. The plan, the decisions and what each Whimsy
feature becomes are in [apache/tooling-migration](https://github.com/apache/tooling-migration).

This page says what each service does and how they fit together. Each service has a page of its own, with its
contract: what it owns, what it answers, the events it sends and reads, and where it runs. The detail of how each
one works stays in its repository's `docs/`, which each page links to.

## The services

| Service | What it does | Owns | Repository |
| --- | --- | --- | --- |
| [BAT core](/agenda-tool.html) | Board agendas, meetings and minutes; the Secretary's work after a meeting; the board records feed | agendas, minutes, the board's decisions and appointments | [tooling-agenda](https://github.com/apache/tooling-agenda) |
| [Roster](/roster.html) | Who is on which body: PMCs, committers, officers, the board | the roster record, committee-info.txt | [tooling-roster](https://github.com/apache/tooling-roster) |
| [Directory](/directory-service.html) | Carries the roster into LDAP, and says who a uid is | the LDAP groups it writes, the audit log of LDAP | [tooling-directory](https://github.com/apache/tooling-directory) |
| [Secretary records](/secretary-records.html) | The Secretary's records: ICLAs, and later CCLAs, grants and members | the online ICLA form and its submissions; later iclas.txt and the other records | [tooling-secretary-records](https://github.com/apache/tooling-secretary-records) |

Each piece of data has one owner. Another service reads it from the owner, over HTTP or through an event, and
does not keep a copy that it writes. Infra keeps accounts, credentials, LDAP itself, id.apache.org, the mail
server and pubsub.apache.org.

## How they talk

```mermaid
flowchart LR
  bat["BAT core"]
  roster["Roster"]
  dir["Directory"]
  sec["Secretary records"]
  ldap[("LDAP")]
  svn[("svn")]

  bat -- "board records feed" --> roster
  roster -- "change log" --> dir
  dir -- "writes groups" --> ldap
  sec -- "public names" --> dir
  bat -- "asks: bodies, people" --> roster
  bat -- "asks: accounts, groups" --> dir
  roster -- "asks: accounts" --> dir
  sec -- "asks: projects" --> roster
  bat -- "agendas, minutes" --> svn
  roster -- "committee-info" --> svn
```

- **Events.** A service that produces a log publishes a short notice on a topic of pubsub.apache.org: BAT core on
  `board-records`, the roster on `roster`. A notice only says that the log moved. The reader then asks the
  producer's replay route for what is new since its own cursor, so a lost notice costs a delay and nothing else.
  Each reader also catches up on a timer. The envelope of an event is the one of
  [tooling-agenda#1029](https://github.com/apache/tooling-agenda/pull/1029). More: [events between the
  services](/service-events.html).
- **Calls.** One service asks another over HTTPS. For each call the caller signs a short-lived JWT with a key pair
  of its own, and the service that is called checks it against the keys the caller publishes at
  `/.well-known/jwks.json`. Each route names the services that may call it. A caller with no keys of its own,
  such as reporter.apache.org, gets a token instead. This is decision D-2 in tooling-migration. More: [how the
  services trust each other](/service-identity.html).
- **Shared code.** The services share their authorization code in the
  [`asfauthz`](https://github.com/apache/tooling-authz) package: the roles, the service tokens and their Quart
  integration. They share their developer files - agent rules, scripts and CI helpers - through
  [tooling-devkit](https://github.com/apache/tooling-devkit). More: [code the services share](/service-shared-code.html).

## Where they run

All services run on one node in each environment (decision D-16): the production node of BAT, and agenda-dev.

| Service | Development | Production |
| --- | --- | --- |
| BAT core | agenda-dev.apache.org | agenda.apache.org |
| Roster | roster-dev.apache.org runs the moved code. BAT on agenda-dev still uses its own copy. | inside BAT; roster.apache.org is planned |
| Directory | dirsvc-dev.apache.org, which BAT on agenda-dev asks | inside BAT; dirsvc.apache.org is planned |
| Secretary records | secretary-dev.apache.org | not yet; secretary.apache.org is planned |

Inside BAT means that BAT runs the service's code in its own process, as it did before the split. A service moves
out when BAT is configured with its url.

The development deployments use test data only. They have their own svn and pubsub servers, and read the
Foundation's LDAP without writing to it.
