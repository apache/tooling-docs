Title: Directory service
license: https://www.apache.org/licenses/LICENSE-2.0

# Directory service

The directory carries the roster into LDAP, keeps an audit log of every change to the groups it writes, and says
who a uid is. It is one of the [board and people services](/board-and-people-services.html). It is not the
Apache Directory project.

- Repository: https://github.com/apache/tooling-directory
- Development: https://dirsvc-dev.apache.org, which BAT on agenda-dev asks. It reads the Foundation's LDAP and,
  on a development instance, writes nothing to it.
- Production: the directory runs inside BAT at agenda.apache.org. dirsvc.apache.org is planned.

LDAP itself, accounts and credentials stay with Infra. LDAP is a projection: the roster decides who is in a
group, and the directory writes it there.

## What it owns

- **The LDAP groups it writes**: each PMC's project group, `cn=pmc-chairs` and `cn=board`. It carries each change
  of the roster into them, in the order the roster made them.
- **The audit log of LDAP**: every change to these groups, by the directory or by anybody else. A change made round
  the roster is marked unexpected, and the Secretary settles it: undone, or kept.
- **Corrected creation dates** for the accounts that LDAP dates 2009-05-19.
- **Its own database** for its place in the roster's change log, the audit log and the comparison with Whimsy.

## What it does besides

- **The daily comparison** of the groups with the roster, and **checks within LDAP**, such as banned accounts
  that are still in a group. It reports these, and changes nothing.
- **The public files**: the five `public_ldap_*.json` files Whimsy publishes, in the same shapes. Anybody may
  read them. Before they replace Whimsy's, each file is compared with Whimsy's copy for two weeks.
- **A committer search and a page for each person.**

## Its API

| Route | For | Who may call |
| --- | --- | --- |
| `/api/directory/people` | every account: uid, name and addresses | the Secretary and admins; BAT core and the roster |
| `/api/directory/people/<uid>` | one account | anyone signed in; BAT core and the roster |
| `/api/directory/search`, `/people/<uid>/groups` | the committer search, and the groups of an account | anyone signed in |
| `/api/directory/projects/<cn>/members` | the members of a project group | the Secretary and admins; BAT core |
| `/api/directory/groups/<cn>/members` | the members of a service group | BAT core and the roster only |
| `/api/directory/accounts-created` | the accounts LDAP made in a period | the Secretary and admins; BAT core |
| `/api/directory/audit`, `/audit/<id>/undo`, `/audit/<id>/keep` | the audit log, and settling a change | the Secretary and admins |
| `/api/directory/comparison`, `/consistency` | the daily comparison, and the checks within LDAP | the Secretary and admins |
| `/api/directory/status` | where it is in the roster's change log, and its last comparison | admins; BAT core |
| `/public/public_ldap_*.json` | the public files | anyone |
| `/.well-known/jwks.json` | the directory's public keys | anyone |

## Events

- **Reads** the `roster` topic, and then the roster's change log from its cursor. It also catches up every hour.
- **Reads** the `ldap` topic, to keep its knowledge of the accounts current and to log changes to its groups.
- A "person changed" event for the other services is planned
  ([tooling-directory#69](https://github.com/apache/tooling-directory/issues/69)).

## The services it asks

The roster for its change log, record, bodies and podlings; BAT core; and secretary records for the public names
of the people file.

## Roles

Admin is a member of `cn=infrastructure-root` or `cn=tooling`. Secretary is whoever holds the Secretary's or the
Assistant Secretary's office among the roster's current bodies.

## More

[docs/directory.md](https://github.com/apache/tooling-directory/blob/main/docs/directory.md) describes each of
these in detail, and what is not yet as it should be. What the directory still needs is tracked in
[tooling-directory#61](https://github.com/apache/tooling-directory/issues/61).
