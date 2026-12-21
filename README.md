# First Link Medical Clinic: sample website

A one-page sample site for pitching web design services to First Link Medical Clinic, Gbagada Phase 2, Lagos.
It's a single `index.html` with inline CSS and a little vanilla JS. There's no build step: open the file in a browser or host it on any static host.

## Before showing it to the owners

- **This is a sample.** A dismissible banner at the top says so. Remove the `preview-bar` block when the site goes live.
- The page uses `noindex` so search engines don't list the preview. Remove it for the real launch.

## Placeholders to replace

Everything still to confirm is marked on the page with a yellow highlighter or a "To confirm" tag.

| What | Where in `index.html` |
| --- | --- |
| WhatsApp number | `WHATSAPP_NUMBER` constant at the top of the `<script>` (currently `234XXXXXXXXXX`). Use digits only, international format, no `+` or leading 0. Every WhatsApp button and the booking form use it. |
| Street address | `[Street address]` in the "Address and contact" panel |
| Phone and email | `+234 XXX XXX XXXX` and `[email address]` in the same panel |
| Opening hours | Hours table (example times only) and the "Opening hours to confirm" note in the hero |
| Booking time slots | `#f-time` dropdown: morning, afternoon and evening. Match these to the real hours. |
| HMOs | "HMO name 1–8" chips. Replace them with the clinic's real HMO partners. |
| Map | The embed searches for "Gbagada Phase 2, Lagos". Swap in the clinic's exact Google Maps location when known. |

## Assumptions

- The business facts come from an old directory listing: founded 2016, 11–20 staff, Gbagada Phase 2, and the seven services. Check them with the owners.
- No doctor names, qualifications, accreditations, prices, success rates or reviews appear anywhere. The service descriptions are general and plain-language. Have the clinic confirm what each service actually includes. For example, which diagnostic tests they run in-house and whether home care is nurse-led or doctor-led.
- The booking form doesn't store or send anything itself. It opens WhatsApp (`wa.me`) with a pre-filled message that the patient sends. If the browser blocks the pop-up, a "Tap here" link appears.
- The emergency line (112) appears in the contact panel and the footer. The form says not to use it for emergencies.

## Photos

All photos are **free stock images from Unsplash** (Unsplash License), loaded from `images.unsplash.com`. None are Unsplash+, which is served from a different domain. They are placeholders: **replace them with the clinic's own photos** of its building, staff and rooms, taken with consent.

| Slot | Unsplash photo ID | Shows |
| --- | --- | --- |
| Hero | `photo-1631815588090-d4bfec5b1ccb` | Nurse checking a woman's blood pressure |
| About | `photo-1519494026892-80bbd2d6fd0d` | Clinic reception desk |
| Outpatient | `photo-1631217868264-e5b90bb7e133` | Doctor talking with a patient |
| Maternity | `photo-1493894473891-10fc1e5dbd22` | Pregnant woman with hands in a heart shape on her bump |
| Telemedicine | `photo-1576091160399-112ba8d25d1d` | Doctor holding a smartphone |
| Diagnostics | `photo-1581594693702-fbdc51b2763b` | Blood sample tubes in a rack |
| Home care | `photo-1584515933487-779824d29309` | One person holding another's hand |
| Elderly care | `photo-1576765607924-3f7b8410a787` | Older man receiving an injection with a care team. It shows a CDC poster in the background, so replace it first. |
| Referrals | `photo-1666214280391-8ff5bd3c0bf0` | Two doctors reviewing a scan on screen |

I didn't find a verified mother-and-baby photo, so maternity uses a pregnancy photo. Unsplash's search needs a logged-in session, so the photos were picked from known free IDs and checked by eye.

## Design notes

- **Type:** Atkinson Hyperlegible Next (Google Fonts) for everything. It was designed by the Braille Institute for low-vision readers, which suits a clinic. Its slashed zero (in "2016") is part of that legibility design.
- **Colour:** cool off-white `#F6F8F7`, deep teal `#0B6A66`, teal-black ink `#12312F`, mist `#E2EEEB`. Butter yellow `#FFF1C2` is used only to mark placeholders.
- **Layout:** phone-first. The sticky header has a menu button under 900px, and a floating WhatsApp button shows on phones only. Keyboard focus is visible and reduced-motion preferences are respected.

## Deploy

Static site, so it deploys anywhere. With Vercel:

```
vercel deploy            # preview
vercel deploy --prod     # production
```
