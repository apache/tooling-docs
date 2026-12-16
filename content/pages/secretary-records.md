Title: Secretary records
license: https://www.apache.org/licenses/LICENSE-2.0

# Secretary records

Secretary records replaces Whimsy's Secretary Workbench: the paperwork that arrives at secretary@apache.org, from
the mail to a document filed in svn, the records updated, and the submitter answered. ICLAs are most of that work.
It is one of the [board and people services](/board-and-people-services.html).

- Repository: https://github.com/apache/tooling-secretary-records
- Development: https://secretary-dev.apache.org. Its ICLA form mails its submissions to secretary-dev@apache.org,
  not to the Secretary.
- Production: not yet. secretary.apache.org is planned.

## What is built

- **The online ICLA form**: a person fills in the ICLA, signs it in one of three ways - typed, a signed PDF, or
  PGP - and submits it. The form takes the list of projects from the roster. Each submission is kept, and mailed
  to the Secretary.
- **The queue** of submissions, for the Secretary and the secretarial team.
- **The public names** from iclas.txt, which it reads, for the directory's people file.
- Admin pages for the server's status and the data.

Signatures are not checked yet, and the mail to secretary@ does not reach it yet.

## What it will own

iclas.txt, cclas.txt, grants.txt, members.txt and `documents/` in svn, and the secretary@ intake with its state.
After each meeting of the members, it also keeps the meeting's record.

The [requirements](https://github.com/apache/tooling-secretary-records/blob/main/REQUIREMENTS.md) say what each
part does, and [tooling-secretary-records#49](https://github.com/apache/tooling-secretary-records/issues/49)
tracks the work.

## Its API

| Route | For | Who may call |
| --- | --- | --- |
| `/api/public-names` | the public name of each uid, from iclas.txt | the directory only |
| `/icla`, `/icla/submit` | the ICLA form | anyone |
| `/api/submissions` | the queue | the Secretary and the secretarial team |

## Events

None today. The events it will send and read - "ICLA filed", "name changed", "member status changed", and
"account created" from Infra - are being decided in
[tooling-secretary-records#50](https://github.com/apache/tooling-secretary-records/issues/50).

## Roles

Secretary, Assistant Secretary, secretarial team and admin. Today the first three come from lists in its
configuration. Where they should come from is
[tooling-secretary-records#43](https://github.com/apache/tooling-secretary-records/issues/43).

## More

- [README.md](https://github.com/apache/tooling-secretary-records/blob/main/README.md): what it is
- [REQUIREMENTS.md](https://github.com/apache/tooling-secretary-records/blob/main/REQUIREMENTS.md): what it must do
- [WORKBENCH.md](https://github.com/apache/tooling-secretary-records/blob/main/WORKBENCH.md): the Whimsy
  workbench it replaces
