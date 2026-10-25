**English** · [Español](Auditor%C3%ADa)

# Audit log

The **Audit** section of administration (instance administrator only): the **log of administration and access actions**. It is used to know **who did what and when**.

## The table
It shows the **200 most recent actions**, with three columns:
- **Date.**
- **Action** (filterable): the type of event.
- **Detail**: the action's data (affected user, brain, role, etc.). With text search.
Each column can be sorted and filtered.

## What is recorded
| Family | Actions |
|---|---|
| **Access** | `login`, `login.locked`, `setup` (first start), `password.set`, `password.change`, `password.forgot` |
| **Two-factor** | `2fa.enable`, `2fa.disable`, `2fa.recovery`, `user.mfa_reset` |
| **Users** | `user.create`, `user.status`, `user.role`, `user.link`, `user.logout`, `user.unlock`, `user.delete`, `user.autoprovision` |
| **Brains and members** | `brain.create`, `brain.update`, `brain.delete`, `member.set`, `member.remove` |
| **Tokens** | `token.create`, `token.revoke` |
| **Proposals** | `proposal.submit` (and reviews, in each proposal's detail) |
| **Vocabulary** | `vocab.alias.add`, `vocab.alias.delete`, `vocab.revert`, `vocab.duplicates.ignore`, `ontology.update`, `retype.scan`, `retype.apply`, `retype.revert` |
| **Documents** | `document.upload`, `document.delete`, `document.reindex`, `docsource.create/update/delete/scan`, `docroot.create/delete` |
| **AI providers** | `llm.*`, `embedding.*`, `decider.*` (create, update, delete, default) |
| **Settings** | `settings.set`, `settings.reset`, `settings.secret` (without the secret's value) |
| **System** | `index.sync`, `job.cancel`, `job.retry` |
| **Account** | `account.profile`, `account.avatar`, `account.sessions.revoke` |

## What is **not** recorded
- The **values of secrets** (passwords, API keys, OIDC secret): only that they were changed.
- Reading data (queries, recall).

## Your own activity
Each person sees their recent activity in [[My account]].

## Retention
The log is kept in the database with no automatic purge. It is part of the PostgreSQL backups ([[Upgrade and backups]]).
