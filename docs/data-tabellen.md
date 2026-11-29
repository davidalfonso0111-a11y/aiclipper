# n8n-datatabellen

Maak deze tabellen aan in n8n (Overview → Data tables). n8n voegt zelf `id`, `createdAt` en `updatedAt` toe.

## ai_clipper_clips
Elke clip en job. De hoofdworkflow werkt rijen bij op `clip_id`. Het dashboard leest deze tabel.

| Kolom | Type | Uitleg |
|---|---|---|
| clip_id | string | Unieke ID van de clip |
| title | string | Titel |
| source_url | string | Link naar de bronvideo |
| clip_url | string | Link naar de gerenderde clip |
| viral_score | number | 0 tot 100 |
| language | string | Taal van de ondertitels |
| brainrot | boolean | Split-screen of niet |
| stage | string | `queued`, `downloading`, `transcribing`, `scoring`, `rendering`, `done`, `failed` |
| progress | number | 0 tot 100 |
| status | string | `awaiting_approval`, `approved`, `posted`, `rejected`, `failed`, `deleted` |
| platform | string | `tiktok`, `instagram`, `youtube` |
| campaign | string | Bv. Whop, Vyro, Clipping.net |
| views | number | Views |
| earnings | number | Inkomsten in USD |
| posted_at | string | Datum van posten |
| error | string | Foutmelding |
| duration_s | number | Lengte van de clip in seconden |
| crop_mode | string | `track` (AI volgt de actie) of `wide` (vervaagde achtergrond) |
| stored_url | string | Publieke link in Supabase Storage |
| likes | number | Likes |
| comments | number | Reacties |
| post_url | string | Link naar de geposte video |
| deleted_at | dateTime | Wanneer verwijderd in de Studio |

## ai_clipper_subtitles
Ondertitelbestanden die Rendi ophaalt via het webhook **Serve Subtitle File**.

| Kolom | Type |
|---|---|
| fileKey | string |
| content | string |

## ai_clipper_account_stats
Eén snapshot per account per dag.

| Kolom | Type |
|---|---|
| snapshot_key | string |
| snapshot_date | string |
| platform | string |
| account | string |
| account_name | string |
| followers | number |
| followers_gained_30d | number |
| views_total | number |
| views_30d | number |
| likes_total | number |
| posts_count | number |
| earnings_30d | number |
| error | string |

## ai_clipper_account_posts
Recente posts per account.

| Kolom | Type |
|---|---|
| post_key | string |
| platform | string |
| account | string |
| title | string |
| url | string |
| thumbnail | string |
| views | number |
| likes | number |
| comments | number |
| published_at | string |

## ai_clipper_audience
Publiek per land, leeftijd en geslacht (alleen YouTube en Instagram, TikTok levert dit niet).

| Kolom | Type |
|---|---|
| audience_key | string |
| platform | string |
| account | string |
| dimension | string (`country`, `age`, `gender`) |
| label | string |
| value | number |
| unit | string |
| snapshot_date | string |

## ai_clipper_social_tokens
Tokens per gekoppeld account. **Gevoelig: deze tabel bevat tokens en hoort nooit in Git.**

| Kolom | Type |
|---|---|
| account_key | string (bv. `instagram:naam`, `tiktok:naam`, `tiktok_app`) |
| platform | string |
| account | string |
| access_token | string |
| refresh_token | string |
| client_key | string |
| client_secret | string |
| token_updated_at | string |
| last_error | string |

## ai_clipper_payouts
Handmatige uitbetalingen.

| Kolom | Type |
|---|---|
| account | string |
| platform | string |
| campaign | string |
| amount | number |
| paid_at | string |
| note | string |
