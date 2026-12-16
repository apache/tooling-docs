Title: Board Agenda Tool
license: https://www.apache.org/licenses/LICENSE-2.0

# Board Agenda Tool

The Board Agenda Tool (BAT) prepares the board's agendas, runs its meetings, keeps the minutes, and carries out
what the board decided. It runs at https://agenda.apache.org. It is one of the
[board and people services](/board-and-people-services.html), and this page is about BAT core: the part that stays
BAT once the roster and the directory run apart.

- Repository: https://github.com/apache/tooling-agenda
- Development: https://agenda-dev.apache.org, on test data

## What it owns

- **Agendas and minutes**, in svn: each meeting's `board_agenda_*.txt`, the minutes `board_minutes_*.txt`, and
  `calendar.txt`. When the Secretary publishes minutes, BAT also writes the minutes pages of the website.
- **The board's decisions and appointments**: one record for each meeting, written when the Secretary applies
  the meeting's decisions. This is the board records feed.
- **Its own database**: the comments, flags and notes on an agenda, the minutes in progress, the Secretary's
  actions after a meeting, reminders, and the reporting schedule.
- **Section 2 of committee-info.txt** ("Next month"): BAT reads and writes it in the file today, and keeps it in
  its own tables once it leaves the file.

## Its pages

The agenda of each meeting and its draft, the meetings and their minutes, the calendar, the reporting schedules
and reports, the Secretary's page of actions after a meeting, and admin pages for the data, performance, the log
and the server's status. BAT also shows the committees, offices, users and the directory, from the roster and the
directory.

## Its API

| Route | For | Who may call |
| --- | --- | --- |
| `/api/board-records/publications`, `/api/board-records/<meeting>` | the board records feed: the publications since a cursor, and one meeting's record | the roster and BAT core |
| `/api/board-records/decisions`, `/api/board-records/appointments` | the board's decisions and appointments | the Secretary and the directors; the roster and BAT core |
| `/integration/reporter/...` | reporter.apache.org posts reports and reads the calendar, the agendas and earlier comments | reporter.apache.org, through the proxy in front of BAT |
| `/.well-known/jwks.json` | BAT core's public keys, to check its JWTs | anyone |

`/integration` checks no credential of its own today: the proxy in front of it authenticates each request. A
system token for reporter.apache.org replaces that before a service runs outside BAT in production
([tooling-agenda#1266](https://github.com/apache/tooling-agenda/issues/1266)).

## Events

- **Sends** a notice on the `board-records` topic for each publication of the feed, once BAT is configured with
  pubsub.apache.org's publish url. Until then the readers inside BAT are woken in process.
- **Reads** `commit/svn` for changes to the files it reads, and `ldap`.

## The services it asks

BAT asks the roster, the directory and secretary records through a client for each. A client asks the service
over HTTP when BAT is configured with the service's url (`roster.url`, `directory.url`,
`secretary_records.url`), and runs the service's code in BAT's own process when it is not. In production, the
roster and the directory still run inside BAT.

## Roles

BAT checks the roles of the shared `asfauthz` vocabulary: member, PMC member and chair, officer, director, board
chair, President, Secretary and admin. It reads who holds each from the roster.

## More

The repository's [`docs/`](https://github.com/apache/tooling-agenda/tree/main/docs) has the detail, among them:

- [board-records-feed.md](https://github.com/apache/tooling-agenda/blob/main/docs/board-records-feed.md): the
  board records feed
- [service-identity.md](https://github.com/apache/tooling-agenda/blob/main/docs/service-identity.md): the
  services' JWTs and who may call each route
- [integration-authentication.md](https://github.com/apache/tooling-agenda/blob/main/docs/integration-authentication.md):
  how `/integration` is authenticated
- [minutes-pages.md](https://github.com/apache/tooling-agenda/blob/main/docs/minutes-pages.md): how the minutes
  are published
- [people-records.md](https://github.com/apache/tooling-agenda/blob/main/docs/people-records.md): which service
  owns which records of people
