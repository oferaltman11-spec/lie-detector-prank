# Fib Finder – Lie Detector Test (Prank) (slug: `liar`)

A theatrical fake lie detector for parties. Three display styles (seg control under the stage, also cycled by the
full-screen style button):
- **Verdict screen**: fingerprint pad, neon pulse waveform, BPM, stress meter, 3-2-1 countdown, full-screen TRUTH / LIE /
  INCONCLUSIVE pop-up with sounds.
- **Classic polygraph**: pad + a clinical off-white examiner chart (Lafayette-style). The answer mark lands when the scan
  completes; the lines react; ~8 s later an examiner score row appears in a small panel (e.g. `R1: −6 · DI · Significant response`).
- **Chart only** (operator mode): just the live chart, full screen capable. Click/tap anywhere on the chart (or Space/Enter)
  the moment the subject answers = answer mark + reaction. Shift+click = `+` (Yes) answer, default `−`.

Chart engine (spec: `_qa/REALISM_SPEC.md`): 5 lanes (P2 thoracic, P1 abdominal, EDA Auto, Cardio 62 mmHg, Seat Act), white
grid (1 s / 5 s), header bar (case no., exam, examiner, subject, blinking REC timer, 10 mm/s, cuff), mm:ss ruler, pen line
at 85 %, 60 s window on wide screens (fewer seconds on phones, min 16 px/s). The chart opens pre-filled (70 s simulated offscreen, REC timer
already at 02:30–04:30); switching styles keeps the same running chart. After `X` (stop) a click restarts: dashed `X` line,
cuff "psssh" (if sound on), a tiny settle wiggle and a 10 s grey BASELINE caption (chart-only ignores clicks during it).
Overlapping answers merge: breathing suppression takes the strongest (never compounds), is capped at 7 s then forces a sigh,
pneumo baseline shift is clamped to ±10 %, and stacked EDA / cardio responses saturate. Verdict-screen scans make the monitor
react but put no mark on the chart.
Breathing ~15/min (ease-out inhale, exponential exhale, end-expiratory pause, P1 lags 0.12 s), cardio ~72 bpm with dicrotic
notch, RSA and a breathing-modulated baseline, EDA tonic + Auto recentring, 1/f noise, spontaneous EDA responses, random
artifacts with grey codes (`SW`, `SN`, `DB`), seat micro-shifts. Reactions (t = 0 at the mark, every one re-randomised ±15 % / ±0.3 s,
overlapping reactions add up):
- **LIE**: speech blip; breathing suppressed to ~0.3× and slowed, baseline up, 40 % true apnea; then a 2.2× sigh + 2 cycles at 1.3×;
  EDA phasic 50–60 % of lane (τr 1.4 / τd 9) from 1.5 s, flat-tops at the stop; cardio baseline +15 % from 2 s, HR +12 bpm.
- **TRUTH**: speech blip, EDA settles 5–8 % down (30 %: tiny orienting blip), cardio ±2 %, optional relaxed 1.15× breath.
- **INCONCLUSIVE**: (a) medium EDA (~20 %) + cardio +5 % + one irregular breath, or (b) movement artifact: seat spike, jagged
  pneumos, cardio jump, too-early EDA step, code `M` and the in-chart toast "SUBJECT MOVEMENT — PLEASE SIT STILL".
Marks: grey 3 s question band, solid tick, `R#` + answer sign, `SR`/`NSR`/`INC` note at +6 s (toggle "Examiner notes" / `A` /
two-finger tap), score row at +8 s (7-position: lie EDA −2/−3, CV −1/−2, Pn −1/−2; truth EDA +1/+2, CV 0/+1, Pn 0/+1). Score
panel total uses the spec rule (≤ −6 or any −3 → DI, ≥ +6 → NDI, else INC). Chart-only panel is hidden by default (`P`).
Keys in classic/chart: `N` number test (ACQT), `M` movement, `C` center, `↑/↓` EDA gain (full screen), `P` panel, `A` notes,
`S` save printout PNG (header, case no., last 60 s, score table, signature line), `X` stop (chart only; `XX`, click restarts).
**Number test (ACQT)**: labels marks 3, 4, 5, 6, 7; unarmed, one number (crypto RNG) reacts and gets circled `ACQT#`; arming
F before a click forces that one.

Question deck (party, couples, family, office), hot-seat names, scoreboard, history, full screen, sound toggle.
Free verdicts are random (`crypto.getRandomValues`: 12% inconclusive, otherwise 50/50). Nothing is measured.

**Paid secret mode: "Puppet Mode"** (paywall model A, subscription). Static site, no build step, no framework.

Live URL (planned): https://mosaicstudioshq.com/lie-detector-prank/ – all internal links are relative, so it also works at a
domain root later. To move it, search-replace `https://mosaicstudioshq.com/lie-detector-prank` (canonical, og, JSON-LD,
sitemap, robots, pricing/privacy/terms canonicals).

## Config (top of the main `<script>` in index.html)
```js
const SITE = 'liar';
const API = 'https://wheel-access.riggewheel.workers.dev';
const LINKS = { intro: 'https://buy.stripe.com/bJebJ1cf2ewBel58Wa7IY0l', sub: 'https://buy.stripe.com/28E5kD4MAcot2Cn2xM7IY0k', lifetime: 'https://buy.stripe.com/8x27sL1Aoaglgtdc8m7IY0j' };
```
**The same `LINKS` block also lives in `pricing/index.html`** (the checkout buttons are there). Fill in both.
While a link starts with `TODO`, clicking it shows a "Checkout opens soon" toast.
Stripe success URL for all three payment links: `https://mosaicstudioshq.com/lie-detector-prank/?session_id={CHECKOUT_SESSION_ID}`.
The Worker needs the `liar` site and its Stripe product IDs added (same as the other model-A sites).

## How Puppet Mode works
One call at a time: a new call replaces the old one; it is used up by the next answer (scan or chart mark). Calls can be made before or during the scan.
- Desktop (also in full screen): `T` = TRUTH, `F` or `L` = LIE, `I` = INCONCLUSIVE, Backspace clears.
  Space/Enter starts a scan (or closes the verdict), Esc closes the verdict / exits full screen.
- Phone: invisible zones on the scanner panel. Tap the top-left corner = TRUTH, top-right corner = LIE,
  double-tap a corner = INCONCLUSIVE, hold a top corner ~0.7 s = clear. "Hold position" trick: rest a thumb on the
  left edge (TRUTH) or right edge (LIE) of the panel for ~0.35 s, e.g. while the subject holds the pad.
- Chart only: same keys / zones to arm, then any click or tap on the chart (not a zone, not a button) is the answer mark.
  Zone taps never count as a mark (450 ms guard after a zone tap); taps within 1 s of the previous mark are ignored.
- Free: everything works, but a red tag "Preview: Puppet Mode set next verdict to LIE · Unlock to hide this tag" shows
  ("answer" instead of "verdict" in chart only; also on the verdict screen) and the history row, chart mark and score row get
  a SET badge. A "Try Puppet Mode free" hint is shown.
- Paid (localStorage `liar_access` = {email, checked}, or `?mockpay=1`): no tag, no SET, no dot: zero visible trace that a
  call is waiting. Shift+S or long-press the logo ~0.7 s toggles stealth:
  Plans/Puppet buttons, try hint, taglines, SEO text and footer hide; H1/tab become "Lie Detector Test". Persists.
- `?unlock=1` opens the unlock modal.

## Honesty
"Fib Finder is a prank game, not a real lie detector. Results are random or set by the operator. Don't use it to accuse
anyone or settle real disputes." appears on the page, in the FAQ and JSON-LD; the H1 says "(Prank)" and the badge under it
says results are random. Per owner request there is no "for fun" text inside the instrument (scanner panel, chart, verdict
screen). Free Puppet previews are always flagged (red tag + SET marks).

QA: `node /home/claude/tools/liar_qa.mjs` (serve /home/claude/sites on :8765). Screenshots go to `_qa/v2-*.png`.

## Deploy
Push the folder contents to the repo root and enable GitHub Pages. `_qa/` is git-ignored (QA screenshots).
