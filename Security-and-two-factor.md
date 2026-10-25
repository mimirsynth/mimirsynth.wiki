**English** · [Español](Seguridad-y-doble-factor)

# Security and two-factor

The **Security** section of administration: the policy of own accounts. All values apply without a restart.

## Settings
| Setting | Default | What it does |
|---|---|---|
| **Minimum password length** | 12 (8–64) | Applied when creating or changing passwords |
| **Failed attempts before locking** | 5 (3–20) | After that many consecutive errors, the account is temporarily locked |
| **Lockout duration** | 15 min (1–1440) | How long the lock lasts |
| **Require two-factor** | No | "Yes, everyone" forces anyone signing in with a password to enable the second factor |
| **Validity of invitations and recovery links** | 7 days (1–30) | After the period the link stops working |

## Password policy
Besides length, a password is rejected if it:
- is a **common password** (`password`, `contraseña`, `qwerty…`, the application's name…);
- is made of **a single repeated character** or is a **sequence** (`abcdefghijkl`, `987654321098`);
- uses **fewer than 5 distinct characters**;
- **contains your email or your name**.
Passwords are stored with **argon2id**.

## Locking and attempts
- Failed password **and** second-factor attempts count towards the same lock.
- There is also a **request limit** per IP address and per account ("too many attempts" answers), and the sign-in screen **does not reveal which accounts exist**: the error message is always the same and so is the response time.
- An administrator can **unlock** an account early from the user's page ([[Administer users]]).

## Two-factor (TOTP)
Each person can enable it in [[My account]] with an authenticator app; they are given **10 single-use recovery codes**.

**What signing in with two-factor looks like:** password → "Two-step verification" screen (6-digit code from the app, or a recovery code) → in. The permission to send the code lasts 5 minutes. An app code **cannot be reused**.

### Requiring it of everyone
Set **Require two-factor** to "Yes". From then on, anyone signing in **with a password** without it enabled **only sees the screen to enable it** (and the option to sign out) until they do; the API also blocks them. While required, nobody can disable it.
- **It does not affect OIDC sign-ins**: there the second factor your identity provider applies governs.
- Enable your own two-factor first and save your recovery codes **before** requiring it.

### If someone loses it
If they lose their phone and recovery codes, the administrator uses **Remove two-factor** on their page. Their sessions are closed and they can enable it again.

## Sessions
Sessions are a signed cookie. All of an account's sessions are closed when: it changes its password, an administrator disables it, the person accepts a reset link, or they press "Sign out on other devices".
