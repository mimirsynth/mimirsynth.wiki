**English** · [Español](Referencia-de-ajustes)

# Settings reference

All the settings changed under **Administration** (instance administrator only), grouped by section. They apply **without a restart**. If the equivalent environment variable exists (`MIMIRSYNTH_<KEY_IN_UPPERCASE>`), it acts as the **default value**, and "Restore" goes back to it. Secrets (SMTP password, OIDC secret) are stored encrypted and not shown.

This page is generated from the code; see also [[Administration overview]].

## General

Guide: [[Administration overview]]

| Setting | Key | Default | Range or values | Description |
|---|---|---|---|---|
| Default language | `default_language` | `en` | `es` (Español) / `en` (English) | Language of the interface and emails for anyone who has not chosen their own in “My account”. Each person can change it. |

## Account security

Guide: [[Security and two-factor]]

| Setting | Key | Default | Range or values | Description |
|---|---|---|---|---|
| Minimum password length | `password_min_length` | `12` characters | 8–64 characters | Applied when creating or changing passwords. |
| Failed attempts before locking | `login_max_attempts` | `5` | 3–20 | After this many consecutive wrong passwords the account is temporarily locked. |
| Lockout duration | `lockout_minutes` | `15` min | 1–1440 min | How long an account stays locked after too many failed attempts. |
| Require two-factor | `require_2fa` | `no` | `no` (No) / `yes` (Yes, everyone) | Anyone signing in with a password must enable two-factor (authenticator app) before using the application. It does not affect those signing in through the identity provider, which applies its own rules. |
| Validity of invitations and recovery links | `invite_days` | `7` days | 1–30 days | After this period the link stops working and another must be generated. |

## Email (SMTP)

Guide: [[SMTP email]]

| Setting | Key | Default | Range or values | Description |
|---|---|---|---|---|
| SMTP server | `smtp_host` | — | text | Needed to send invitations and recovery links by email. Without it, links are copied from Administration. |
| Port | `smtp_port` | `587` | 1–65535 | Typical: 587 (STARTTLS), 465 (SSL) or 25. |
| Encryption | `smtp_security` | `starttls` | `starttls` (STARTTLS) / `ssl` (SSL/TLS) / `none` (None) | STARTTLS (587), SSL/TLS (465) or none (trusted networks only). |
| User | `smtp_user` | — | text | Empty if the server does not require authentication. |
| Sender | `smtp_from` | — | text | Address shown as the sender, e.g. mimirsynth@example.com. |

## Identity (OIDC)

Guide: [[OIDC identity]]

| Setting | Key | Default | Range or values | Description |
|---|---|---|---|---|
| Public URL | `public_url` | — | URL | Address used to reach the application; it is used to build the sign-in return URL (e.g. https://mimirsynth.example.com). |
| OIDC issuer | `oidc_issuer` | — | URL | Identity provider base URL; it must publish /.well-known/openid-configuration. |
| Client ID | `oidc_client_id` | — | text | Identifier of the application registered at the provider. |
| Scopes | `oidc_scopes` | `openid profile email` | text | Permissions requested from the provider, separated by spaces. |
| Instance administrators | `admin_emails` | — | text | Emails (comma-separated) that are administrators when signing in. |
| Accept unverified emails | `oidc_trust_unverified_email` | `no` | `no` (No (recommended)) / `yes` (Yes) | If the provider does not mark the email as verified (some do not send it), it will only be accepted with “Yes”. More convenient, but anyone who can register someone else's email at the provider could sign in as that person. |
| Automatic sign-up | `oidc_auto_provision` | `no` | `no` (No (invited only)) / `yes` (Yes, for the allowed domains) | With “Yes”, anyone signing in through the provider with a verified email from one of the allowed domains is registered automatically, without an invitation, with the user role and no access to any brain (except what their groups grant). With “No”, only people who already have an account or invitation can sign in. |
| Allowed domains | `oidc_allowed_domains` | — | text | Email domains (comma-separated, e.g. example.com) to which automatic sign-up applies. Empty = none. |
| Groups claim | `oidc_groups_claim` | `groups` | text | Name of the field holding the person's groups in the provider's identity (usually “groups”; the provider must include it with the right scope). |
| Administrators group | `oidc_admin_group` | — | text | Members of this group are instance administrators. It only grants: removing someone from the group does not take the role away; do that under Users. |
| Roles by group | `oidc_group_roles` | — | text | One rule per group, comma-separated, in the format group=brain:role (roles: reader, contributor, curator, admin). On sign-in the role is granted if the person does not already have an equal or higher one; it is never lowered or removed. Example: curators=docs:curator, readers=docs:reader. |
| Account management | `account_url` | — | URL | Page at your provider where password, passkeys and two-factor are managed; it is linked from “My account”. |

## Documents

Guide: [[Folders and limits]]

| Setting | Key | Default | Range or values | Description |
|---|---|---|---|---|
| Maximum file size | `doc_max_mb` | `2048` MB | 1–20480 MB | Larger files are rejected when uploaded or when scanning folders. |
| Size of each upload part | `doc_part_mb` | `64` MB | 1–64 MB | Uploads are sent in parts of this size (maximum 64). |
| Maximum text extracted per document | `doc_text_max_mb` | `100` MB | 1–2048 MB | A document whose text exceeds this size is not indexed. |

## Recall

Guide: [[Recall and ingestion]]

| Setting | Key | Default | Range or values | Description |
|---|---|---|---|---|
| Minimum similarity of a passage | `doc_min_similarity` | `0.66` | 0–1 | Minimum cosine for a document passage to enter the recall. It depends on the embedding model; with nomic-embed-text, 0.66. |
| Document passages per recall | `doc_passages` | `2` | 0–10 | Maximum number of document passages that accompany the facts in each recall. |
| Maximum time of the document search | `doc_search_timeout` | `0.6` s | 0.1–10 s | If it takes longer, the recall answers without documents. |
| Text index synchronisation | `index_sync_minutes` | `10` min | 0–1440 min | How many minutes between copies of the episode text into the index. 0 = disabled. |

## Ingestion and jobs

Guide: [[Recall and ingestion]]

| Setting | Key | Default | Range or values | Description |
|---|---|---|---|---|
| Ingestion retries | `ingest_retries` | `4` | 1–20 | Attempts when the model answers with a rate limit or a transient error. |
| Keep finished jobs | `jobs_keep_days` | `60` days | 1–3650 days | After this period finished, failed and cancelled jobs are deleted. |
| Keep scheduled rescans | `jobs_keep_scheduled_days` | `7` days | 1–365 days | Automatic rescans with no issues are noise (one every few minutes): they are deleted sooner. |

## How they are stored
- A setting is only stored if it **differs** from its default value.
- Changes to a setting are recorded in the [[Audit log]] (`settings.set`, `settings.reset`, `settings.secret`).
- Secrets are encrypted with a key derived from `MIMIRSYNTH_SESSION_SECRET`: if you change that secret you must enter them again.
