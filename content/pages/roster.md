Title: Roster
license: https://www.apache.org/licenses/LICENSE-2.0

# Roster

The roster says who is on which body of the Foundation: each PMC with its members, chair and committers, the
officers, and the board. It is one of the [board and people services](/board-and-people-services.html).

- Repository: https://github.com/apache/tooling-roster
- Development: https://roster-dev.apache.org runs the roster's code. BAT on agenda-dev does not ask it yet, and uses
  its own copy of the roster
  ([tooling-roster#30](https://github.com/apache/tooling-roster/issues/30)).
- Production: the roster runs inside BAT at agenda.apache.org. roster.apache.org is planned.

## What it owns

- **The roster record**, in its own database: every body, its members and its history, and the log of each
  change.
- **committee-info.txt and committee-info.yaml**, in svn. It also reads the Incubator's `podlings.xml`, which the
  Incubator keeps.
- **Invitations** to become a committer.

**Before and after it is of record.** Today the files in svn are the record: people still edit committee-info.txt,
and the roster reads them back each day. Only committer changes go through the roster's own API. Once the roster
is of record, it is the only writer of committee-info: the board's decisions reach it through the board records
feed, and its API changes PMC members and a body's details too.

## Its pages

A home page that lists every current body by kind, a page for each body, a page for each person, and admin pages
for the server's status and the data.

## Its API

| Route | For | Who may call |
| --- | --- | --- |
| `/api/roster/record`, `/record/<id>`, `/record/<id>/people`, `/officers`, `/people/<uid>`, `/podlings`, `/bodies` | the record and the bodies as they stand | anyone signed in; BAT core and the directory for most |
| `/api/roster/projects`, `/orgchart` | the list of projects, and the org chart | anyone, without a session |
| `/api/roster/changes?after=` | the change log, from a cursor | the Secretary and admins; BAT core and the directory |
| `/api/roster/record/<id>/pmc`, `/committers`, `/chair`, ... | changes to a body | the Secretary, admins and the PMC's chair, as each route says |
| `/api/roster/record/<id>/invitations` | invitations | the PMC's members and the Secretary |
| `/.well-known/jwks.json` | the roster's public keys | anyone |

## Events

- **Sends** a notice on the `roster` topic for each change it logs. A reader then asks `/api/roster/changes` for
  what is new since its cursor.
- **Reads** the `board-records` topic, and the board records feed from BAT core; and `commit/svn` for changes to
  its files. Without pubsub it catches up every hour.
- **Mails** the PMC's private list when a committer joins or leaves, once it has a mail relay. It mails the board
  when a PMC member is added or dropped only with `roster.board_notices` on: until then Whimsy sends that notice.

## The services it asks

BAT core and the board records feed, and the directory for the accounts it knows. Each url is in its
configuration.

## Roles

Admin is a member of the LDAP group `cn=infrastructure-root` or `cn=tooling`, as the directory answers. Secretary
is whoever holds the Secretary's or the Assistant Secretary's office in the roster's own bodies.

## More

[docs/roster.md](https://github.com/apache/tooling-roster/blob/main/docs/roster.md) describes the record, its
inputs, the API, the change log, the database, the switch to being of record, and how it runs.
