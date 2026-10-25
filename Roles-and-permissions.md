**English** · [Español](Roles-y-permisos)

# Roles and permissions

There are two levels: the **role within each brain** and the **instance role**.

## Role in a brain
Each role includes everything from the previous one.

| Role | Can |
|---|---|
| **Reader** | See the whole brain: [[Overview]], [[Journal]], [[Facts]], [[Graph]], [[Cypher query]], [[Knowledge]] (search and open documents), [[Ask]] and [[Vocabulary]] (read-only). Create reader API tokens. |
| **Contributor** | Also **propose** memory ([[Proposals]]; it goes into quarantine) and **upload documents**. Sees their own proposals. |
| **Curator** | Also **approve or reject** proposals (their own are approved on submission), **edit, invalidate, reactivate and delete facts**, undo vocabulary operations and reindex the episode text. |
| **Administrator** | Also manage the **vocabulary** (aliases, entity types, ontology, duplicates, type corrector), the **document sources** (folders and wikis), the brain's **members** and tokens, and rename the brain. |
| **Owner** | Also **delete the brain**. |
| **Denied** | No access. It prevails over any other role. |

## Instance role
**Instance administration** is independent of brains. Whoever has it:
- creates brains and is an **implicit owner of all of them**;
- manages **users**, account security, email, OIDC, AI providers, authorised folders and limits, and sees the audit log (see [[Administration overview]]).

A person without that role only sees "Brain access" under Administration, and only for the brains they administer.

## API tokens
A token belongs to a user and to **a single brain**, and can never have more role than whoever created it. The maximum is **curator**: no token administers the instance. A token stops working if its account is disabled or deleted. See [[Connect agents]].

## Protection rules
- You cannot disable or delete yourself, or remove your own administrator role.
- The **last active administrator** cannot be deleted or demoted.
- Roles granted by the identity provider (groups) are only *granted*; they never lower or remove, and never give "owner". See [[OIDC identity]].
