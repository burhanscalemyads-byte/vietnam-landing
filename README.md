# Glabol Vietnam 5N/6D form page

This is a one-question-at-a-time lead form for the Vietnam 5N/6D trip, styled like Typeform. It is a single static `index.html` with no build step, plus images in `assets/`.

## Settings

The settings are in the `window.GLABOL_FORM` block near the top of `index.html`:

| Setting | What it does |
|---|---|
| `CRM_WEBHOOK_URL`, `CRM_API_KEY` | The Glabol CRM intake, with the same values as the Kashmir and Himachal pages. |
| `DESTINATION` | The destination name the CRM files the lead under ("Vietnam"). |
| `WEBHOOK_URL` | Optional second destination for the full answers as JSON. Empty for now. With no CRM and no webhook, the page runs in preview mode and sends nothing. |
| `SHEET_URL` | Google Apps Script web app for the "Glabol Vietnam Leads" sheet (owner's Google account, sheet ID `1FaocFcDgh23nhL4XZhRbFtEDL-rmvU9c4Gb02nHG9fI`). Each lead adds a row to the "Leads" tab and emails the sheet owner. Script: `tools/google-sheet-leads.gs`. When updating it, use Deploy → Manage deployments → New version, so the URL stays the same. |
| `GTM_ID` | `GTM-TTXFHSF9`, the Google Tag Manager container shared with the Kashmir and Himachal pages. All pixels and tags live there (see Tracking). |
| `WHATSAPP_NUMBER` | `919203405171`, used by the WhatsApp buttons. |
| `FORM_NAME` | A label sent with every lead (`vietnam_5n6d_landing_v1`). |
| `WEBSITE_URL`, `PRIVACY_URL` | The links on the welcome screen and the consent line. |

## What gets sent

There are nine questions. On 1 Nov 2026 the owner narrowed four of them to filter out leads that don't fit:

- **Travel month:** Nov 2026, Dec 2026, Jan 2027, Feb–Mar 2027. "Apr 2027 or later" and "Not decided yet" were removed.
- **Travellers:** 2, 3–5, 6 or more. "Just me" was removed, since solo trips aren't wanted.
- **Budget per person:** ₹40,000–₹60,000, ₹60,000–₹90,000, Above ₹90,000. "Under ₹40,000" was removed.
- **Passport:** Yes or No.

**Lead score:**

- "Just checking prices" makes a lead cold.
- Otherwise each of these misses counts once: a month after Jan 2027, passport No, or booking in 1–3 months.
- No misses is hot, one is warm, and two or more is cold.

All nine questions:

- Travel month
- Travellers
- Budget per person
- Passport
- When they plan to book
- Departure city
- Best time to call
- Name
- Phone number

Along with the answers, the page sends:

- A lead score (`hot` / `warm` / `cold`)
- UTM parameters from the URL
- `fbclid` from the URL, plus the `fbc` and `fbp` values
- The page URL and a timestamp

## One page for every ad

Every Vietnam ad lands on the same page. The welcome screen has:

- **Headline:** "The Vietnam trip travellers are talking about."
- **Photo:** the Golden Bridge.
- **The four promises.**
- **Price and rating bar.**
- **Button:** "Get my Vietnam plan". On phones it is full-width and taller (66px), with "1,600+ reviews on Google" underneath.

On 31 Oct the owner removed the "900+ people asked" kicker, the subheadline and the "Searched these?" strip.

**Tracking which ad sent the lead:** the page content doesn't change, but the link can still carry a tag. Use `?v=` with one of these values:

- `?v=brush`
- `?v=news`
- `?v=dontbook`
- `?v=search`
- `?v=warning`

`utm_content` also works if `v` is missing. The tag goes into the Sheet's "Ad" column and onto the Meta Pixel Lead event (`ad_version`). Untagged links show "default" in the Sheet and "not tagged" on the Pixel. The CRM message stays short, so it doesn't carry the tag.

## Welcome-screen pointers (31 Oct 2026)

The page shows four pointers. Each one answers a common complaint about other companies' Vietnam packages, and the owner confirmed on 31 Oct 2026 that all four are true on every trip:

| Pointer | Complaint it answers |
|---|---|
| **No surprise charges.** Every rupee listed before you pay. | Extra charges on the trip: luggage, minibar, cruise drinks, marked-up tours |
| **Exact hotel names** in writing. No "or similar". | Hotel swapped for a different property; vouchers refused before the trip |
| **Veg and Jain meals** arranged before you fly. | "No onion, no garlic" requests ignored; almost no veg food on cruises |
| **One WhatsApp contact** from booking to your flight home. | "No one ever replies" after payment; constant follow-ups |

The line under the button reads "9 quick questions". On 31 Oct the owner removed "Pay in parts" and "International flights extra" from it. The flights note is still in the budget question ("Not counting international flights").

**Phones:** a sticky "Get my Vietnam plan" bar appears at the bottom of the welcome screen whenever the main button is scrolled out of view. It hides on the question screens and on desktop.

## Tracking: Google Tag Manager (from 1 Nov 2026)

The pages contain **no pixel code**. Everything runs in Google Tag Manager container **GTM-TTXFHSF9** (account "Glabol India", container "glabol.com"), the same container the Kashmir and Himachal pages use. The pages only push dataLayer events.

| dataLayer event | Pushed when | What fires in GTM |
|---|---|---|
| (page load) | Any page | Meta Pixel – Base (website pixel 4126422144254829, PageView), Meta - CTWA CRM Base (Vietnam) (Glabol CTWA – CRM 963901896777793, PageView), GA4 page_view, Google Ads tag and remarketing |
| `form_start` | First tap on "Get my Vietnam plan" | Meta - FormStart (Vietnam) |
| `whatsapp_click` (`wa_location`) | Any WhatsApp button | Meta - Contact WhatsApp (Vietnam). The container's own "Click URL contains wa.me" link trigger also fires GA4 watsapp_click and the Google Ads outbound click. |
| `lead_form_submit` (`lead_id`, `user_data.phone_number`, `lead_score`, `ad_version`) | Thank-you page, once per lead | Meta Pixel – Lead (goes to both datasets), GA4 generate_lead, Google Ads user-provided data |
| `thank_you_page_view` (`lead_id`, `transaction_id`) | Thank-you page, once per lead | Google Ads conversion |

**Vietnam-only GTM items** (added 1 Nov 2026). Each one checks Page Hostname equals vietnam-trip.glabol.com:

- Triggers: "VN - Page View (vietnam-trip)", "VN - CE form_start", "VN - CE whatsapp_click".
- Tags:
  - **"Meta - CTWA CRM Base (Vietnam)"**: inits 963901896777793 and sends its PageView with `trackSingle`. It fires on Page View, after the container's Meta Pixel – Base, which fires on Initialization. That way the Lead, FormStart and Contact that follow go to both datasets.
  - **"Meta - FormStart (Vietnam)"**
  - **"Meta - Contact WhatsApp (Vietnam)"**

**Advanced matching:** the form saves `bk_lead` (`{ id, firstName, phoneDigits }`) in sessionStorage, in the same format as the Kashmir and Himachal pages. Both Meta base tags read it on thank-you pages.

**Click ID (fbclid):** when the link has `fbclid`, the page sets the `_fbc` cookie (`fb.1.<ms>.<fbclid>`, on .glabol.com, 90 days) unless the pixel already did. The CRM gets `fbclid`/`fbc` (see Leads), and so does the Sheet.

## Thank-you page

`thank-you/index.html` is its own page, with the same design as the old in-page thank-you screen: name, trip summary, review and a WhatsApp button pre-filled with their details.

**How the visitor gets there:**

- Once the lead is in, the form sends the visitor to `thank-you/?eid=<event ID>&v=<ad tag>`.
- That happens as soon as the CRM has the lead. If the CRM failed all 3 tries, it happens once the Sheet has the lead.
- The visitor never leaves while the CRM is still trying.

**What the thank-you page pushes.** It pushes `lead_form_submit` and `thank_you_page_view` once per event ID. Pushed IDs are kept in localStorage `glabol_vn_fired`. A reload, the back button, or opening /thank-you/ directly pushes nothing, so to test the Lead, submit the form.

**What the link carries.** Only the event ID and the ad tag are in the link. The name, summary and WhatsApp text are passed in sessionStorage (`glabol_vn_lead`).

**Custom conversion idea:** event Lead, URL contains `vietnam-trip.glabol.com/thank-you`. In the Glabol CTWA – CRM dataset, this leaves out the CRM's own server "Lead" events.

## WhatsApp

- **Topbar:** a WhatsApp chip, icon-only on phones.
- **Welcome screen:** "Prefer WhatsApp? Chat with us" under the main button.
- **Thank-you screen:** "Chat with us on WhatsApp" replaces "View website". The message is pre-filled with the visitor's name, travel month and group size.

All three open `wa.me/919203405171`.

## Leads

Every submission is posted to the Glabol CRM (`crm.glabol.com`), the same way the Kashmir and Himachal pages do it. The page sends JSON with an `x-api-key` header, with these fields:

- `name` and `phone` (+91XXXXXXXXXX)
- `email`, left empty
- `destination`: "Vietnam"
- `host`
- `source`: Google Ads, Meta Ads or Website
- `fbclid` and `fbc` (Meta click ID), only when the visitor came from a Meta ad. If the CRM refuses that try for any reason, the next tries leave them out, so the extra fields can never cost a lead. Whether the CRM keeps them depends on the CRM.
- `message`: the same short line as the Kashmir and Himachal pages, at most 86 characters, for example "Interested in Vietnam package. Travel month: Dec 2026. Travellers: 2."

**Why the message is short.** On 31 Oct 2026 the CRM refused a 235-character message with HTTP 500 "Data too long for column 'source_detail' at row 1". Messages of about 100 characters go through. The full answers are in the Google Sheet. If the CRM developer widens `source_detail` (to TEXT, or VARCHAR(1000)), more detail can go in the message.

**Retries.** The page tries the CRM up to 3 times, 1.5 s and 4 s apart. It retries when the CRM is down, slow (no reply in 8 s), busy (5xx, 429) or unreachable. A 4xx reply such as a bad key won't change on a retry, so the page stops there and logs the error in the browser console.

**The CRM and the Sheet are separate.** The page posts to each one directly, at the same time. Neither waits for the other, nothing is passed between them, and the Sheet script never talks to the CRM.

**What the visitor sees:**

- They reach the thank-you screen as soon as the CRM has the lead.
- If the CRM is slow, they reach it after 12 seconds once the Sheet has the lead. The CRM tries carry on while the thank-you screen is open.
- If neither destination gets the lead, they're asked to tap again. If that fails too, they're let through and the lead is logged in the browser console.

The CRM accepts requests only from `*.glabol.com` pages, so a local test copy can't reach it.

Leads also go to the Google Sheet when `SHEET_URL` is set (URL-encoded POST, `no-cors`). `WEBHOOK_URL` remains an optional third destination for the full JSON payload.


## Google test page: /lp2/ (6 Dec 2026)

`https://vietnam-trip.glabol.com/lp2/` is a separate page for the Google Search test campaign. The Meta form page at the root (`/`) and `/thank-you/` are unchanged.

- Built from the Dubai Google test page (dubai.glabol.com/?lp=2): hero with the form on the first screen (name + mobile), subheadline "Start planning your Vietnam trip with a local travel specialist", button "Plan my Vietnam Trip", no "Free quote" badge, WhatsApp buttons that ask for name + mobile first, one popup per visit (30 s or after the places section), four real Vietnam Google reviews, the owner-confirmed promises (exact hotel names in writing, veg and Jain meals, one WhatsApp contact), price "starts @ ₹40,999/- per person, international flights not included". No Hanoi, Da Nang or trip length, and no cost-breakdown or pay-in-parts claims (owner, 3 Dec 2026).
- Headline follows the search keyword (`kw`): "Vietnam Packages from India" for city/India searches, "Vietnam Honeymoon & Couple Packages", "Vietnam Family Packages", otherwise "Vietnam Tour Packages".
- Leads go to the Glabol CRM and the "Glabol Vietnam Leads" sheet like the root page. In the sheet, **Ad** = `Google LP2 hero`, `Google LP2 popup`, `Google LP2 popup (whatsapp)` or `Google LP2 popup (auto)`; **Content** = `kw: <search keyword>`; **Page** has the full link with the click ID. The thank-you answers (month, travellers, budget fit, timeline, call time) go to the CRM, because this sheet's script has no update path.
- Tracking: the page pushes `lead_form_submit` (with the phone for enhanced conversions) and `thank_you_page_view` on the page itself after the CRM accepts the lead, the same events the GTM container already uses (Google Ads "Submit lead form", GA4 generate_lead, Meta Lead).
- Test without sending anything: add `?nosend=1` (GTM doesn't load, no CRM or sheet post).
- Photos in `lp2/img/` are compressed copies of `assets/`. `noindex` keeps the page out of Google search results.

## Hosting: vietnam-trip.glabol.com

This uses the same setup as kashmir.glabol.com and himachal.glabol.com:

1. **GitHub Pages:** go to Settings → Pages → Deploy from a branch, then `main` / root. The `CNAME` file sets the custom domain, vietnam-trip.glabol.com.
2. **Cloudflare DNS:** add a CNAME record `vietnam-trip` → `burhanscalemyads-byte.github.io`, proxied.

Every push to `main` goes live in about a minute. GitHub Pages serves every file in the repo publicly; nothing here is secret beyond the CRM key, which is visible in any browser-side page anyway.

When you link the page from Meta ads, set **Website URL** to `https://vietnam-trip.glabol.com/?v=<ad tag>`. Then put this in the ad's **URL parameters** (Ad level → Tracking):

```
utm_source=facebook&utm_medium=paid_social&utm_campaign={{campaign.name}}&utm_term={{adset.name}}&utm_content={{ad.name}}&utm_id={{campaign.id}}&campaign_id={{campaign.id}}&adset_id={{adset.id}}&ad_id={{ad.id}}&placement={{placement}}
```

**Where the values go:**

- **Sheet:** campaign_id, adset_id and ad_id land in the Campaign ID, Adset ID and Ad ID columns. The UTMs go in Source, Medium, Campaign and Content. Placement shows in the Page URL.
- **CRM:** the first try also sends `campaign_id`/`campaignId`, `adset_id`/`adsetId`, `ad_id`/`adId`, `utm_source`, `utm_campaign`, `fbclid` and `fbc`. If the CRM refuses them, it gets only the usual fields on the next try.
- **GA4:** it reads `utm_id` as the campaign ID.
