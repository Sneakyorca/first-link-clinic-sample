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
| Booking time slots | "Preferred time" buttons in the form: Morning 8am–12pm, Afternoon 12pm–4pm, Evening 4pm–7pm. Match these to the real hours. |
| HMOs | "HMO logo 1–8" tiles. Replace them with the clinic's real HMO partners and logos. |
| Team | "Meet the team" cards: real names, roles and photos, only as the clinic supplies them |
| Service details | "List of tests offered" (diagnostics), "Areas we cover" (home care), and the "Can I walk in?" FAQ answer |
| Map | The embed searches for "Gbagada Phase 2, Lagos". Swap in the clinic's exact Google Maps location when known. |

## Assumptions

- The business facts come from an old directory listing: founded 2016, 11–20 staff, Gbagada Phase 2, and the seven services. Check them with the owners.
- No doctor names, qualifications, accreditations, prices, success rates or reviews appear anywhere. The service descriptions are general and plain-language. Have the clinic confirm what each service actually includes. For example, which diagnostic tests they run in-house and whether home care is nurse-led or doctor-led.
- The booking form asks who the appointment is for, the patient's name and phone, whether they've been before, the service, a preferred date and time slot, and optionally their HMO and a note.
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

The design draws on the references supplied: Sandstorm's "10 best healthcare websites" (Mayo Clinic, MSK, Northwestern, Cleveland Clinic, Johns Hopkins) and the Pinterest "medical clinic website design" board. The Dribbble shot couldn't be viewed because it blocks automated visits.

It deliberately avoids the look of template and AI-made sites: no pill shapes or big rounded cards, no soft shadows, no gradients, no fade-in animations, and no serif "editorial" headline.

- **Hero (MSK and Mayo):** full-width and square-edged. The clinic name and three plain actions (book, WhatsApp, hours and directions) sit on dark lagoon beside a real photo. A flat facts bar follows.
- **Service finder (Sandstorm's "organise around patient needs"):** services are listed in patients' own words ("I'm pregnant or a new mum", "I can't come in today"). Each opens a panel with what to expect and a "Book" button that fills in the booking form.
- **Booking form:** grouped into "About the patient" and "The appointment", with tap-to-choose buttons for who it's for, first visit or returning, and time of day.
- **Before your visit (Cleveland Clinic and Hopkins):** plain-language FAQs.
- **Team and HMO slots (Pinterest clinic sites):** clearly marked placeholders, with no invented names, credentials or logos.
- **Type:** Source Sans 3 from Google Fonts, one family throughout, chosen for clear reading on phones.
- **Shape:** 4px corners on buttons and fields; sections are divided by thin lines, not floating cards.
- **Colour:** lagoon `#0B3D46`, teal `#0E7369`, mint `#EAF3F1`, light grey `#F4F6F6`, ink `#142B2F`. Sun yellow `#F5C451` is used only for the preview bar, the main booking action and placeholder marks.
- **Layout:** phone-first. The sticky header has a menu button under 1000px, and a floating WhatsApp button shows on phones. The service finder supports arrow keys, focus is visible, and reduced-motion preferences are respected.

## Deploy

Static site, so any static host works. On GitHub Pages: repository **Settings → Pages → Deploy from a branch → `main` / `(root)` → Save**. The site appears at `https://<username>.github.io/<repo-name>/` within a minute or two.
