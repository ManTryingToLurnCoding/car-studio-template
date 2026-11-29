# Car Studio Template

A static demo website for car wrap, PPF and detailing studios. It uses plain HTML, CSS and a small script for the quote form, with no build step.

**Fil Rouge Atelier is a fictional business** in Scottsdale, Arizona. Its prices and sample reviews are demo content.

| File | What it is |
|---|---|
| `index.html` | Home page and quote form |
| `color-wrap.html`, `paint-protection-film.html`, `ceramic-coating.html`, `window-tint.html`, `wheels.html`, `body-kits.html` | Service pages |
| `quote.js` | Four-step quote form |
| `style.css` | All styles. Colors and fonts are at the top in `:root`. |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Search and AI crawler files |
| `check.py` | Checks links, metadata, schema and the sitemap |
| `img/` | Demo photos |
| `api/events.js` | Server gateway: validates every request before it reaches Make |
| `api/messages.js`, `api/_token.js` | Reads one lead's latest simulated SMS through a signed, expiring reference |
| `api/chat-lead.js`, `api/voice-lead.js`, `api/phone-lead.js`, `api/_lead-route.js` | Protected routes for leads saved by the AI chat, browser voice and phone agents |
| `chat-widget.js` | Botpress chat widget |
| `chat/` | Approved assistant knowledge, instructions and `saveLead` action |
| `demo.html`, `demo.js` | Missed-call automation demo |
| `check-api.js` | Checks the server validation and token rules |
| `api/_guard.js` | Bot check, rate limits and duplicate blocking |
| `vercel.json` | Browser security headers |
| `protection.html` | Client-facing security summary |
| `LAUNCH-CHECKLIST.md` | Reusable checklist for a real client launch |

Run the checks before deploying:

```powershell
python check.py
```

```powershell
node check-api.js
```

## How leads flow

Browser → `/api/events` on Vercel → Make → HubSpot.

AI chat: Botpress → `/api/chat-lead` on Vercel → Make → HubSpot under AI Qualified.

AI WhatsApp: the same Botpress bot answers on WhatsApp at +1 (804) 537-4127, through Meta's WhatsApp Cloud API (Botpress manual configuration with a system-user token). Leads use the same `/api/chat-lead` route. The homepage's green button opens `wa.me/18045374127`. Meta requires the app to be published, with `privacy.html` as its privacy and data deletion page. Create a fresh Meta portfolio and WhatsApp account per client, on the client's own Facebook account; an account tied to a banned business gets restricted.

AI voice in the browser: ElevenAgents → `/api/voice-lead` on Vercel → Make → HubSpot under AI Qualified.

AI phone line: a free Vapi US number, +1 (804) 537-4034, answered by the Vapi assistant "Fil Rouge Phone Receptionist" → `save_lead` API request tool → `/api/phone-lead` on Vercel → Make → HubSpot under AI Qualified. Its prompt is `chat/phone-agent-prompt.txt`. Free Vapi numbers take US calls only, calls are capped at 180 seconds, and the line stops answering when the Vapi credit runs out.

Server-only Vercel variables: `MAKE_WEBHOOK_URL`, `HUBSPOT_SERVICE_KEY`, `SMS_REF_SECRET`, `CHAT_LEAD_SECRET`, `VOICE_LEAD_SECRET`, `PHONE_LEAD_SECRET`, `GUARD_HASH_SECRET`, `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` and `TURNSTILE_SECRET_KEY`. Never put them in HTML, JavaScript or Git. The chat, voice and phone secrets must also be stored in Botpress, ElevenLabs and the Vapi tool's `x-phone-secret` header. For a new client, change `ORIGIN` in `api/events.js` and `api/messages.js`, `HOSTNAME` in `api/_guard.js`, and the lead URLs in all three AI agents.

## Protection

The live demo includes server validation, a Turnstile bot check, rate limits, exact-repeat blocking and browser security headers. Only exact repeats are blocked. Any other repeat request is saved, and the team decides what to do with it.

`protection.html` is the client-facing summary. Work through [LAUNCH-CHECKLIST.md](LAUNCH-CHECKLIST.md) before a real client goes live.

## After deploying

Replace every `https://fil-rouge-atelier.vercel.app` with the real site URL. This makes canonical links, social previews, the sitemap and `llms.txt` correct.

## Before using this for a real client

- Remove the `noindex` line from every page. It keeps the fictional business out of search.
- Remove the demo labels and replace the name, phone, email, address, prices, reviews and schema.
- Replace demo photos with the client's own work. Only publish real reviews and claims.
- Add a privacy policy, because the form collects personal data.
- Only text people who opted in, and complete any required SMS registration.
- Set up Google Business Profile, Bing Places and consistent directory listings.
- Check the current window tint rules for the client's state.

## Photo credits

Hero supplied. Other photos from Unsplash: Clarity Coat, Tom Sodoge, Linda Pomerantz Zhang, Jason Leung, Zac Nielson, Hamza Nouasria, Samuel Field, Quentin Martinez, Sindy Sussengut and Vadym Lebedych.
