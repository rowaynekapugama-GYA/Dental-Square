# Dental Square — All-on-4 & Dental Implants landing page

A single-file liquid-glass landing page for Dental Square's All-on-4 / dental implant
offer, featuring Dr Karim Habib, real before/after results, the free consultation,
and the early-release-of-super / payment-plan ("no out-of-pocket") angle.

Desktop = vertical scroll with a side progress nav. Mobile = horizontal swipe deck
with a bottom dock. The form posts to a small Vercel serverless function that emails
each lead to the practice.

## Deploy (GitHub → Vercel)
1. Push this folder to a GitHub repo.
2. Import the repo in Vercel (zero config — it auto-detects the `api/` function).
3. Add the environment variables below, then redeploy.

## Environment variables (Vercel → Settings → Environment Variables)
| Variable | Required | Notes |
|---|---|---|
| `SMTP2GO_API_KEY` | ✅ | Your SMTP2GO API key (`api-XXXX…`). |
| `INTAKE_ADDRESS` | ✅ | Where leads are emailed, e.g. `info@dentalsquare.com.au`. **Form delivery won't work until this is set.** |
| `SMTP_FROM` | optional | From header. Default `Dental Square <no-reply@dentalsquare.com.au>`. Use a domain you've verified in SMTP2GO. |
| `ALLOW_ORIGIN` | optional | CORS origin. Default `*`. |

**Validate the function:** GET `https://YOURSITE/api/lead` → `{"ok":false,"error":"Method not allowed"}` means it's live. A 404 means it isn't deployed inside an `/api` folder.

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole site (HTML + CSS + JS inline). |
| `api/lead.js` | Serverless lead relay (emails the form via SMTP2GO). |
| `ds-logo-light.png` | Dental Square logo, recoloured for the dark theme (header & footer). |
| `ds-logo.png` | Original Dental Square logo (kept for reference). |
| `supercare.webp` | SuperCare (early release of super) logo, used in the Payment section. |
| `karim.webp` | Dr Karim Habib headshot. |
| `ba-1…4.webp`, `ba-after.webp` | Before/after & result photos (Results + Instagram). |
| `dia-lower / dia-upper / dia-labeled.webp` | All-on-4 explainer diagrams. |
| `pros-1…3.webp` | Zirconia full-arch prosthesis photos (The journey). |

## To finish before launch
- [ ] **Set `INTAKE_ADDRESS`** in Vercel so leads are delivered.
- [ ] **Instagram videos** — the Instagram section currently shows an image teaser grid + a "Follow @drkarimhabib" link. To embed actual **reels/videos**, paste the reel permalinks as Instagram `<blockquote class="instagram-media">` embeds in the `#social` section (the Instagram `embed.js` script is already loaded at the bottom of the page). Send me the reel URLs and I'll wire them in.
- [ ] **Opening hours** — not shown (they weren't on the source page). Add to the footer if wanted.

## Notes & compliance
- **"No out-of-pocket"** refers to *financing* treatment (via early release of super or a payment plan) with nothing to pay upfront — not to treatment being free of charge. The hero asterisk and the footer/Payment disclaimers make this explicit, plus eligibility/approval and "consultation required" caveats, to stay AHPRA-friendly. Review with the practice before going live.
- **All-on-4®** is noted as a registered trademark of Nobel Biocare.
- The page is set to `noindex` while in review — remove the robots meta tag in `<head>` when you're ready for it to be indexed.
- Content & images are sourced from dentalsquare.com.au and the practice's supplied assets.
