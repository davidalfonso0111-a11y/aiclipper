<p align="center"><img src="brand/dalfon-logo.png" alt="Dalfon Digital Technologies" width="320"></p>

# Dalfon AI Clipper

Een AI clipper die lange video's (podcasts, streams, interviews) automatisch omzet in virale 9:16 clips voor TikTok, Instagram Reels en YouTube Shorts. Je stuurt een link naar je Telegram-bot en krijgt de beste clips terug, met ondertitels, soundeffects en een viral score. Alles draait op **n8n Cloud** met gratis tools.

Daarnaast hoort er een dashboard bij, **Dalfon Clipper**, waarin je je clips, jobs, volgers, views, engagement, publiek en inkomsten ziet.

## Hoe het werkt

1. Je stuurt je bot: `start <link> <taal> [brainrot]`
2. YouTube-links worden gedownload via Apify. Andere links (Dropbox, Google Drive, directe mp4) worden direct gebruikt.
3. Rendi (cloud-FFmpeg) haalt de audio uit de video.
4. Groq Whisper maakt een transcriptie met tijdcodes per woord.
5. Gemini zoekt de virale momenten en geeft elk een viral score van 0 tot 100. Alleen clips met **70 of hoger** gaan door.
6. Freesound levert rechtenvrije (CC0) soundeffects.
7. Per clip haalt Rendi een paar beeldjes uit de video. Een AI (OpenAI gpt-4.1-mini) kijkt waar de actie zit, zodat de 9:16 crop de actie volgt. Lukt dat niet, dan wordt het hele beeld getoond met een vervaagde achtergrond.
8. Ondertitels (indien gewenst vertaald), 9:16 of brainrot split-screen, renderen via Rendi.
9. De clip komt in Telegram, met titel, caption, hashtags en een tip voor een trending sound. De status verschijnt ook in het dashboard.

Er wordt geen auteursrechtelijk beschermde muziek ingemixt. Je krijgt per clip alleen een tip welke trending sound past, die voeg je zelf toe in de app.

## Gebruik

Stuur in Telegram:

```
start <link> <taal> [brainrot]
```

Voorbeelden:

```
start https://youtu.be/abc123
start https://www.dropbox.com/s/xyz/podcast.mp4 nl
start https://youtu.be/abc123 en brainrot 3
start https://youtu.be/abc123 nl score=80
```

| Onderdeel | Betekenis |
|---|---|
| `<link>` | YouTube, Dropbox, Google Drive of een directe videolink |
| `<taal>` | Taal van de ondertitels: `nl`, `en`, `de`, `fr`, `es`, `it`, `pt`, `tr`, `ar`, `pl`, ... of `taal=Swahili`. Zonder taal blijft de originele taal. |
| `brainrot` | Split-screen: je clip boven, een brainrot-video (bv. Subway Surfers) onder. Werkt pas als `brainrotVideoUrl` is ingesteld. |
| getal (bv. `3`) | Maximaal aantal clips (1 tot 10, standaard 5) |
| `score=80` | Andere minimale viral score (standaard 70) |
| `lengte=20-40` | Lengte van de clips in seconden (`lengte=MIN-MAX` of `lengte=MAX`, ook `20-40s`). Maximaal 58 seconden vanwege de gratis Rendi-limiet. |

Alleen chat-ID's in `allowedChatIds` (in **Clipper Settings**, komma-gescheiden) mogen de bot gebruiken. Berichten van anderen worden genegeerd.

Stuur je `start` zonder link, dan antwoordt de bot met uitleg en je chat-ID.

## Wat staat er in deze repo

| Map / bestand | Inhoud |
|---|---|
| `workflows/01-ai-clipper-telegram.json` | Hoofdworkflow: Telegram-bot, transcriptie, AI-selectie, renderen, ondertitel-webhook |
| `workflows/02-rendi-ffmpeg-uitvoeren.json` | Hulp-workflow: voert een FFmpeg-commando uit op Rendi en wacht op het resultaat |
| `workflows/03-dashboard-api.json` | JSON-endpoint met alle clips (`GET /webhook/clipper-dashboard?key=...`) |
| `workflows/04-account-statistieken.json` | Leest elke 6 uur (alleen lezen) je YouTube-, Instagram- en TikTok-cijfers uit |
| `workflows/05-tiktok-koppelen.json` | Koppelt een TikTok-account via `/webhook/tiktok-login` |
| `workflows/06-studio-acties.json` | Acties vanuit de Studio: clip posten (goedkeuren en naar Telegram), verwijderen of terugzetten |
| `workflows/07-video-opslag-supabase.json` | Zet elke klare clip elke 2 minuten in Supabase Storage (bucket `clips`) en ruimt 's nachts verwijderde clips op na 7 dagen |
| `workflows/08-studio-api-login.json` | Studio API met Supabase-login: clips ophalen, posten, verwijderen en terugzetten |
| `dashboard/index.html` | Broncode van het Dalfon Clipper dashboard |
| `studio/index.html` | Clipper Studio: alle clips afspelen, posten of verwijderen, met inloggen via e-mail en wachtwoord |
| `brand/` | Dalfon-logo en -icoon |
| `docs/data-tabellen.md` | De n8n-datatabellen en hun kolommen |

## Installatie

### 1. Accounts en sleutels die je nodig hebt

Alle sleutels zet je **alleen in n8n** (Credentials), nooit in deze repo.

| Dienst | Waarvoor | Waar haal je de sleutel | In n8n als |
|---|---|---|---|
| **Telegram** | De bot waar je links naartoe stuurt | Praat met [@BotFather](https://t.me/BotFather), `/newbot`, kopieer de token | Credential "Telegram API" |
| **Rendi** | FFmpeg in de cloud (audio eruit halen, clips renderen). Gratis: 50 GB per maand. | [rendi.dev](https://rendi.dev) → Dashboard → API key | Custom Auth credential "Rendi API" met header `X-API-KEY` |
| **Groq** | Whisper-transcriptie (gratis, audio tot 25 MB) | [console.groq.com/keys](https://console.groq.com/keys) | Credential "Groq API" |
| **Google Gemini** | Virale momenten kiezen, scoren en vertalen | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | Credential "Google Gemini (PaLM) API" |
| **Freesound** | Rechtenvrije CC0 soundeffects | [freesound.org/apiv2/apply](https://freesound.org/apiv2/apply) | Custom Auth credential met query-parameter `token` |
| **OpenAI** | Beeldanalyse om de actie te volgen bij het croppen | Credential "OpenAI" (of de n8n AI-credits) |
| **Supabase** | Opslag van de clipvideo's en inloggen in de Studio | Credential "Supabase API" met de **service_role/secret key** (alleen in n8n). De publieke anon/publishable key staat in de Studio-pagina. |
| **Apify** (optioneel) | YouTube-video's downloaden | [console.apify.com](https://console.apify.com) → Settings → API & Integrations | Custom Auth credential met header `Authorization: Bearer <token>` |

Voor de account-statistieken (optioneel):

| Dienst | Waarvoor | In n8n als |
|---|---|---|
| **Google / YouTube** | Kanaal, views, doelgroep en geschatte inkomsten (alleen lezen) | Google OAuth2 credential met scopes `youtube.readonly`, `yt-analytics.readonly`, `yt-analytics-monetary.readonly` |
| **Instagram** | Volgers, posts, views, doelgroep | Instagram-login access token, als rij in tabel `ai_clipper_social_tokens` |
| **TikTok** | Volgers en video's (Display API) | App-sleutels in rij `account_key = tiktok_app` van `ai_clipper_social_tokens`, daarna koppelen via `/webhook/tiktok-login` |

De socials worden **alleen gelezen**. Er wordt niets automatisch gepost.

### 2. Datatabellen aanmaken

Maak in n8n (Overview → Data tables) de tabellen aan die in [`docs/data-tabellen.md`](docs/data-tabellen.md) staan.

### 3. Workflows importeren

1. Open n8n → **Create workflow** → menu (⋯) → **Import from File**, en kies een bestand uit `workflows/`.
2. Importeer eerst `02-rendi-ffmpeg-uitvoeren.json`, dan `01-ai-clipper-telegram.json`, daarna de rest.
3. Koppel in elke node met een waarschuwing de juiste credential (zie de tabel hierboven).
4. Na het importeren krijgen workflows en datatabellen **nieuwe ID's**. Kies daarom opnieuw:
   - in de nodes **Extract Audio With Rendi** en **Render Clip With Rendi** de workflow "AI Clipper – Rendi FFmpeg uitvoeren";
   - in alle Data table-nodes de juiste tabel.

### 4. Instellingen in de hoofdworkflow

Open de node **Clipper Settings**:

| Instelling | Standaard | Uitleg |
|---|---|---|
| `minViralScore` | 70 | Minimale viral score |
| `maxClips` | 5 | Max aantal clips per video |
| `minClipSeconds` / `maxClipSeconds` | 20 / 55 | Lengte van een clip |
| `brainrotVideoUrl` | leeg | Directe link naar je brainrot-achtergrondvideo |
| `srtBaseUrl` | jouw n8n-URL | Production URL van **Serve Subtitle File**, zonder `/:fileKey` |
| `subtitleStyle` | geel, vet, Arial | Stijl van de ondertitels (ASS force_style) |
| `sfxVolume` | 0.6 | Volume van de soundeffects |
| `allowedChatIds` | `JOUW_TELEGRAM_CHAT_ID,...` | Telegram chat-ID's die de bot mogen gebruiken |

Vul bij **Send Error Alert** je eigen Telegram chat-ID in, dan krijg je een bericht als iets misgaat.

Bij **03-dashboard-api.json** en **06-studio-acties.json** vervang je `VERVANG_DOOR_EIGEN_GEHEIME_SLEUTEL` door een zelfbedachte lange willekeurige sleutel (in beide dezelfde). Vervang `JOUW_TELEGRAM_CHAT_ID` door je eigen chat-ID en `JOUW-PROJECT.supabase.co` door het adres van je Supabase-project.

### 5. Publiceren

Zet de workflows **01**, **03** tot en met **08** op actief (Publish). Bij 07 klik je één keer handmatig op "Eenmalig: bucket aanmaken". Workflow 02 hoeft niet actief te zijn, die wordt aangeroepen door 01. Het ondertitel-webhook werkt alleen als 01 gepubliceerd is.

## Het dashboard

`dashboard/index.html` is het **Dalfon Clipper** dashboard, gebouwd als claude.ai-artifact. Pagina's: Overzicht, Clips, Jobs, Stats, Views, Engagement, Crowd, Clip-ideeën en Money made, plus een meldingencentrum.

- Op claude.ai leest het dashboard de n8n-datatabellen live uit via de n8n-connector (`get_data_table_rows`). Clips verversen elke minuut, accountcijfers elke 6 uur.
- Money made en Clip-ideeën vul je zelf in. Die worden in de opslag van het artifact bewaard, niet in n8n.
- Open je het bestand gewoon in een browser buiten claude.ai, dan toont het voorbeelddata. Wil je het los hosten met echte data, gebruik dan het JSON-endpoint van workflow 03 als bron.
- De ID's van de tabellen staan bovenin het script (`TABLES`). Pas die aan als je de tabellen opnieuw hebt aangemaakt.

## Clipper Studio

`studio/index.html` is een losse webpagina (gehost via GitHub Pages op de branch `gh-pages`, adres `https://davidalfonso0111-a11y.github.io/aiclipper/studio/`). Daar kun je elke gemaakte clip afspelen, posten of verwijderen, met de cijfers per video. Je logt in met e-mail en wachtwoord (Supabase Auth, aanmelden voor nieuwe gebruikers staat uit). Video's worden afgespeeld vanuit Supabase Storage.

## Limieten van de gratis tools

- **Rendi**: ongeveer 1 minuut per commando en 4 commando's per minuut. Video's tot ongeveer 45 minuten werken het best.
- **Groq Whisper**: audio tot 25 MB. De audio wordt daarom eerst klein gemaakt (mono, 16 kHz, 32 kbps).
- **n8n Cloud**: geen Execute Command-node, daarom draait FFmpeg via Rendi.

## Veiligheid

- Er staan geen API-sleutels, tokens of wachtwoorden in deze repo. Credentials blijven in n8n.
- Tokens voor Instagram en TikTok staan in de n8n-datatabel `ai_clipper_social_tokens`, niet in code.
- Zet nooit een `.env` of export met credentials in deze repo.

---

DALFON Digital Technologies · Building the future, digitally.
