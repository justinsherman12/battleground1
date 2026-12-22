# Battleground - Project Brief

## 1. What are we actually building? (Scope)

A web app where you type in two fighters and get an AI-generated verdict on who'd win, plus AI-generated character art for both.

- **Fighters:** original fictional characters. A fighter can be an individual or a group ("10 warriors" vs "10 dragons").
- **Not allowed:** well-known copyrighted characters. If someone types one, the app creates a new, original dark fantasy character with its own name and look, and tells the user it did so.
- **Audience:** eventually public.

## 2. What's the smallest, simplest version worth shipping (MVP)?

Type two fighters. Get a real result. Save them if you want.

- Two text inputs and a Fight button
- A loading state while we wait on the APIs
- One portrait per fighter. A group counts as one fighter and gets one image, so every fight has exactly two images.
- An animated winner card with a short explanation of why they won and the numbers below
- A basic BattleDex that saves individual fighters, each with their one image and stats

### Winner card numbers

- Win probability
- Strength, Speed, Defense and Magic from 0 to 100 for both fighters

### Verdict tone

Dramatic, with some humor.

### Art style

Dark fantasy / gothic portraits, consistent across all fighters.

### When things go wrong

- Blank input: ask for a fighter before calling any API
- Image refused or failed: still show the verdict, with placeholder art
- Verdict failed: show a friendly error and a retry button

## 3. What are we building this with (tech stack)?

- **Frontend:** HTML, CSS and vanilla JS
- **Hosting and serverless functions:** Vercel (API keys stay on the server)
- **Verdict:** Claude's API
- **Character art:** OpenAI's image API
- **BattleDex storage:** IndexedDB (proposed instead of localStorage, which is limited to about 5 MB and would fill up after a few images)

One serverless function runs the whole fight. It checks the rate limit, then Claude checks both names, replaces any copyrighted character, and returns the verdict along with a description of each fighter. The two portraits are then generated at the same time from those descriptions, and everything is sent back together.

### Before going public

- Spending caps on both API accounts
- Rate limiting: 5 fights per minute per IP address (one request per fight)

## 4. What's the long-term vision, beyond just the MVP?

1. Quick re-fight using fighters already saved in the BattleDex, reusing their saved art and stats
2. A real backend where BattleDex fighters sync across devices
# Battleground — Project Brief
## 1. What are we actually building? (Scope)

A web app where you type in two fighters and get an AI generated verdict on who'd win, plus AI generated character art for both.

## 2. What's the smallest, simplest version worth shipping (MVP)?

Two text inputs, a Fight button, a working verdict with art, a loading state while we wait on the API, and a basic BattleDex saved to localStorage. Type two fighters, get a real result, save it if you want.

## 3. What are we building this with (tech stack)?

HTML, CSS, and vanilla JS for the frontend. Vercel for hosting and serverless functions. Claude's API for the verdict. OpenAI's image API for the character art. localStorage for saving BattleDex.

## 4. What's the long-term vision, beyond just the MVP?

I would eventually like a real backend where BattleDex characters sync across devices instead of just living in localStorage. I'd also want a quick re-fight option using characters already saved in the BattleDex, instead of typing two new ones every time.

## 5. Details decided so far

- **Rate limiting**: 5 requests per minute per IP.
- **Verdict format**: winner card with animation, plus written reasoning for the win.
- **Character art**: one image per side. Group inputs (e.g. "10 cows vs 10 lions") still get one image per side, not one per unit.
- **Image storage**: images downsized/compressed client-side (canvas resize + JPEG/WebP quality) before saving to localStorage, to stay under browser storage quota.