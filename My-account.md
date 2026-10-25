**English** · [Español](Mi-cuenta)

# My account

Your profile, your security, your API tokens and your activity. It is under your avatar in the side bar. The sections are in the list on the left (on mobile, on top).

## Profile
- **Avatar:** upload an image (PNG, JPEG or WebP, up to **1 MB**) or **Remove** it to go back to the identity provider's one or to your initials.
- **Display name:** how you appear in the application. If left empty, the identity provider's name is used.
- **Language:** the interface language (English or Spanish); it is saved to your account and applies on any device.
- **Account:** your email, your instance role (administrator or user), when the account was created, your last sign-in and the **brains** you can access with your role in each.

## Security
### Password
- If you already have one, **change it** (it asks for the current one). The new one must meet the minimum length (12 characters by default) and not be a common password, a sequence or contain your name or email.
- If so far you only signed in through your identity provider (OIDC), you can **set a password** to also sign in directly, in case the provider is unavailable.
- Changing it **signs you out on all other devices**.

### Linked identities
The external providers (OIDC) you can sign in with. **Link** another one to have more than one way in, or **unlink** one you no longer use. Linking goes through the provider and is added to this account; an identity that already belongs to another account is rejected, and you cannot unlink your only way to sign in (set a password first). See [[OIDC identity]].

### Two-step verification (two-factor)
It adds to the password a 6-digit code from an **authenticator app** (Aegis, 2FAS, Google Authenticator, Bitwarden…). It is only available if you have your own password.

**Enabling:**
1. Press **Enable two-factor** and confirm your password.
2. **Scan the QR code** with the app (or type the key by hand if you cannot scan).
3. Enter the 6-digit code the app shows and press **Activate**.
4. **10 recovery codes** are shown. **Save them** (password manager or paper): each one works once if you lose your phone and **they are not shown again**.

**Afterwards:** when signing in with a password, the app's code (or a recovery code) is asked for as well. App codes cannot be reused.

**Managing:** *Generate new codes* (the old ones stop working) or *Disable* (they ask for the password and a code). If the administrator **requires** two-factor, it cannot be disabled. If you lose your phone **and** the codes, an administrator can remove it for you ([[Administer users]]).

> Two-factor protects **password** access. If you sign in through your identity provider (OIDC), the verification rules are applied by that provider.

### Sessions
**Sign out on other devices** (this session stays open) if you think someone else has it open, and **Sign out**. There is also a link to your account management at the identity provider, if the administrator configured it.

## API tokens
Tokens let **plugins and agents** access a brain without using your password.
- Choose the **brain**, a **name** (for example "Claude Code laptop") and a **role**.
- Each token is valid for **a single brain** and **never has more role than you** (maximum *curator*; none administers the instance).
- The token (`mst_…`) **is shown only once** when created. Copy it at that moment.
- You will see your tokens with their prefix and last-use date; **Revoke** the ones you no longer use.
Usage in [[Connect agents]].

## Recent activity
Your history of actions (sign-ins, proposals, fact and vocabulary changes, tokens…) with the date and a readable summary. It can be sorted and searched.
