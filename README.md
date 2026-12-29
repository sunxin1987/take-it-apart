# Take It Apart: Electric Motor — 拆开电动机

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**Live app:** https://sunxin1987.github.io/take-it-apart/ *(placeholder — update after Pages is enabled)*
**Demo lesson (no login):** append `?demo=1` to the app URL.

Open up an everyday device, piece by piece, and find out what each part is for.
Pick a device — **electric motor, torch, electric bell, or loudspeaker** (junior-high
physics classics) — then click each part to take it out. The AI workshop guide explains
the part's job and principle, quizzes you on it, and when every part is out, sums up
how the whole device works as one system. English UI; ask and answer in English or
Chinese — the guide replies in your language.

Part knowledge is **preset and checked** (coil, magnets, commutator, brushes, shaft;
batteries, switch, LED, reflector…), and the model is instructed to teach only from
those facts — no invented parts.

## How it works (BYOP — Bring Your Own Pollen)

- Click **Connect with Pollinations**: you sign in at enter.pollinations.ai and approve
  a small Pollen budget. The app receives a temporary scoped key in the redirect
  fragment, keeps it in `sessionStorage` for this tab only, and calls
  `https://gen.pollinations.ai/v1/chat/completions` with model
  `deepseek/deepseek-v4.1-flash-1017`, which runs on **Quest balance** — the complete
  default experience works on quest credit.
- Explanations are billed to **your own** Pollen balance; the developer pays nothing.
- No backend, no accounts, no personal data collected. The only network calls go to
  Pollinations. The `pk_` publishable key in `index.html` (`APP_KEY`) is an app
  identifier, safe to ship; there is **no secret key** in the code.

## Run it yourself

Any static host works — it is a single `index.html` with zero dependencies:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/?demo=1
```

To enable live explanations on your own deployment, create a publishable key at
https://enter.pollinations.ai (App URL = your page, BYOP on) and replace
`APP_KEY = "pk_REPLACE_ME"` in `index.html`.

Built for the Pollinations community quest
[#24040 Take it apart](https://github.com/pollinations/pollinations/issues/24040).
