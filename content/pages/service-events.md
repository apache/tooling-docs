Title: Events between the services
license: https://www.apache.org/licenses/LICENSE-2.0

# Events between the services

How the [board and people services](/board-and-people-services.html) tell each other that something changed.

## A notice, then a replay

A service that produces something others act on keeps it as a log, and publishes a short notice on a topic of
[pubsub.apache.org](https://pubsub.apache.org/) each time the log moves. The notice does not carry the change. A
reader that hears it asks the producer's replay route for every entry after its own cursor, and keeps the cursor
in its own database.

- A lost notice costs a delay, not a change: the next notice, or the reader's own timer, finds the entry.
- A reader that was stopped catches up from its cursor when it starts.
- Each reader also catches up on a timer, every hour, so it keeps working where it hears no notice at all.

`board-records` and `roster` are secure topics on pubsub.apache.org, and Infra gave the producer's account the right
to publish to them (INFRA-28653). Where a service has no publish url in its configuration, it publishes nothing,
and the readers that run in its own process are woken in process instead. That is how BAT runs today.

## The logs

| Log | Producer | Topic | Notice | Replay route | Read by |
| --- | --- | --- | --- | --- | --- |
| [The board records feed](https://github.com/apache/tooling-agenda/blob/main/docs/board-records-feed.md) | BAT core | `board-records` | the meeting and the sequence | `GET /api/board-records/publications?after=<meeting>/<sequence>`, then `/api/board-records/<meeting>` | the roster |
| The roster's change log | Roster | `roster` | empty: only that the log moved | `GET /api/roster/changes?after=<id>` | the directory |

**The board records feed** holds one record for each meeting, written when the Secretary applies the meeting's
decisions: what the board decided, the reports it received, and whom it appointed. It says what the board decided,
not what a reader should do about it. Its shape is versioned, in
[`schema/board-records-*.json`](https://github.com/apache/tooling-agenda/tree/main/schema).

**The roster's change log** has one entry for each change to a body: a PMC established, ended or renamed, a member
or a committer added or removed, a chair or an office changed. Each entry names the body, the change, the uid, where
the change came from and who made it.

## Topics of others that the services read

| Topic | Sent by | Read by |
| --- | --- | --- |
| `commit/svn` | Infra's svn | BAT core and the roster, for changes to the files they read |
| `ldap` | Infra's LDAP | BAT core and the directory |

## The envelope

An event that carries its data, rather than only a notice, has one envelope, whoever sends it: `id`, `source`,
`type` (`org.apache.<source>.<event>`), `time`, `subject` and `dataschema`, with the data beside them. The names
are the ones [CloudEvents](https://cloudevents.io) uses, so an event becomes a CloudEvent when `specversion` is
added. The envelope and the first schemas are in
[`schema/events/`](https://github.com/apache/tooling-agenda/tree/main/schema/events) of tooling-agenda.

## Planned

None of these is sent yet.

| Event | Sent by | Read by |
| --- | --- | --- |
| ICLA filed | Secretary records | the roster |
| account requested | the roster | Infra |
| account created | Infra | Secretary records, the roster |
| name changed, member status changed | Secretary records | the directory, BAT core |
| person changed | the directory | BAT core, the roster |
| meeting recorded | BAT (the members' meeting) | Secretary records |

The first three are described in
[people-events.md](https://github.com/apache/tooling-agenda/blob/main/docs/people-events.md). Which events
Secretary records and the directory send is being decided in
[tooling-secretary-records#50](https://github.com/apache/tooling-secretary-records/issues/50) and
[tooling-directory#62](https://github.com/apache/tooling-directory/issues/62).
