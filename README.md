# CrashTest MVP

**A value proposition workbook that stress-tests your MVP idea, then turns it into cards you can post.**

Inspired by Michael Skok's workshop at Harvard Innovation Labs, *Value Props: Create a Product People Will Actually Buy*. Fill in the framework yourself, or paste your messy notes and let an AI coach map them in and push back.

![The workbook filled in from pasted notes, with the coach panel open](.github/screenshots/coach.png)

## Screenshots

All taken from the bundled demo (a no-show reminder for small vet clinics), so you can [reproduce them](#try-the-demo).

### Share cards

Five cards for LinkedIn and Threads, drawn from your workbook. The wording on three of them was edited, as you can do under each card.

![Five share cards: who it's for, the pain, the needs map, before and after, and the pitch](.github/screenshots/share-cards.png)

### Needs map and evaluation

| Critical vs. aspirational | Before, after and gain-pain ratio |
| --- | --- |
| ![User needs map](.github/screenshots/needs.png) | ![Before and after, with the gain-pain sliders](.github/screenshots/evaluation.png) |

### On a phone

| Workbook | Menu and saved workbooks | Share cards |
| --- | --- | --- |
| <img src=".github/screenshots/phone-workbook.png" width="260" alt="Workbook on a phone"> | <img src=".github/screenshots/phone-menu.png" width="260" alt="Menu drawer on a phone"> | <img src=".github/screenshots/phone-cards.png" width="260" alt="Share cards on a phone"> |

## Features

- **Guided workbook:** Minimum Viable Segment, the Four U's, the needs map, the Three D's and the gain-pain ratio
- **AI coach (local):** brain dump, guided office hours or CEO review, running on your own Claude Code login
- **Share cards:** five 1080×1350 images with LinkedIn and Threads export
- **Save and share:** SQLite storage and share links (`/?w=<id>`). Only the browser that created a workbook can update it
- **Export:** DOCX or PDF
- **Autosave:** drafts stay on your device between saves
- **Sign in with ChatGPT:** mentor feedback and pitches on your own ChatGPT plan
- **Event mode:** one link for a room of attendees

## Installation

**Requirements**

| Need | For |
| --- | --- |
| [Node.js](https://nodejs.org) 20.6 or later | Everything |
| [Claude Code](https://claude.com/claude-code), signed in | The AI coach (optional) |
| ChatGPT Plus or Pro | Mentor feedback and pitches (optional) |
| `cloudflared` and an Anthropic API key | Event mode (optional) |

**Steps**

```bash
git clone https://github.com/williamt46/value-prop-builder.git
```

```bash
cd value-prop-builder
```

```bash
npm install
```

```bash
npm run dev
```

Open http://127.0.0.1:3000 (`localhost` redirects there). No build step and no configuration are needed. Workbooks are stored in `data/workbooks.db`, which git ignores. Use `PORT=3100 npm run dev` for another port.

The server listens on `127.0.0.1` only; set `HOST=0.0.0.0` to expose it on your network. Owner features (local ChatGPT sign-in, the coach on your Claude login, the owner page) only answer requests from your own machine: a loopback connection with no proxy headers and a `127.0.0.1` Host. Other devices on the network never get them.

### Try the demo

1. With the server running, open http://127.0.0.1:3000/demo/vet-no-show.
2. Click **Restore demo**. You get a filled workbook and the recorded coach session, with no model calls.

The demo replaces the unsaved draft your browser holds for that address. The recorded coach session lives on the machine that made it, so to talk to the coach yourself, click the reset icon in the panel and start a new one (needs Claude Code).

## AI features

**AI features when running locally:** click **Continue with ChatGPT** in the sidebar and sign in. Eligible ChatGPT Plus and Pro accounts then run mentor feedback and pitches on their own plan, with no API key or OpenAI approval needed. This uses OpenAI's [ChatGPT plan usage for open-source apps](https://developers.openai.com/siwc/token-sharing-open-source), which registers this install with your ChatGPT account on first sign-in. Review or limit its usage in [ChatGPT settings → Usage](https://chatgpt.com/settings/usage). Set `OPENAI_LOCAL_SIGNIN=false` to turn it off.

## File structure

```text
value-prop-builder/
├── index.html              # The whole front end: workbook, coach panel, share cards
├── dev-server.mjs          # Local server: routes, event link, owner page
├── api/                    # Web-standard handlers (also run on Vercel, except the coach)
│   ├── workbooks.js        #   create a workbook
│   ├── workbooks/[id].js   #   read and update a workbook
│   ├── export.js           #   DOCX and PDF export
│   ├── ai.js               #   mentor feedback and pitches (ChatGPT plan)
│   ├── auth/               #   Sign in with ChatGPT
│   ├── coach.js            #   AI coach stream (local only)
│   ├── coach/answer.js     #   answers to coach question cards
│   └── owner/workbooks.js  #   event workbook list
├── lib/                    # Shared server code
│   ├── coach.js            #   Claude Agent SDK session and tool limits
│   ├── event.js            #   owner check, attendee cookie, caps, spend log
│   ├── openai-auth.js      #   OAuth with PKCE
│   ├── db.js               #   SQLite / Turso storage and migrations
│   ├── fields.js           #   workbook fields and input cleaning
│   ├── http.js             #   request helpers, same-origin check
│   ├── session.js          #   sign-in sessions
│   ├── document.js         #   export layout
│   ├── export-docx.js
│   ├── export-pdf.js
│   ├── owner.html          #   owner page with the scan-to-join QR code
│   └── vendor/qrcode.js
├── coach/                  # "Coach edition" skills the AI coach reads
│   ├── .claude/skills/     #   office hours and CEO review
│   └── sync-skills.mjs     #   rebuilds them from upstream gstack
├── test/                   # node --test suite
├── LICENSE                 # MIT
├── docs/                   # Demo snapshot and design notes
└── vercel.json             # Security headers
```

## Event mode

Attendees open one link and get their own brain-dump coach session on an Anthropic API key, then make their share cards. It runs only on this laptop's dev server, reached through a Cloudflare tunnel. Attendees never get your Claude login, your ChatGPT sign-in or the owner page.

### Once, before the event

1. Install the tunnel (no account needed): `brew install cloudflared`.
2. Put the event API key in `.env` in this folder (git ignores it) as one line: `ANTHROPIC_API_KEY=sk-ant-...`.
3. In the [Anthropic Console](https://console.anthropic.com), set a spend limit on that key. That limit is the only hard cap on spend. A brain-dump session cost about $0.10 to $0.16 in testing.
4. Pick an event code, e.g. `roundtable-nov14`. Anyone with the link can use your key, so don't post the link publicly.
5. Clear old test data so it doesn't show on your owner page: `rm -rf data/event-state.json data/event-claude`. To also drop test workbooks, delete `data/workbooks.db`.

### Start (three terminal tabs, in this folder, in this order)

1. Keep the laptop awake and plugged in:
   ```bash
   caffeinate -dis
   ```
2. Start the server. `--env-file` loads the key from `.env` so it never lands in your shell history:
   ```bash
   EVENT_CODE=roundtable-nov14 node --env-file=.env dev-server.mjs
   ```
   You should see `Event mode ON`. If you don't, the key or code is missing and the coach stays off.
3. Open the tunnel, with no host-header flag. Adding one makes attendees look like you:
   ```bash
   cloudflared tunnel --no-autoupdate --url http://127.0.0.1:3000
   ```
   It prints `https://<words>.trycloudflare.com`. **Wait about 10 seconds** before opening it; opening it too early can cache a "not found". The address changes every time you restart the tunnel.
4. Test it yourself on your phone, on cellular, not your wifi: open `https://<words>.trycloudflare.com/?e=roundtable-nov14`, run a brain dump, press **Make my cards**, and download or share the images. Card download on a real phone has not been tested yet, so do this before anyone arrives.
5. Share that same link with the code on the end. The code is swapped once for a cookie and removed from the URL. Put the link on a slide or a QR code.

### During the event

- Attendees get office-hours brain dump only (no guided session, CEO review or ChatGPT sign-in). Up to 10 coach turns run at once and one per attendee, with 25 model calls per turn. Question cards pause after 5 minutes and resume when they send a message. A reload resumes their session.
- Their ideas pass through this laptop and the Anthropic API. The start screen tells them so.
- Watch the server tab: it logs each turn's cost and any errors.
- See what people saved at http://127.0.0.1:3000/owner on this laptop. **Make my cards** and **Save** store the workbook. The owner page also shows a big **Scan to join** QR code and link, pre-filled with the live tunnel address (read from cloudflared's local metrics port) and your `EVENT_CODE`, so you can put it straight on a slide.
- If the server restarts, attendees keep their link and sessions. If the tunnel restarts you get a new address, so re-share it.
- If the coach breaks for everyone, fall back to cards by hand: attendees fill the card boxes themselves and download, no AI needed.

### After the event

1. Stop all three tabs with Ctrl+C. This closes the link.
2. Revoke or delete the API key in the Console, or check its spend.
3. Attendee data stays on this laptop in `data/`: coach transcripts in `data/event-claude/`, session bindings and spend in `data/event-state.json`, workbooks in `data/workbooks.db`. Export what you need and delete the rest.

Attendee model: `COACH_MODEL` overrides the default (`claude-sonnet-5-5`).

## Deploy to Vercel

Vercel's filesystem doesn't persist, so production uses [Turso](https://turso.tech), a hosted SQLite-compatible database (also on the Vercel Marketplace). Create a database, then set these project environment variables:

- `TURSO_DATABASE_URL`, e.g. `libsql://your-db.turso.io`
- `TURSO_AUTH_TOKEN`

The tables are created automatically on first request.

The AI coach and event mode never run on Vercel.

### Sign in with ChatGPT on the hosted site

AI requests run on the signed-in user's own ChatGPT plan through OpenAI's [Sign in with ChatGPT](https://developers.openai.com/siwc/quickstart). OpenAI issues client IDs to approved partners only:

1. Apply through OpenAI's [interest form](https://openai.com/form/sign-in-with-chatgpt-interest/) and ask for **ChatGPT plan usage** for a hosted web app. Register the callback URL `https://<your-domain>/api/auth/openai/callback`.
2. Set these environment variables:

| Variable | Required | Purpose |
| --- | --- | --- |
| `OPENAI_CLIENT_ID` | yes | The `oaiapp_...` client ID OpenAI issues |
| `OPENAI_REDIRECT_URI` | in production | The exact registered callback URL |
| `OPENAI_CLIENT_SECRET` | if confidential | Only if OpenAI provisions a confidential client |
| `OPENAI_PLAN_USAGE` | after approval | `true` requests plan-usage scopes. Leave unset for name and email only |
| `SESSION_SECRET` | in production | Long random string used to encrypt stored OpenAI tokens |
| `OPENAI_MODEL` | no | Pin a model; by default the first model on the user's list is used |

Without `OPENAI_CLIENT_ID`, the hosted site works normally and hides its AI features. Local mode never runs on Vercel. OpenAI tokens stay on the server, encrypted, and the browser only holds an HttpOnly session cookie.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/workbooks` | Create a workbook; returns `{ id, editToken }` |
| `GET` | `/api/workbooks/:id` | Read a shared workbook (owner email is never returned) |
| `PUT` | `/api/workbooks/:id` | Update a workbook; requires `Authorization: Bearer <editToken>` |
| `GET` | `/api/auth/openai` | Start Sign in with ChatGPT |
| `GET` | `/api/auth/openai/callback` | Sign in with ChatGPT callback. Locally also served at `/auth/callback`, the path OpenAI's open-source flow requires |
| `GET` | `/api/auth/me` | Current ChatGPT account and plan-usage status |
| `POST` | `/api/auth/logout` | Revoke the refresh token and end the session |
| `POST` | `/api/ai` | Run `{ task: "refine" \| "critique" \| "pitch", prompt }` on the user's ChatGPT plan |
| `POST` | `/api/export` | Render `{ format: "docx" \| "pdf", title, owner, data }` as a file |
| `POST` | `/api/coach` | Start or continue a coach session; streams server-sent events. Local owner (your Claude login) or event attendees (brain dump only); everyone else gets 404 |
| `POST` | `/api/coach/answer` | Answer a coach question card. Same access as `/api/coach` |
| `GET` | `/api/owner/workbooks` | List workbooks saved during an event (titles and times). Owner on `127.0.0.1` only; others get 404 |

In event mode, `POST /api/workbooks`, `PUT /api/workbooks/:id` and `POST /api/export` return 404 for visitors who don't have the event cookie (the owner is exempt). Reading a shared workbook with `GET` is unaffected.

## Tests

```bash
npm test
```

## Credits

- Framework: Michael Skok's *Value Props* workshop at Harvard Innovation Labs
- Coach skills: adapted from [gstack](https://github.com/garrytan/gstack), MIT ([license](coach/LICENSE-gstack))
- QR codes: [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), MIT

## License

[MIT](LICENSE). The vendored coach skills and QR library keep their own MIT notices.
