**English** · [Español](Identidad-OIDC)

# OIDC identity

The **Identity** section of administration. It lets people sign in with one or several **external identity providers** (PocketID, Keycloak, Authentik, Entra ID, Google…) as well as with their own account. It is **optional**: MimirSynth works without it.

> OIDC sign-in **does not replace** the account system: each person still has their account, and each provider is **linked** to it. By default only people who already have an account or invitation can sign in.

## Providers
The section lists the **sign-in providers**. Each one has its **own** connection, automatic sign-up policy and group roles, and shows **its own button** ("Sign in with …") on the access screen. You can **add**, **edit**, **test the connection** and **delete** them.

1. At your provider, register an **application (OIDC client)**. Each provider card shows its **return URL** (`…/api/auth/callback/<identifier>`; for the one imported from a previous version it is still `…/api/auth/callback`), with a copy button.
2. Press **Add provider** and fill in:
   | Field | What to put |
   |---|---|
   | **Identifier** | Short name used in the URLs (lowercase, numbers, hyphens). **It cannot be changed** afterwards |
   | **Button label** | Text of the sign-in button ("Sign in with *label*") |
   | **OIDC issuer** | Provider base URL; it must publish `/.well-known/openid-configuration` |
   | **Client ID** | The registered application's identifier |
   | **Client secret** | Stored **encrypted** and never shown again. When editing, leave it empty to keep the saved one |
   | **Scopes** | Permissions requested (default `openid profile email`) |
   | **Active** | A disabled provider is not offered on the access screen |
3. **An issuer that does not respond cannot be saved**, so that nobody is locked out by a mistake. **Test connection** reads the provider's discovery document.
4. The **Public URL** (shared setting, below the list) is used to build the return URLs.

**Deleting** a provider unlinks the identities of the people who used it. It is **refused** if someone would be left with no way to sign in (no password and no other provider): give them a password or link another provider first.

> **Upgrading from 0.4 or earlier:** the single provider you had configured (from the interface or from the `MIMIRSYNTH_OIDC_*` variables) is imported **once**, on the first start, as the provider `oidc`, with the **same return URL**: you do not need to change anything at your provider. From then on, manage it only here; the variables are no longer read and you can remove them from `.env`.

## Who can sign in
Someone signs in through a provider if they meet **one** of these conditions, always with an **email verified** by the provider:
1. Their identity is already **linked** to an account.
2. They have an **active or invited** account with **the same email**: it is then linked automatically.
3. Their email is in **Instance administrators**: they are registered as administrator.
4. The provider has **automatic sign-up** enabled and their email is from one of its **allowed domains**.
In any other case they will see "Your account is not registered on this instance". A **disabled** account does not sign in.

### Per-provider settings
| Setting | Default | Notes |
|---|---|---|
| **Accept unverified emails** | No | Some providers do not send `email_verified`. If enabled they are accepted, but anyone who can register someone else's email at the provider could sign in as that person. **Do not enable it unless you fully trust the provider** |
| **Automatic sign-up** | No (invited only) | The account is created without an invitation, only for the allowed domains |
| **Allowed domains** | empty | Domains (comma-separated, e.g. `example.com`) to which automatic sign-up applies. Empty = none |

### Shared settings
| Setting | Default | Notes |
|---|---|---|
| **Instance administrators** | empty | Emails (comma-separated) that are administrators when signing in |
| **Account management** | empty | URL of your provider's page where password and two-factor are managed; it is linked from [[My account]] |

**Automatic sign-up:** the new account is a **user** (not administrator), **with no access to any brain** except what its groups give it. It is **never** applied to unverified emails, even if you enable "Accept unverified emails".

## Groups and roles
If a provider sends each person's **groups** in a field of its identity, you can give roles automatically (each provider has its own rules).

| Setting | Default | What it does |
|---|---|---|
| **Groups claim** | `groups` | Name of the field with the groups (the provider must include it, with the right scope) |
| **Administrators group** | empty | Members of this group are **instance administrators** |
| **Roles by group** | empty | `group=brain:role` rules separated by commas. Roles: `reader`, `contributor`, `curator`, `admin` |

Example for **Roles by group**: `curators=docs:curator, readers=docs:reader`.

How it works:
- Applied **on every sign-in**.
- They **grant** the role if the person does not already have an **equal or higher** one, and **never lower** an existing one. By group, **"owner" is never granted**.
- They are also **revoked**: when someone **leaves a group**, the next time they sign in they lose what that group gave them (the administrator role or the brain role). If the group had **raised** a role (for example from reader to curator), they go back to the previous one.
- What was set **by hand** is **never touched**: roles that already existed before 0.5, roles an administrator sets or changes afterwards in [[Administer users]], and roles the person already had at an equal or higher level.
- Safeguards: the **last active administrator is never revoked**; and **if the provider does not send the groups field** nothing is revoked (a configuration mistake must not leave everyone without access). When the administrator role is revoked, that person's open sessions are closed.
- Rules with a brain that does not exist or an invalid role are ignored.

## Linking several providers to one account
Each person can link and unlink providers in [[My account]] → Security → **Linked identities**. Linking goes through the provider and adds it to the current account; an identity that already belongs to another account is rejected. The last way to sign in cannot be unlinked.

## The local administrator and mixed mode
With a provider active, **accounts with passwords keep working**: they serve as an emergency access if the provider goes down. Keep at least one administrator account with a password (and two-factor).

## Troubleshooting
| Symptom | Likely cause |
|---|---|
| The provider will not save | The issuer does not respond or does not publish the discovery document (use "Test connection") |
| "invalid redirect_uri" at the provider | The registered return URL does not match the one shown on the provider card (scheme, domain, path) |
| "Your account is not registered" | No account/invitation with that email, the email is not verified, or the domain is not allowed |
| Signs in without the expected roles | The provider does not send the groups field, or the claim name does not match |
| Lost a role after leaving a group | Expected: roles granted by a group are revoked when you leave it |
| The first sign-in fails and the next works | The provider took too long to answer the discovery request; retry |
