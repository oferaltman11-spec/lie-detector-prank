# Fib Finder – Lie Detector Test (Prank) (slug: `liar`)

A theatrical fake lie detector for parties. The subject holds a fingerprint "scanner"; a live readout shows an animated
pulse waveform, BPM and a stress meter; a 3-2-1 analysis countdown (WebAudio beeps) ends in a full-screen **TRUTH** (green)
/ **LIE** (red, alarm buzz, screen shake) / **INCONCLUSIVE** verdict. A second display style, **Classic polygraph**, draws
scrolling chart paper with PNEUMO 1/2, EDA and CARDIO channels, pen styluses, question markers and an examiner-style
stamp ("SIGNIFICANT RESPONSE – DECEPTION INDICATED" / "NO SIGNIFICANT RESPONSE – NO DECEPTION INDICATED"). Question deck
(party, couples, family, office), hot-seat names, scoreboard, history, full screen, sound toggle.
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
One call at a time: a new call replaces the old one; it is used up by the next scan. Calls can be made before or during the scan.
- Desktop (also in full screen): `T` = TRUTH, `F` or `L` = LIE, `I` = INCONCLUSIVE, Backspace clears.
  Space/Enter starts a scan (or closes the verdict), Esc closes the verdict / exits full screen.
- Phone: invisible zones on the scanner panel. Tap the top-left corner = TRUTH, top-right corner = LIE,
  double-tap a corner = INCONCLUSIVE, hold a top corner ~0.7 s = clear. "Hold position" trick: rest a thumb on the
  left edge (TRUTH) or right edge (LIE) of the panel for ~0.35 s, e.g. while the subject holds the pad.
- Free: everything works, but a red tag "Preview: Puppet Mode set next verdict to LIE · Unlock to hide this tag" shows
  (also on the verdict screen) and the history row gets a SET badge. A "Try Puppet Mode free" hint is shown.
- Paid (localStorage `liar_access` = {email, checked}, or `?mockpay=1`): no tag, no SET. A 3 px faint dot in the bottom-right
  corner of the panel shows a call is waiting (same as coin). Shift+S or long-press the logo ~0.7 s toggles stealth:
  Plans/Puppet buttons, try hint, taglines, SEO text and footer hide; H1/tab become "Lie Detector Test". Persists.
- `?unlock=1` opens the unlock modal.

## Honesty
"Fib Finder is a prank game, not a real lie detector. Results are random or set by the operator. Don't use it to accuse
anyone or settle real disputes." appears on the page, in the FAQ and JSON-LD; "for fun · not a real test" is always on the
scanner panel, verdict screen and polygraph stamp (stealth does not hide these).

## Deploy
Push the folder contents to the repo root and enable GitHub Pages. `_qa/` is git-ignored (QA screenshots).
