**English** · [Español](Identidad-OIDC)

# OIDC identity

The **Identity (OIDC)** section of administration. It lets people sign in with an **external identity provider** (PocketID, Keycloak, Authentik, Entra ID, Google…) as well as with their own account. It is **optional**: MimirSynth works without it.

> OIDC sign-in **does not replace** the account system: each person still has their account, and the provider is **linked** to it. By default only people who already have an account or invitation can sign in.

## Basic setup
1. At your provider, register an **application (OIDC client)**. The screen shows the **return URL** (`…/api/auth/callback`) you must register, with a copy button.
2. Fill in the fields:
   | Field | What to put |
   |---|---|
   | **Public URL** | The address used to reach MimirSynth (`https://mimirsynth.example.com`). Used to build the return URL |
   | **OIDC issuer** | Provider base URL; it must publish `/.well-known/openid-configuration` |
   | **Client ID** | The registered application's identifier |
   | **Client secret** | Stored **encrypted** and not shown again |
   | **Scopes** | Permissions requested (default `openid profile email`) |
3. Press **Test connection**: it reads the provider's discovery document. **An issuer that does not respond cannot be saved**, so that nobody is locked out by a mistake.
4. Save. The client is recreated without a restart and the "Sign in with your identity provider" button appears on the access screen.

## Who can sign in
Someone signs in through OIDC if they meet **one** of these conditions, always with an **email verified** by the provider:
1. Their identity is already **linked** to an account.
2. They have an **active or invited** account with **the same email**: it is then linked automatically.
3. Their email is in **Instance administrators**: they are registered as administrator.
4. **Automatic sign-up** is enabled and their email is from an **allowed domain**.
In any other case they will see "Your account is not registered on this instance". A **disabled** account does not sign in.

### Access settings
| Setting | Default | Notes |
|---|---|---|
| **Instance administrators** | empty | Emails (comma-separated) that are administrators when signing in |
| **Accept unverified emails** | No | Some providers do not send `email_verified`. With "Yes" they are accepted, but anyone who can register someone else's email at the provider could sign in as that person. **Do not enable it unless you fully trust your provider** |
| **Automatic sign-up** | No (invited only) | "Yes, for the allowed domains": the account is created without an invitation |
| **Allowed domains** | empty | Domains (comma-separated, e.g. `example.com`) to which automatic sign-up applies. Empty = none |
| **Account management** | empty | URL of your provider's page where password and two-factor are managed; it is linked from [[My account]] |

**Automatic sign-up:** the new account is a **user** (not administrator), **with no access to any brain** except what its groups give it. It is **never** applied to unverified emails, even if you enable "Accept unverified emails".

## Groups and roles
If your provider sends each person's **groups** in a field of its identity, you can give them roles automatically.

| Setting | Default | What it does |
|---|---|---|
| **Groups claim** | `groups` | Name of the field with the groups (the provider must include it, with the right scope) |
| **Administrators group** | empty | Members of this group are **instance administrators** |
| **Roles by group** | empty | `group=brain:role` rules separated by commas. Roles: `reader`, `contributor`, `curator`, `admin` |

Example for **Roles by group**: `curators=docs:curator, readers=docs:reader`.

How it works:
- Applied **on every sign-in**.
- They only **grant**: the role is given if the person does not already have an **equal or higher** one; they **never lower or remove** (removing someone from a group does not take their access away: do it in [[Administer users]]).
- By group, **"owner" is never granted**.
- Rules with a brain that does not exist or an invalid role are ignored.

## The local administrator and mixed mode
With OIDC active, **accounts with passwords keep working**: they serve as an emergency access if the provider goes down. Keep at least one administrator account with a password (and two-factor).

## Troubleshooting
| Symptom | Likely cause |
|---|---|
| The configuration will not save | The issuer does not respond or does not publish the discovery document (use "Test connection") |
| "invalid redirect_uri" at the provider | The registered return URL does not match the one shown (scheme, domain, path) |
| "Your account is not registered" | No account/invitation with that email, the email is not verified, or the domain is not allowed |
| Signs in without the expected roles | The provider does not send the groups field, or the claim name does not match |
