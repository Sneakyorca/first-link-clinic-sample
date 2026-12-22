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
| Opening hours | Hours table (example times only) |
| Booking days and time slots | The day strips show every day, Sundays included; hide closed days once the hours are confirmed. |
| Time slots | "Preferred time" buttons in the form: Morning 8am–12pm, Afternoon 12pm–4pm, Evening 4pm–7pm. Match these to the real hours. |
| HMOs | "HMO logo 1–8" tiles. Replace them with the clinic's real HMO partners and logos. |
| Team | "Meet the team" cards: real names, roles and photos, only as the clinic supplies them |
| Service details | "List of tests offered" (diagnostics), "Areas we cover" (home care), and the "Can I walk in?" FAQ answer |
| Map | The embed searches for "Gbagada Phase 2, Lagos". Swap in the clinic's exact Google Maps location when known. |

## Assumptions

- The business facts come from an old directory listing: founded 2016, 11–20 staff, Gbagada Phase 2, and the seven services. Check them with the owners.
- No doctor names, qualifications, accreditations, prices, success rates or reviews appear anywhere. The service descriptions are general and plain-language. Have the clinic confirm what each service actually includes. For example, which diagnostic tests they run in-house and whether home care is nurse-led or doctor-led.
- The booking form asks who the appointment is for, the patient's name and phone, whether they've been before, the service, a preferred day (picked from a strip of the next 14 days) and time slot, and optionally their HMO and a note.
- The booking form doesn't store or send anything itself. It opens WhatsApp (`wa.me`) with a pre-filled message that the patient sends. If the browser blocks the pop-up, a "Tap here" link appears.
- The emergency line (112) appears in the contact panel and the footer. The form says not to use it for emergencies.

## Photos

All photos are **free stock images from Unsplash** (Unsplash License), loaded from `images.unsplash.com`. None are Unsplash+, which is served from a different domain. Each one was opened and checked by eye. They are placeholders: **replace them with the clinic's own photos** of its building, staff and rooms, taken with consent.

| Slot | Unsplash photo ID | Shows |
| --- | --- | --- |
| Hero | `photo-1631815588090-d4bfec5b1ccb` | Nurse checking a woman's blood pressure |
| About | `photo-1519494026892-80bbd2d6fd0d` | Clinic reception desk |
| Outpatient | `photo-1631217868264-e5b90bb7e133` | Doctor talking with a patient |
| Maternity | `photo-1493894473891-10fc1e5dbd22` | Pregnant woman with hands in a heart shape on her bump |
| Telemedicine | `photo-1576091160399-112ba8d25d1d` | Doctor holding a smartphone |
| Diagnostics | `photo-1578496479763-c21c718af028` | Lab scientist loading a sample into an analyser |
| Home care | `photo-1543333995-a78aea2eee50` | Carer pushing a wheelchair across a field at sunset |
| Elderly care | `photo-1631217873436-b0fa88e71f0a` | Older couple talking with a doctor |
| Referrals | `photo-1666214280557-f1b5022eb634` | Doctor explaining a scan to a colleague |

I didn't find a verified mother-and-baby photo, so maternity uses a pregnancy photo. Unsplash's search needs a logged-in session, so the photos were picked from known free IDs.

## Design notes

Research for this version: Carbon Health, Parsley Health, Tia and Evercare Hospital Lekki (live sites), plus the earlier Sandstorm "10 best healthcare websites" list and the Pinterest clinic board. One Medical, Livi, Reliance Health and the Awwwards clinic entry block automated visits, so they weren't reviewed.

What it borrows:
- **Booking in the very first screen (Carbon Health):** under the hero, a "Start a booking" bar takes a service and a day from a strip of real dates, then fills in the full form below.
- **Services as a large typed index on a colour block (Carbon Health):** seven services on deep cobalt; choosing one opens a panel with a photo, what to expect and a "Book" button that preselects the service.
- **Quiet, smaller type and generous space (Parsley Health).**
- **Big plain actions and a clear emergency line (Evercare, Lagos).**

It's built to look clinical and functional rather than like a lifestyle brand, so it doesn't share the warm, photo-led look of cake, spa, salon or restaurant sites.

- **Type:** Instrument Sans from Google Fonts, one family throughout. Body text is 15px; small print 12.5–13px.
- **Colour:** cobalt `#1D4ED1`, deep cobalt `#10297A`, ink `#0F1E33`, cool grey `#F3F6FA`, pale blue `#E7EDFC`. Red `#C42F28` is used only for emergency messages; WhatsApp green `#15834A` only for WhatsApp actions; yellow marks placeholders.
- **Shape:** 14px corners on panels and photos, 8px on buttons and fields. No drop shadows except the floating WhatsApp button.
- **Layout:** phone-first. The sticky header has a menu button under 980px, and a floating WhatsApp button shows on phones. The service index supports arrow keys, focus is visible, and reduced-motion preferences are respected.

## Deploy

Static site, so any static host works. On GitHub Pages: repository **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**. The site appears at `https://<username>.github.io/<repo-name>/` within a minute or two.
