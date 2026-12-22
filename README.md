# First Link Medical Clinic: sample website

A one-page sample site for pitching web design services to First Link Medical Clinic, Gbagada Phase 2, Lagos.
It's a single `index.html` with inline CSS and a little vanilla JS. There's no build step: open the file in a browser or host it on any static host.

## Before showing it to the owners

- **This is a sample.** A dismissible banner at the top says so: "Sample website preview. Photos are stock images; opening hours, address, phone and email are placeholders." Remove the `<div class="notice" id="notice">` block when the site goes live.
- The page uses `noindex` so search engines don't list the preview. Remove it for the real launch.

## Placeholders to replace

Everything still to confirm is marked on the page with a yellow highlighter or a "To confirm" tag.

| What | Where in `index.html` |
| --- | --- |
| Street address | Not shown yet. The "Address and contact" panel gives only "First Link Medical Clinic, Gbagada Phase 2, Lagos". Add the street line under the clinic name once the clinic confirms it. |
| Email | Not shown yet. Add an `Email` row to the contact list in the same panel once the clinic gives an address. |
| Phone | `+234 XXX XXX XXXX` in the "Address and contact" panel and in the booking section ("Prefer to call?") |
| Opening hours | Hours table (example times only). If the real hours change which days are closed, update `CLOSED_WEEKDAYS` too (see "Closed days" below). |
| Time slots | "Preferred time" buttons in the form: Morning 8am–12pm, Afternoon 12pm–4pm, Evening 4pm–7pm. Match these to the real hours. |
| Service details | "List of tests offered" (diagnostics), "Areas we cover" (home care), and the "Can I walk in?" FAQ answer |
| Map | The embed searches for "Gbagada Phase 2, Lagos". Swap in the clinic's exact Google Maps location when known. |

## WhatsApp number

Every WhatsApp button (hero, service panels, contact panel, floating phone button) and the booking form use one constant at the top of the `<script>`:

```js
const WHATSAPP_NUMBER = "2349132999117";
```

It's currently set to a real number so people viewing the sample can test the buttons and the booking message. Change it to the clinic's own WhatsApp number before launch. Use digits only, in international format, with no `+`, spaces or leading 0.

## Closed days

The two day strips (the "Start a booking" bar under the hero and the "Preferred day" strip in the form) each offer 14 bookable days, starting today. Days the clinic is closed still appear in the strip, greyed out and marked "Closed", but can't be picked; the strip carries on until it has 14 open days.

These are worked out automatically:
- **Sundays**, set by `CLOSED_WEEKDAYS = [0]` near the top of the `<script>` (0 is Sunday, 6 is Saturday). Change it if the confirmed hours differ, for example `[]` if the clinic opens every day.
- **Fixed-date public holidays:** New Year's Day (1 January), Workers' Day (1 May), Democracy Day (12 June), Independence Day (1 October), Christmas Day (25 December) and Boxing Day (26 December).
- **Good Friday and Easter Monday**, calculated for each year.

**Eid-el-Fitr, Eid-el-Kabir, Id-el-Maulud and substitute holidays** (when the Federal Government moves a holiday that falls on a weekend to a weekday) are announced each year, so the page can't predict them. Add them to the list next to `CLOSED_WEEKDAYS` once they're announced, as `"YYYY-MM-DD"` dates:

```js
const EXTRA_CLOSED_DATES = ["2027-03-10", "2027-03-11"];
```

(The dates above are only an example of the format.)

## Team and HMO sections

- **Team:** the "Meet the team" grid in the About section is hidden until the clinic supplies real profiles. To bring it back, find `<div class="team" hidden>` and remove `hidden`, then fill in the names, roles and photos the clinic provides. Don't add names or qualifications they haven't confirmed.
- **HMOs:** the HMO section is a heading and one line: "Bring your HMO card and we'll check your cover." There's no list of HMOs. The booking form still has an optional HMO field, and the FAQ "Do you accept my HMO?" tells patients to bring their card or ask on WhatsApp. If the clinic later shares its HMO partners, they can be added under that line.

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
| Hero | `photo-1643297654416-05795d62e39c` | Smiling Black woman doctor in a white coat holding up her stethoscope |
| About | `photo-1519494026892-80bbd2d6fd0d` | Clinic reception desk |
| Outpatient | `photo-1631217868264-e5b90bb7e133` | Doctor talking with a patient |
| Maternity | `photo-1493894473891-10fc1e5dbd22` | Pregnant woman with hands in a heart shape on her bump |
| Telemedicine | `photo-1576091160399-112ba8d25d1d` | Doctor holding a smartphone |
| Diagnostics | `photo-1578496479763-c21c718af028` | Lab scientist loading a sample into an analyser |
| Home care | `photo-1543333995-a78aea2eee50` | Carer pushing a wheelchair across a field at sunset |
| Elderly care | `photo-1631217873436-b0fa88e71f0a` | Older couple talking with a doctor |
| Referrals | `photo-1666214280557-f1b5022eb634` | Doctor explaining a scan to a colleague |

The hero was chosen to suit a Lagos family clinic. None of the free photos checked showed both a Black patient and a Black clinician, so it shows a Black doctor on her own; the clinic's own photo of its team with a patient would be better still. I didn't find a verified mother-and-baby photo, so maternity uses a pregnancy photo. Unsplash's search needs a logged-in session, so the photos were picked from known free IDs.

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
