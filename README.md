# Valmo — Captain Self-Serve Onboarding Prototype

A clickable prototype of Valmo's captain self-serve onboarding, covering **two roles with
two different journeys**: the existing **LM Captain** flow (9 phases, as designed) and the
new **FM Captain** flow (7 phases, which diverges after role selection).

Everything is one file. Open `index.html` in a browser — no build step, no server. All CSS
and JS are inline, Leaflet 1.9.4 (BSD-2-Clause) is inlined for the maps, and the Valmo logo is
embedded as a data URI. The one thing fetched is the map tiles from OpenStreetMap, so the maps
need an internet connection.

```bash
open index.html
```

**Design source:** Figma file
[`Self-serve captain onboarding`](https://www.figma.com/design/T6DMr5qro6WZS908w41Qc9/Self-serve-captain-onboarding)
— page *First time user flows* (`0:1`, 58 captain-facing onboarding frames), page
*Logged-in · Profile & Hubs* (`96:2`, 17 frames) and page *Admin Panels · Onboarding
Approvals* (`109:2`). Colours, spacing, typography and
component styling are taken from the frames themselves rather than approximated.

**Panel DS v1.** The Product Designer's design-system pass is applied on top: the
`Mier B02` typeface leads the font stack (it shows where the font is installed, and falls
back to Inter elsewhere), body text is 13/20, type runs 10 · 11 · 12 · 13 · 15 · 17 · 21,
spacing sits on a 4px grid, radii are 4 · 8 · 12 · 16 · 24, and the colour tokens are
merged into fewer shared ones. Back is a chevron beside the section title, Edit buttons
carry a pen icon, and the captain-facing copy is rewritten in plainer words. Personal details
asks for Terms & Conditions and Privacy Policy consent before Continue. Fields are checked as
the captain leaves them (name, phones, email, Aadhaar, PAN, bank, GSTIN, hub address, area,
manpower), with format rules such as a mobile starting 6 to 9, no PO Box address and whole
numbers for area and manpower. Checks only a real service can answer (Aadhaar in use or under
18, PAN name or Aadhaar link, IFSC, NRE/NRO, the ₹1 check, GSTIN status) are armed from
**Simulate a check result** in the backend panel. By product decision the revision leaves
the OTP flows, the pincode rules and the demo Aadhaar as they were, and turns no PAN away
for its type.

---

## Running it

| | |
|---|---|
| Open the prototype | `open index.html` |
| Run the tests | `npm install && npm test` |

Demo OTP is `000000` everywhere (login, email verification, DigiLocker).

Progress is persisted to `localStorage` under `valmo.captain.onboarding.v1`. Use
**Reset entire demo** in the dev panel to clear it.

---

## The two flows

### Shared entry

Login (phone) → OTP (6 cells, resend countdown, lockout after 3 wrong attempts) → role
selection.

The role selection screen splits roles into **Active** and **Inactive** sections. Each role
carries its own onboarding state, so a role in flight shows *Continue onboarding* with its
step number, and a completed role moves up to *Active roles*. **⇄ Switch role** in the rail
returns you to the picker mid-flow and resumes exactly where you left off.

### Logging in

The dev panel's **Log in as** switch on the login screen decides which journey you get:

- **New captain · no hubs yet** → role selection → full onboarding, as designed.
- **Sample captain** → pick any of the Area Manager's eleven sample captains and sign in as
  them, to see their bell and their side of the flows.
- **Existing captain · 4 hubs** → straight into the **Captain Hub**, with the hubs from
  `HB-01` already seeded — three LM hubs (two active, one inactive) and one live FM hub,
  **KDG · Kudlu Gate Hub**, on its seventh rate card version, for the Area Manager to update.

Onboarding always ends by creating a hub the captain then owns, so a new captain who
completes a flow lands in the same Captain Hub with one hub.

**Switching who signs in keeps what the others did.** Signing in as the Area Manager does
not re-seed over a hub edit the captain just sent, and signing back in as the existing
captain does not re-seed over the Area Manager's decision — so the captain ↔ Area Manager
round trips below can be walked through the login switch. **Reset entire demo** starts over.

### LM Captain — 9 phases

```
Personal details → KYC → Hub details → Background verification → Cluster Head review
→ Security deposit → Area Manager verification → Agreements → Activation
```

### FM Captain — 7 phases

```
Personal details → KYC → Hub details → Background verification → Cluster Head review
→ Agreements → Activation
```

**Hub details sits before background verification.** The facility is described up front, so
everything downstream has something to work from — in particular the Area Manager's survey
and, for FM, the hub categorisation that sets the rate ceiling at Cluster Head review.

Two things follow from the order, and both are handled rather than left to break:

- **An Area Manager rejection still returns to the Area Manager.** Hub details is now early
  in the flow, so reopening it from an AM rejection and resubmitting jumps straight back to
  the AM instead of walking the captain forward through background verification, Cluster
  Head review and the deposit a second time.
- **Continue-button labels are derived from the phase list**, not hardcoded, so reordering
  phases cannot leave a button pointing at the wrong screen. Each phase carries an explicit
  mid-sentence name (`lc`) because lowercasing the title produced *"cluster Head review"*
  and *"area Manager verification"*. The one exception is the button after Cluster Head
  approval, which just says *Continue*, so neither flow points the captain at a security
  deposit from there.

The shared phases reuse the same screens and components. The differences below are
deliberate product decisions, not gaps in the build.

---

## FM-specific decisions

**1. No security deposit phase.** FM hubs don't take one.

**2. No standalone Area Manager phase in the captain flow.** The AM does the work — infra
check, carting design, hub type and the rate card — on their own console in the admin panel,
which this prototype builds. It is not a step the captain waits on as its own screen.

### KYC is one record at a time

Both roles walk KYC as a sequence, matching `KYC-01`…`KYC-14`: **Aadhaar → PAN → bank →
GST**, each on its own card, with a confirmation screen between them rather than one long
scrollable form. The Aadhaar confirmation shows the record fetched from Aadhaar (name, date
of birth, address). The bank step asks only for the account number and IFSC — there is no
*account holder name* field on it; the name the penny-drop returns is shown on the bank
confirmation afterwards. For LM, GST is a two-way radio where the GSTIN field appears only once
*GST registered* is chosen; FM goes straight to the GSTIN (see below). The final card
(`KYC-14`) summarises all four, and each row there can be reopened and redone individually.

**3. KYC differs in four ways.**

| | LM | FM |
|---|---|---|
| GST | Optional toggle — *Non-GST* is a valid, complete answer | **Expected.** GSTIN field straight away; no Non-GST option. *Don't have GST?* is a deliberate path the Area Manager approves |
| MSME registration certificate | — | **Optional upload** |
| Cancelled cheque | Optional upload | **Not collected** — the ₹1 penny-drop already proves the account |
| Continue enabled when | Aadhaar + PAN + bank + GST status | Aadhaar + PAN + bank + a verified GSTIN, or a no-GST declaration |

**FM without GST is deliberate, and the Area Manager approves it.** The FM GST card shows
the GSTIN field and, under it, a *Don't have GST?* link — there is no Non-GST option to pick.
The link opens a declaration: a reason (*turnover below the GST threshold*, *applied, GSTIN
not issued yet*, or *other*) and a confirmation tick, both required. Submitted, KYC
completes with *No GST · Awaiting Area Manager approval* and the captain carries on. The
Area Manager decides it on the infra check (*11. Continuing without GST*, Approve or Decline)
— the infra check can't continue until they do. On the captain's side the review shows the
AM considering it, and the hub type can't be set until it's decided. Approved, the hub goes
live without GST and the approval stays on the hub's record. Declined, the captain is asked
for a GSTIN on the review screen, checked exactly as on KYC, and the review carries on once
it verifies. Verifying a GSTIN at any point (reopening GST on the KYC summary, say) drops the
declaration. An existing captain adding an FM hub gets the same *Don't have GST for this
hub?* link in place of the old disabled Non-GST row.

MSME is collected for FM but does not gate anything: the block is labelled *Optional*, GST
is the only starred requirement, and the summary records the certificate as *Not provided*
rather than claiming an upload that never happened. Because the required items can complete
without it, the card flips to its summary while MSME is still outstanding — so the upload
stays available there too, otherwise it could never be attached at all. It is likewise not
carried over when adding a second hub, since there may be nothing to carry.

**4. Hub category and its rate ceiling are never shown to an FM captain.** Not at Cluster
Head review, not in the application summary, not in the rail's phase label, not on
agreements — and not the words *ceiling*, *benchmark* or *hub category* anywhere in the FM
captain flow, which a test sweeps every screen to enforce. The captain sees the slab bands
and the touchpoint rate; the classification that produced them, and the threshold it sets,
stay internal.

The same applies to the desks. A card raised above ceiling tells the captain only that it
*needs one more sign-off*, and does not name the desk deciding it. A rejection at either
desk tells the captain the Area Manager is revising the card — no reason, no desk, and not
the word *rejected*. A Central Admin approval reads simply *your request and rate card were
approved*. The Cluster Head stays the captain's only named contact throughout.

**5. The rate card is approved against ceilings for the hub type and city, and the
touchpoint is fixed.** Both come from the FM hub rate card sheet.

The **touchpoint rate is fixed per hub type**, and for Standalone and Mall hubs per city. No one
prices it, the Area Manager included. It's shown read-only wherever a card is made
(onboarding, an update, a bulk update) and changes only with the hub type or BizFin's city
rates. The sheet gives every city its hub type's rate:

| Hub type | Touchpoint (₹/touchpoint) |
|---|---|
| Standalone (mini-hub) | 6.00 |
| Standalone | 5.00 |
| LM-as-FM | 6.00 |
| Mall hub | 2.00 |
| SAH (seller as hub) | 0.00 |

**Every slab has its own ceiling.** The sheet has six 2,500-order columns (0–2,500 up to above
12,500), and each slab starts on the ceiling of the column its first order falls in, so a
ceiling can step down from slab to slab. From then on BizFin sets each slab's ceiling in Slab
settings, and a new slab is never saved without one. Every hub type has an **All cities**
default and can have ceilings for any **city** on its own; in a city, **whichever was set last
applies**. The sheet's defaults count as set on 1 Oct and its city rows on 2 Oct, so the 256
Standalone and 194 Mall hub cities on the sheet start on their own rows (Mall matches
Standalone everywhere but Jalandhar and Chennai). The All cities default is the sheet's row
for the mini-hub, LM-as-FM (a flat 6.00, the sheet leaves it blank) and SAH, and for Standalone
and Mall hubs the lowest ceiling any city has (a flat 1.30). A city with none of its own,
including a new pincode, follows All cities, so the Area Manager always has ceilings to price
against. A card is above threshold if *any*
slab is over its own ceiling. Because the touchpoint is fixed, a hub type change that moves it
(Standalone → LM-as-FM, 5.00 → 6.00) is a rate change the captain has to agree to; one between
types that share it (mini-hub ↔ LM-as-FM) stays internal.

The chain, on both the captain side and the admin panel:

- The **Area Manager** sets the hub type and prices each slab; the touchpoint follows the type.
- **Within the ceilings**, the **Cluster Head** approves it.
- **Above any slab's ceiling**, the Cluster Head cannot settle it and raises it to **Central
  Admin**, which approves or rejects.
- A rejection at either desk sends the card **back to the Area Manager** to revise. It does
  not go to the captain.
- At onboarding the **Zonal Head approves nothing** — they monitor. Rate card *updates* to
  live hubs are different: there the ZH approves after the CH (see Rate card updates).

Neither case is annotated on the captain's screen: the card is shown as plain figures,
because the ceiling it is measured against is not something the captain is shown. The
ceiling table above describes internal behaviour and the dev panel, not anything the
captain reads.

**Combined is the only payout type.** The captain is paid the slab rate for their order
volume plus the touchpoint rate, on one payout line — which is what the blurb under the
card says. There is no blended per-shipment figure, and no Split mode: the admin panel's
payout select offers *Split (not available yet)* disabled, and nothing in the captain flow
offers it at all.

**6. Hub details submission does not generate a hub code for FM.** It confirms submission
and tells the captain the code is finalised later. (LM still mints its hub code at submit.)

**7. Activation differs.**

- **No Oracle vendor ID.** An internal **Partner ID** is created instead, and auto-payouts
  key off that.
- Fan-out is: *Design & hub-code mapping → Partner ID → Captain Service → UMS → Agreement
  store → Payout profile*.
- **Design & hub-code mapping** is a passive checklist item standing in for work done by a
  separate system fed by the AM's survey.
- **The FM hub code is generated when that checklist item completes** — not at hub details.

**8. The Area Manager can reject an application outright.** While an FM application is with
the Area Manager at Cluster Head review (the no-GST review, picking the hub type, pricing the
rate card or revising it), they can reject it, and nothing more happens on it. The captain
sees only *Your application was rejected* and *Contact your Area Manager, Priya Sharma, on …
for any details*, with one button, **Acknowledged**. Acknowledging it closes the application:

- **Its details are deprecated.** The application is kept only as a record (`closedApps`) and
  everything entered on it is cleared from the captain, so a new application with the same
  Aadhaar, PAN, bank account, GSTIN or pincodes isn't caught as a duplicate of it.
- **A new captain goes back to picking a role.** The role picker says the application was
  rejected, and a new one starts from personal details with a new request ID.
- **A live captain adding a hub goes back to My Hubs.** The in-progress hub goes, with a note
  that it was rejected; their account and live hubs are untouched.

The LM flow keeps its own Area Manager step and two-strike rule (below).

**9. Seller-to-hub mapping is out of scope** and appears nowhere in the flow. It's handled
by a different system. (The *SAH — seller as hub* category name is unrelated; that's a hub
classification, not a mapping feature.)

### Shared behaviour worth calling out

**Pincodes live on hub details, and are never checked.** They used to sit on personal
details, which now asks only about the person (name, email, alternate phone). There is no
serviceability check: the hub's own pincode is typed straight into the **Hub pincode** field
after the map link — any well-formed 6-digit pincode is taken, with the city and the map pin
checked against it at once — and the **pincodes this hub will service** are listed between
the hub area / estimated manpower row and max vehicle size. Both are needed to submit: the
hub's pincode, and at least one to service. The two are separate — typing the hub pincode
doesn't add it to the list. The submitted summary lists the pincodes serviced. An existing
captain adding a hub enters them too, which they previously never did. An older save that kept
pincodes on personal details is migrated onto hub details on load. The Area Manager's edit of
a live hub's pincode likewise checks only its format.

**Pincodes to service take a pasted list.** Rather than adding one at a time, a captain
can type or paste several — separated by commas, semicolons, slashes or whitespace — and
they are added in one action. Pasting a separated list adds it immediately without pressing
*Add*. Partial success is the normal case and is reported by reason, for example
*"Added 3. Skipped 1 not a valid pincode (notapin); 1 already added."* — shown in amber
rather than red, because some entries did land. The 5-pincode cap still holds.

**The first three phases can be stepped back through.** Personal details, KYC and hub
details all carry a *← Back* control naming the page it returns to, and captured values are
still there and still editable. A verified KYC item is reopened individually — *Edit KYC
details* brings the blocks back, and *Edit* on any one of them clears just that item's
verified flag while keeping its values, so the form prefills and Continue re-gates until it
is verified again. A submitted hub can be reopened the same way. Back stops at hub details:
past that the flow has handed off to background checks and Cluster Head review, so there is
nothing the captain can usefully edit.

**Hub details captures the facility spec**, for both roles:

| Field | Validation |
|---|---|
| Area of the hub (sq ft) | integer, 100–1,000,000 |
| Estimated manpower | integer, 1–5,000 |
| Max vehicle size the location can accommodate | one of the 24 listed types |

All three are required to submit, and they appear in the submitted summary alongside the
address. There is **no location photo**: hub details takes the map pin and nothing else, and
an older save that still carries a photo drops it on load. For FM these are the inputs that
feed the Area Manager's survey and, through it, the hub categorisation that sets the
benchmark ceiling.

Vehicle size is **one input**: the captain picks only the largest vehicle the hub can take,
and everything smaller is assumed to fit. The field stays one row tall and opens a panel on
click — a search box over a list ordered smallest capacity first, each row showing its rated
tonnage. Picking a row sets the max and closes the panel; there is nothing else to tick.

The "and all smaller" rule is made visible rather than left implied. The chosen row is
marked **max**, every row below it is tinted and marked **fits**, and rows above show only
their tonnage — so the cut-off is legible at a glance. The footer and hint state the count
(*"13 smaller types also fit"*), and the submitted summary records both the max and how
many smaller types it covers.

**Capacity order comes from the supplied list, not from parsing tonnage.** The order settles
cases tonnage alone cannot — `3.5MT_4W` ranks below `3.5MT_14FT`, and `6MT_4W_TataAce` above
`5MT_17FT` — so a type's index in `VEHICLE_TYPES` *is* its capacity rank (`vehicleRank`),
and `impliedVehicles` / `smallerThan` slice from it. An earlier saved multi-select collapses
to its largest entry on load.

The dropdown panel is patched in place rather than re-rendered — the same reason the OTP
countdown is: a full `render()` would replace the search input and drop focus mid-typing.

> **On the vehicle list:** the supplied list had 25 entries, two of which —
> `0.8MT_4W_TataAce` and `0.8MT_4W _TataAce` — are the same vehicle, the second carrying a
> stray space before the underscore. `dedupeVehicles()` collapses them on normalised
> whitespace and keeps the clean spelling, so the dropdown shows 24 distinct options rather
> than two that look identical. The raw list is kept in `VEHICLE_TYPES_RAW` so the
> collapsing stays visible and testable; if that second entry is genuinely a separate
> vehicle, correct it there.

**The pin is dropped on a map, or read from a pasted link, and checked against the hub's
pincode.** The map under the Google Maps link field can be tapped: a tap drops the pin there,
and the pin can be dragged. Either way the field fills with a Maps link built from the
coordinates (`https://maps.google.com/?q=12.90834,77.60419`, to five decimal places) and the
latitude and longitude show under the map. A pasted link works too: the coordinates are read
out of it — `?q=lat,lng`, `/@lat,lng,zoom`, a place link's `!3d…!4d…` pin (which wins over
where the map was scrolled), and `/place|search|dir/lat,lng` — and the pin moves there, with
the map following it. Before there is a pin, the map opens on the hub's pincode, or on one
the captain has mentioned, or on central Bengaluru. The pin is navy until there is a
pincode to check it against, then green inside it and red outside:

| Pin | Result |
|---|---|
| Nearest the hub's pincode and within 4 km of its centre | ✓ *Inside 560076 · BTM Layout* |
| Nearer another pincode | ✗ *This pin is in 560034 (Koramangala), not the hub's pincode 560076.* |
| More than 4 km from the pincode's area | ✗ names the distance |
| Outside India, or impossible coordinates | ✗ |
| A short `maps.app.goo.gl` share link | ✓ accepted as it is — it opens in Google Maps; it has no coordinates in it, so it isn't shown or pincode-checked here, and the map offers a tap instead |
| A text search with no pin | ✗ asks for a link with the hub pinned |
| No pincode picked yet | previewed, checked once one is picked |

The check runs live once a link has coordinates (a half-typed link is left alone until the
field is left) and on every tap or drag, and it blocks submit with the same message. The map
is never redrawn while it is used: its pin moves in place, so the field keeps focus and the
map keeps its view, and a re-render puts the map back where it was left. Reverse geocoding
is **simulated** from pincode centroids (`PIN_AREAS`) so the prototype stays self-contained.

The map is **Leaflet over OpenStreetMap tiles**, because Google's keyless embed can show a
pin but can't say where someone tapped, and its JavaScript API needs a key. A real build
uses the Google Maps SDK. The tiles come from the OpenStreetMap Germany server
(`tile.openstreetmap.de`) because `tile.openstreetmap.org` refuses a page opened straight
from disk, which sends no referrer; openstreetmap.org takes over if the first server keeps
failing. Leaflet is inlined in the page; without it (the test harness strips it), the pin
shows on Google's embed instead and can't be tapped.
The same map is used wherever a pin is set: hub details, the captain's **Edit hub details**,
the Area Manager's pin correction and the Area Manager's live-hub edit. Where a pin is only
shown (View hub, a hub edit under review) the map can be moved around but the pin can't.

**A failed backend call says why, and resumes from the same step.** Every call a captain
makes can fail the way the real service would — the email code, DigiLocker/UIDAI (at the
OTP send or the fetch after it), the Income Tax PAN service, the bank's penny-drop, the GST
portal, the background-check partner, and each activation
system. The notice names what didn't go through, **the service's reason**, an error code
with a reference and time for Support, and that nothing entered is lost. The card's own
button becomes **Resume verification** (or *Resume*, *Resume check*, *Resume activation*)
and re-runs the same call with the details already entered.

The failure is saved with the application. After **Save & Exit** the role card says which
step is waiting and offers **Resume onboarding**, and an existing captain's hub
mid-onboarding is listed under *Onboarding in progress* with the reason. A resumed
activation carries on from the system that failed rather than re-running the ones that
finished. The dev panel arms a failure — timeout (504) or service down (503) — for the next
call on the step the captain is on; background verification and activation fail in place.

**GSTINs are verified, and the registered name matched to the bank account.** The KYC GST
step, **Manage GSTIN** on an existing hub and a new GSTIN on *Add new hub* all run the same
check: the GSTIN's format (state code, PAN, entity number, `Z`, check character — no longer
just *15 characters*), a lookup on the GST portal (which can fail and be resumed like any
call), the registration's status, and then a **fuzzy match** of its legal and trade names
against the **bank account holder** — the name the penny-drop returned, not the profile
name. On Manage GSTIN the portal's record and the name check are shown for the captain to
save; nothing is applied on its own.

The match ignores case, punctuation, word order, honorifics (*Mr*, *Shri*, *Smt*…) and
legal-form words (*M/s*, *Pvt*, *Ltd*, *LLP*…). Each word of the shorter name pairs with its
closest word in the other — exactly, as an initial (a weak match), or by Jaro-Winkler for
spelling slips — and missing or extra words count against it:

| Score | Result | Examples against *Karan Verma* |
|---|---|---|
| ≥ 95% | **Matches** | *KARAN VERMA*, *VERMA KARAN*, *Mr. Karan Verma*, *KARAN VERMAA* |
| 78–95% | **Similar — accepted**, and labelled so | *VERMA KARAN KUMAR*, *K VERMA*, *KIRAN VERMA* |
| < 78% | **Refused**, both names shown side by side | *KARAN SHARMA*, *KARAN*, *SHREE GANESH TRANSPORT CO* |

The GST portal is **simulated**. A GSTIN carries its holder's PAN in characters 3–12, so a
GSTIN on the captain's own PAN resolves to their proprietorship in their verified name, and
the dev panel lists demo records for the other outcomes:

| GSTIN | Record | Against *Karan Verma* |
|---|---|---|
| `29ABCDE1234F1Z5` | KARAN VERMA · Proprietorship | match |
| `29ZZZZZ9999Z1Z9` | VERMA KARAN KUMAR · Proprietorship | similar (80%) |
| `29AAJFS4321M1ZQ` | SHREE GANESH TRANSPORT CO · Partnership | refused |
| `29AAGCV7788L1Z2` | VERMA FREIGHT PRIVATE LIMITED | cancelled 31 Mar 2025 — refused |
| any other PAN | — | not registered — refused |

### LM behaviour worth calling out

- **Area Manager two-strike rule** — one rejection sends the captain back to reconfirm hub
  details; a second rejection auto-escalates the case to the Cluster Head, and it leaves
  the AM entirely.
- **Agreements** — the accept checkbox stays disabled until the service agreement has been
  scrolled to the end. Rate card and service agreement are accepted separately and stored
  separately for audit.
- **Activation** fans out to VLS, OpsTech, Captain Service, UMS, Agreement store and Payout
  profile, with the Oracle vendor ID created via VLS.

---

## Captain Hub — the logged-in area

Figma page `96:2`. A separate surface from onboarding: 1280-wide with its own dark sidebar
(Valmo Support, Home, Payments, Loss Management, Incentive Center), a user card showing the
active hub code, and Log Out pinned to the bottom.

**My Profile › Personal Details** (`PR-01`) shows the KYC record — masked Aadhaar and PAN —
stated as captain-level and *shared across all your hubs*, plus the payout bank account.
Changing the bank account runs the full designed journey (`PR-02`…`PR-08`): OTP challenge →
wrong code → lockout after three → new account form with account/IFSC/holder validation →
₹1 penny-drop → failure → retry → updated. The penny-drop outcome is a dev-panel action.

**My Profile › My Hubs** (`HB-01`) lists the hubs the captain owns, grouped Active /
Onboarding in progress / Inactive. Each hub carries its own code, address, role and **its
own GST registration** — one hub can be GST-registered while another is Non-GST. Per-hub
GSTIN management is the designed flow (`HB-02`…`HB-06`): add, update, reject an invalid
GSTIN, and remove behind a confirmation — and adding or updating one now **verifies** it
with the GST portal and the bank-name match before it can be saved (see above).

A hub an existing captain is still onboarding is listed under *Onboarding in progress* with
**Resume onboarding**, and with the reason when a backend call failed on it.

**Edit hub details** on any active hub asks the Area Manager to change its address,
pincode, map link or area. The form starts from the hub's current values; a changed
pincode must be one VALMO serves (a hub keeping its own pincode is fine), the map pin is
checked against the pincode being asked for with the same live preview as onboarding, the
area is range-checked, and an unchanged form isn't sent. The hub keeps running on its
current details while the request waits — the card says so, one request per hub at a time
— and afterwards the card says which way it went, with the Area Manager's reason on a
rejection, until dismissed.

**The bell** sits at the top right of the Captain Hub, and of onboarding's top bar once the
captain runs hubs, with a count. It carries **rate card updates to agree to** — sent once the
Cluster Head, or BizFin, has approved them — decided hub edits, and **changes the Area Manager made
directly**: a map pin corrected on the captain's own onboarding request, or a live hub's
address, coordinates or max vehicle size. Those need nothing from the captain — the note opens
My Hubs, where the hub card says what changed until it is dismissed. A hub type change is
never notified; the captain only hears of rates.

**Every FM hub card has a Rate card section**: a table of the five slabs with their order
bands and rates, then the touchpoint rate, and the day the card took effect. An update waiting
for the captain shows beneath it as *Updated rates to agree*, with **Review and agree**; one
already agreed for a later day shows as *New rates from …*, in full. **View historic rate card
updates** opens every card the hub has had, newest first and **five to a page**, each with the
dates it applied, the day the captain agreed to it, and whether it is in force, upcoming or
past.

**The captain agrees to every rate card update.** (This replaces the publish-and-notify
approach agreed with Legal, which is no longer being taken.) *Review and agree* — from the
bell, which is also sent by SMS and email, or from the hub card — shows the current card beside
the updated one and the day it would apply, then the legal **terms and conditions** of the rate
card agreement (*Rate card terms v1*, a draft for Legal to replace). Ticking both *I have read
the updated rate card and agree to it* and *I have read and accept the terms and conditions*
opens **Agree to updated rate card**; nothing applies until then, and the terms version
accepted is kept with the update. Questions go
to the Area Manager by phone; there is no decline. Changes stay **prospective only**: an
update applies from its day, or from the day the captain agrees if that's later — never
before. The onboarding agreement says the same: a revised rate card applies only once the
captain agrees to it.

**Add new hub** (`HB-07`) asks how the new hub is registered for GST — reuse an
already-verified GSTIN, continue as Non-GST (LM only — FM gets *Don't have GST for this hub?*,
which the Area Manager approves), or verify a new one — then hands off into the
**original onboarding flow**.

**A Captain Hub bank change whose bank doesn't answer** pauses with the bank's reason and
**Resume verification**, which re-sends the same penny-drop — it is not reported as a failed
account.

Payments, Loss Management and Incentive Center are in the sidebar because the design has
them, but they are explicitly marked out of scope rather than faked.

### LM as FM: a live LM hub runs FM pickups too

My Hubs opens with a banner, styled on the Payments page banner in Figma, that invites the captain
to use their pilots for seller pickups and earn extra income. Every hub runs on its own track: one
hub's request never waits for, changes or cancels another's. There is only ever one banner, and it
carries the most urgent thing:

| Where the captain's LM hubs stand | Banner | Button |
|---|---|---|
| None has opted in | Earn more with FM pickups | Opt in for LM as FM |
| One is under review, being set up or live, others can opt in | Add FM pickups to another hub, with the number under review | Opt in another hub |
| One FM rate card to agree to, nothing else to do | Your FM rate card is ready | Review and agree (opens it) |
| Several to agree to | N FM rate cards are ready | Review and agree |
| Any to agree to, and others can opt in | The same, plus how many more can opt in | Go to LM as FM |
| Nothing to do | No banner; the hub cards show the status | |

**The banner is configured per hub** (`lmfmCfg` on the hub): on or not, and it runs for
`LMFM_BANNER_DAYS` days (30 here, a sample) from the day it is turned on, that day included. The
banner only ever speaks for hubs whose banner is on. For each hub:

| Banner config | Opt in | Review and agree |
|---|---|---|
| On, days still running | The My Hubs banner | The My Hubs banner |
| Days over, or turned off early | **Opt for LM as FM**, at the end of the hub's **Edit hub details**, which opens the same popup for that hub | A button on the hub card |
| Never enabled | Not offered | |

A request already sent carries on whatever the banner does. In the Captain Hub, Simulate backend has
an **LM as FM banner** group for each live LM hub: turn it on, end its days, or not enabled.

Apart from the single rate card, the button opens the **LM as FM** page: every live LM hub, grouped
by Needs your action, Opt in, In progress and Live. The captain ticks one or several hubs to opt in,
Non-GST hubs included, whatever the others are waiting for. A captain with a single LM hub skips this
page.

Opting in is then a popup over the page they are on, kept short on purpose: three value props (earn
up to the city's top LM as FM rate per shipment, use the pilots you already have, no change to your
LM work), **Listen in Hindi**, a video, and the three steps that follow. The rate card and the terms
wait for the consent step. One line says the Area Manager sets the final rates and they can be
lower. Sending needs no tick, since nothing is agreed to yet, and each hub goes as its own request.

Personal, KYC, hub and background details are already on file from the LM onboarding, so
nothing is asked again. The request goes to the Area Manager's desk like an onboarding
request, tagged **LM as FM**, with the hub's own code. Every request on the admin desks carries
a tag against its request ID, in the list and on the request: **New FM** for a new FM hub's
onboarding, **LM as FM** for a converting LM hub.

- **Infra check**: only what LM onboarding didn't check. Five hard gates: fire extinguisher,
  scanner / handheld devices, scan table, scan stand and power backup. CCTV, computer and internet,
  printer, address, vehicle access, the visit details, floor area and landmark are skipped
  (`LM_CHECKED`). Max vehicle size is an input the Area Manager fills in, not a review of a size
  the captain declared.
- **Carting design**: FMSC and FMCDs as usual. Onboarding type is disabled: it's not a new
  onboarding.
- **Rate card**: no hub type or payout type to pick. Both are fixed: LM as FM, Combined.

Then the Cluster Head, and BizFin above the ceiling, as for an onboarding request,
sends-back included. The Cluster Head's review is shorter than an onboarding's: the captain
already runs the hub, so there is no interview and no rating, only the read-only rate card and a
reason for sending it back. Once approved, the captain opens
**Review and agree**, also a popup, from the My Hubs banner or the LM as FM page, one hub at a time.
The hub card only shows the status, unless the hub's banner is off, when it has the button. The popup has the rate card the Area Manager set, a line with
the "up to" rate they were shown when they asked, four key terms starting with no change to LM work,
and the full terms behind **Read full terms**. FM is run by **Meesho Limited** and LM by **VTPL**,
two legal entities, so the FM terms are a separate consent with Meesho Limited, and the LM agreement
with VTPL doesn't change. There are two ticks, the rate card and the FM terms. Agreeing opens
**FM activation**, the same screen as FM onboarding's activation, with three
steps: **Hub profile update**, **Partner ID** and **Agreements** ("Your signed agreements are
saved."). The steps run one after another; a failure pauses activation at that step, and
**Resume activation** carries on from it. The hub card says whether activation is in progress
or paused, with **View activation** to open it, and the request shows the same steps to the
admins. What each step does behind the scenes is not shown to anyone: the hub profile update
covers the FM configurations in AutoDML and OpsTech and the FM carting design's fm-mm mapping;
the Partner ID is a new role ID for the captain's FM work.

An optional **FM training** card, linking to a YouTube video, is on the activation screen, on the
LM as FM page and in the go-live note on the hub card. It never holds up going live.

Placeholders until the real ones arrive: the Hindi audio (the button only switches on and off), the
YouTube link (`FM_VIDEO_URL`), and the key terms (`LMFM_KEY_TERMS`, for Legal to confirm).

Once activation finishes, the screen shows the hub's new Partner ID, and the hub is listed as
**LM + FM**, shows its FM rate card, takes rate card updates like any FM hub, and the captain
gets the go-live pointers (Manage Pickup vs Manage Reverse Pickup, bags kept apart, one
challan, convert the RHL trip). Migrating pending pickups and in-transit shipments, and the
dashboards, are left out.

The simulator stands in for every desk on an LM as FM request, both in the Captain Hub and
in the admin panel: the Area Manager (approve within or above the ceiling, or reject), the
Cluster Head (approve, raise to BizFin, or send back), BizFin (approve or send back), the
captain agreeing to the FM rate card, and FM activation (force a failure or success).

The Area Manager's desk also starts with two sample LM as FM requests from other captains'
live LM hubs, **LMFM-40112** (Whitefield, WHF) and **LMFM-40127** (Marathahalli, MRT), so the
AM's steps can be walked through without first opting in as a captain. Decide them in the
panel, or move them on from the simulator. A demo saved before they existed picks them up
on reload.

An Area Manager rejection tells the captain to contact their Area Manager for any details;
once they acknowledge it, the hub can ask again.

### How adding a hub re-enters onboarding

`HB-07` states that *"Your KYC and bank details carry over automatically"*, so a second hub
does not re-ask for them. The handoff creates a fresh onboarding draft for the chosen role,
copies the captain-level record into it (personal details, Aadhaar, PAN, bank, background
verification) and marks those phases complete, applies the GST choice, and drops the captain
into the same onboarding flow — same rail, same dev panel, same Area Manager / Cluster Head
/ Central Admin logic — starting at **hub details**, the first phase that is actually about
this hub. Carried-over phases are skipped rather than re-walked, so the captain is not shown
a background check they have already passed. On activation the finished hub joins My Hubs.

One note on that screen:

- **The button reads "Continue to hub details", matching the design.** That was not true
  when hub details sat later in the flow — starting there would have skipped Cluster Head
  review and left an FM hub with no category or rate ceiling. With hub details now ahead of
  background verification it is the correct first stop, so the design's own label is used.
- **Role choice is an addition.** `HB-07` assumes a single role context, but this prototype
  has two, so the screen asks which role the new hub is for. FM hubs have no Non-GST option;
  a captain without GST takes the deliberate *Don't have GST for this hub?* path instead — the
  same rule the onboarding KYC follows.

## Admin panel

Figma page `109:2`. The **Log in as** switch offers *Captain* or **Admin panel**; Admin opens
the panel picker from `panel-select`, with four consoles:

| Panel | |
|---|---|
| **Area Manager** | Infra hard-gate checklist and VLS field pre-check; map pin corrections; captains' **hub edits**; **rate card updates** |
| **Cluster Head** | Interview and the AM's rate card — approve within ceiling, raise above it, or send back; first approval on AM rate card and hub type updates on live hubs, on to the ZH |
| **Zonal Head** | Approves rate card updates after the CH; otherwise monitoring — AM and CH pendency |
| **FM Central Admin** | Three roles, picked in the backend simulator: **BizFin** (above-ceiling rate cards, onboarding and updates, and slab settings), **Design team** (carting design alignment) and **FM Central Ops** (AM and CH pendency across the network, acting on any AM or CH step, rate card updates with the CH, bulk rate updates, and proposing slab changes) |

Each console shares a shell — sidebar with the signed-in role and scope, admin breadcrumb,
SLA chip — over a request table with search and status filters, and stat tiles. Each row
carries the captain's phone under their name, and the search matches it however it is typed
— spaced as displayed, unspaced, with `+91`, or as a bare `91`-prefixed number — alongside
request ID, captain name and pincode. Opening a
request gives the full-page review: the AM infra checklist, the AM rate card, the CH review,
and BizFin's approval. Every review carries the read-only *Captain & hub context* card and an
SLA card.

### The rate card

Authored by the Area Manager; read-only for every desk downstream.

*Hub payout type* offers **Combined** and **Split**, with Split disabled — it is not
supported yet. The value is refused in state as well as disabled in the dropdown, so the
rule does not depend on the select to enforce it.

The rate card is **slab-based**: each slab takes an order-volume band and a single rate for
it — there is no separate forward and reverse rate — plus one **touchpoint rate** for the
hub, paid on top of the slab rate. **The slabs are set centrally, per hub type**: five by
default, in steps of 2,500 orders (0–2,500, 2,501–5,000, 5,001–7,500, 7,501–10,000 and
10,001 and above). The Area Manager prices them and cannot add, remove or move a band.
Submission needs a hub type **and** a rate for every slab; the touchpoint rate comes with the
hub type and can't be typed or changed. Each slab shows its own ceiling as it is typed and
flags the row if it goes over.

The **captain** sees the rate card only once it is final, approved by the Cluster Head or
BizFin: the same bands and the same touchpoint rate, labelled *Approved rate card* on the
Cluster Head screen and again on agreements. While it is still being reviewed, or waiting for
BizFin, the captain sees the status only. The hub category and the benchmark ceiling that
produced it stay internal.

### The AM infra checklist

Nine hard gates — CCTV, fire extinguisher, computer/laptop + internet, scanner/handheld
devices, scan table, scan stand, power backup, printer, address match — where **any failure
requires rejection**, as the design states.

The tenth item, **max vehicle size review**, is deliberately not a hard gate. It is a
pass/fail on the size the *captain* declared, and failing it means that declaration was
wrong — not that the facility is unfit. So a fail opens the **same vehicle dropdown the
captain uses** and the AM sets the correct size; once set, the review is settled and
approval opens. A failed review never forces rejection the way a hard gate does.

The captain's declared size and the AM's correction are stored separately, so it stays
visible that a correction happened — the context card shows the effective size with an
*AM updated* flag.

### The Area Manager corrects the map pin

The context card shows where the captain's pin is — linking to Google Maps — and warns when
it sits outside the request's pincode. For the **Area Manager** only, *Edit* opens the same
map and pincode check the captain's link went through — tap the map or drag the pin to move
it, or paste a link; saving applies the
correction straight to the request, tags the row **AM updated** with the date, and keeps
the captain's submission as it was. Nothing is sent back to the captain to verify: the
request's desk, status and infra checks are untouched. The captain is **notified** — on
their bell when it is the signed-in captain's own request (`OBD-78219` is Karan Verma's). Putting the captain's link back
clears the correction, other desks see the pin read-only, and Central Admin's design inputs
read their lat-long from the effective pin. `OBD-78240` is seeded with the captain's pin
dropped in Koramangala for its HSR Layout pincode, for the Area Manager to fix.

### Samples in every tab

Every tab of every admin panel opens on sample rows: the Area Manager's requests, hub edits
and rate card updates; the Cluster Head's requests, the AM's requests and updates to review;
the Zonal Head's AM and CH pendency; and Central Admin's own queue (`OBD-78263`, an
Electronic City mini-hub priced over its slab ceilings and raised by the Cluster Head), its design
approvals (`OBD-78240`'s carting design, sent for alignment), the AM and CH views and raised
updates — split across BizFin, the Design team and FM Central Ops. There is no *User mapping* tab on any panel, and Central has no *ZH requests* tab:
in the FM chain the Zonal Head approves nothing, so nothing ever waits with them.

### The Area Manager's portfolio

The Area Manager (Priya Sharma, *Bengaluru South & East*) holds **every hub under them**,
and both the Hub edits and Rate card updates tabs work over that list. Signing in to the
admin panel seeds **eleven sample FM hubs** run by eleven other captains — Koramangala, HSR
Layout, Indiranagar, Whitefield, Electronic City, Bommasandra, Bellandur, JP Nagar,
Marathahalli, Domlur and BTM Layout — each with a hub type, a map pin inside its pincode and
a rate card within its type's ceilings. The existing captain's own four hubs join
them once that captain has been loaded, for **fifteen**.

The samples come with work in flight, so each flow can be taken straight away: four hub
edits waiting for review (a move to a new unit, a map pin fix, extra area, and a relocation
from HSR Layout to BTM Layout), one approved and already live, one rejected; and rate card
updates at **every stage** — two with the Cluster Head (one re-typing Electronic City from
SAH to Standalone mini-hub), one above its ceilings with BizFin, one sent back to the
Area Manager, one approved and waiting for its captain to agree (Indiranagar), one agreed and
scheduled for next week (Marathahalli), and two agreed and in force (Whitefield and JP Nagar,
each now on its second version).

**The existing captain's bell has one of every notification** — five in all: a rate card
update to agree to on Kudlu Gate, Kudlu Gate's max vehicle size changed by the Area Manager, a
map pin the Area Manager corrected on their onboarding request (`OBD-78219`, which carries the
same correction on the admin side), a hub edit approved (Kudlu Gate's area) and one not approved
(Koramangala's address, with the reason). Each opens where it should: the update to agree, or
My Hubs, where the hub card says what changed until it is dismissed.

**Most sample captains have notifications too** — an Area Manager change to their hub, a decided
hub edit, or a rate card update to agree to (Whitefield and Marathahalli have already agreed
to theirs) — and the login switch can **sign in as any of
them**: their hub moves into the Captain Hub with their own profile, GSTIN and bell, and they
can take their side of the flows (agree to a rate card update, read their history, dismiss a
change, ask for an edit). Signing back in as the existing captain puts everyone back. One captain's
notifications never reach another's bell.

### Hub edits

The Area Manager's **Hub edits** tab (with a pending count) lists **every hub under them**
with where its latest edit request stands — *Edit to review* first, then approved and
rejected, then hubs with no request — with tiles for hubs, edits to review, approved and
rejected, a search over hub, captain, phone and pincode, and a status filter. **Review**
opens a request: each detail *now* against *requested*, and the requested pin on a map with
its pincode check. **Approve** writes the new details onto the hub; **Reject** needs a
reason, which the captain sees, and leaves the hub exactly as it was. **View hub** opens any
hub — its current details, its pin on a map, and its rate card with a link to update it.
There is no history on screen for now: every edit asked of a hub and every change made to it
is kept in the data (`hubEdits`, `amChanges`), ready for a backend log.

From View hub the Area Manager can also **edit a live hub directly** — its **address**, its
**coordinates** (a tap on the map or a dragged pin fills them as `12.96946, 77.75299`; they
can also be typed, or pasted as a Google Maps link, with the same pincode check) and its
**max vehicle size**. It applies at once:
nothing goes to the captain to approve or verify, and the captain is **notified**. An
unchanged form or a pin outside the hub's pincode isn't saved, and while the captain's own
edit of the hub is waiting, the Area Manager decides that first.

### Rate card updates

The Area Manager's **Rate card updates** tab lists **every live FM hub under them** with its
hub type, the rate card in force and its version, and where any update stands — *sent back
to you* first, then *in review*, then *with the captain*, then *scheduled* — with tiles, a
search (hub type included) and a filter by stage. A hub's page logs **every version**: when it
applied, its rates and hub type, who approved it, and when the captain was asked and agreed.

Updating one starts from the card in force and carries the **hub type** and an **Applies
from** date: today or later, never backdated. There is no reason or note — why a rate is
changing is talked through offline. The slabs come from the hub type's structure; the
chosen type's ceilings for the hub's city show on each slab, and anything over them is
flagged. The touchpoint is shown read-only and follows the hub type chosen. An unchanged or incomplete card isn't sent, and a hub takes one update at a time,
counting one waiting for the captain, and one agreed but not yet in force.

```
AM: rates and/or hub type, from a day → CH approves → ZH approves ─ within the ceilings ──────────┐
                                                                  └ above them → BizFin approves ─┴→ captain agrees → published
                          ↖ sent back by any desk → AM revises and resubmits, or withdraws
```

**Every change is approved by the Cluster Head and then the Zonal Head**, whether it sits
within the ceilings or not; **above the ceilings, BizFin approves after them**. FM Central Ops
can stand in for the Cluster Head and the Zonal Head — its Rate card updates tab holds what
waits at either step. The last approval **sends it to the captain**, in the app and by SMS and
email, each delivery logged. **When the captain agrees it is published**: the hub's next version from its day
— or from the day they agree, if that's later; never backdated. Until that day the current
card stays in force, and billing reads whichever card was in force on each day. **A hub type
change takes effect on the same day**, and the captain is never told of the type itself. A
type change that moves the fixed touchpoint is a rate change the captain agrees to like any
other; one between types with the same touchpoint (mini-hub ↔ LM-as-FM) leaves the rates as
they are, so it is published on approval without asking the captain and stays out of their
history.

The **Cluster Head**, the **Zonal Head** and **BizFin** each get a *Rate card updates* tab — what is waiting on
them, with a count, and what they decided that is **still pending** further along, the
captain included (agreed or withdrawn updates drop off; they stay in the data with their
trail). The Status cell reads *With captain · <name>* while it waits on them. **FM Central Ops**
works the Cluster Head's queue too.

### Slab settings

BizFin and FM Central Ops have a **Slab settings** tab. It sets, together, the slabs each hub
type's rate cards are priced on and each slab's **ceiling**: the most an Area Manager can price
it at. One table per hub type: each slab's orders (from, to), its ceiling per shipment, and the
touchpoint rate. The city picker, the *All cities* tick and **＋ Add city** sit on one line above
it.

- **Slabs and ceilings, together.** A slab can't be saved without its ceiling. **＋ Add slab**
  (2,500 orders above the last), *Remove* (its orders fold into the next slab up), or moving a
  slab's upper bound gives any slab that now starts somewhere new a *New* tag and a *Required*
  ceiling. Saving without it says which slab needs one. Slabs that start where they did keep
  their ceilings.
- **All cities and per city, latest wins.** Every hub type has an All cities default and can
  have ceilings for any city on its own. Each is dated, and in a city the later of the two
  applies: set All cities after a city's own and the city follows All cities; set the city
  again afterwards and its own apply. Under the table the editor says what applies and why
  (*Delhi: follows All cities, set by BizFin on …, after its own from …*).
- **The city picker.** Lists every city on the sheet and any added, opening on Bengaluru. Its
  list is ten cities tall and scrolls for the rest. Typing narrows it (*2 of 256 cities*), and
  Enter takes the first match. The list marks cities BizFin added or changed, and those whose
  own ceilings now give way to All cities (*follows All*). For one city the slabs are fixed
  and only its ceilings change; saving them gives the city its own.
- **All cities.** Edits the All cities default, starting on its ceilings. It warns first (*This
  changes all 256 Standalone cities*): the latest setting wins, so ceilings saved here apply in
  every city, including the cities with their own today. It won't apply until BizFin ticks
  *I understand this changes every Standalone city*. Slabs are added, removed or moved here,
  for every city at once. A new slab's ceiling is added to the All cities default and to every
  city's own ceilings, which keep their other ceilings and their dates.
- **Add city.** A name, a ceiling for every slab and a touchpoint rate, starting on the All
  cities ones. A city already on the list can't be added again. Each hub type's cities are set
  separately.
- **FM Central Ops proposes; BizFin approves.** FM Central Ops sees the ceilings read-only and
  sends slab changes to BizFin, with the new slabs marked *Set by BizFin*. BizFin rejects with
  a reason, or opens it with **Review and set ceilings**, sets the ceiling for each new slab,
  and approves it, which adds the new slab's ceiling to every city. Only BizFin saves ceilings.
  Slabs are changed one hub type at a time.

Every change, to slabs or ceilings, is logged under **Slab and ceiling changes** with who made
it and who approved it. New rate cards and updates are priced on the new slabs and held to the
new ceilings from then on. Cards already priced keep their slabs and rates, and an update
moves a card onto the new slabs with each one taking the rate its orders had.

### Bulk rate card updates

FM Central Ops can update many hubs at once: a comma-separated list of **FM hub codes**, one
set of slab rates, and an *Applies from* day. There is no touchpoint to set — each hub keeps
the one fixed for its type. Each listed hub is checked before anything happens:
**within its own hub type's and city's ceilings it goes straight to its captain to agree, no
internal approval needed**; **above them it goes to BizFin** first, who can approve or decline
it. Each hub's new rates apply once its captain agrees. A hub is
left out, with the reason, if it wasn't onboarded through the tool (no signed onboarding
agreement — `YLK` and `RJN` are sample cases), doesn't exist, isn't an FM hub or isn't active,
already has an update open or scheduled, sits on a different slab structure, or would get the
rates it already has. Each bulk update is logged with what happened to every hub.

### Who each request and update is pending with

The admin panel has a sample hierarchy: four Area Managers (Bengaluru South & East — the one
signed in — Bengaluru North, Bengaluru West and Mumbai), each reporting to one of three
Cluster Heads, who report to two Zonal Heads (South, West). The names are made up; the real
mapping's source is still open (OP-03). A request or a live hub belongs to an Area Manager,
and the chain above them follows from it. Each desk sees only its own patch: the AM their
area, the CH their cluster's AMs, the ZH their zone, and Central Admin the whole network.

**FM Central Ops has no national view.** It works from **AM pendency** and **CH pendency**
— between them, every request waiting on someone, since the ZH approves nothing. CH pendency
also keeps requests that have gone on to BizFin, marked *BizFin*. On both pendency tabs, for
Central Ops, the Zonal Head and the Cluster Head's *AM requests*, a **Pending with** column
names the person the request sits with, with the rest of the chain on a muted line beneath
(*Farah Shaikh · AM* over *CH Vikas Patil · ZH Sameer Kulkarni*). AM pendency filters by AM,
CH pendency by CH, and both by ZH where there's more than one; a filter only appears when it
has more than one desk to choose from.

**Rate card updates show the chain without columns for it.** The Status cell names the one
person an update is waiting on and for how long (*With CH · Anita Rao · 11 days*; *With
BizFin*; *With AM* when sent back). A chevron on each row opens the AM, CH and ZH with their
patches and phone numbers, the waiting desk marked, and the update's own page carries the
same card. Filters by AM, CH and ZH sit above the list.

### Central Admin's three roles

Opening **FM Central Admin** asks, in the backend simulator, which role is signed in:
**BizFin**, the **Design team** or **FM Central Ops** — and each sees only its own tabs. FM
Central Ops gets the working screen for any request at the Area Manager's or Cluster Head's
step, as either desk would, from its AM and CH pendency tabs. The roles carry generic names; no real person is named.

### The approval chain

```
AM: infra → carting design → hub type + rate card → CH: interview + rating → agreements
                  ↘ design sent to the Design team for alignment, in parallel
                                 ↘ (above ceiling) CH raises → BizFin → agreements
                                 ↙ (rejected at either desk) back to AM to revise
```

The **Area Manager** works in three pages, and a **hub code** — three random letters — is
assigned the moment they open a request. It shows at the top of every step and sticks for
the life of the request.

**Step 1** is the infra check — the nine hard gates and the max vehicle size review. It has
to pass before **step 2** opens.

**Step 2 is the FM Carting Design Input**: how the hub maps onto the sorting network. The
**FMSC** is one hub code and is required; the **FMCDs** are comma-separated cross-dock codes
and may be left empty. An **Onboarding Type** picks between *Split from existing*, *New
expansion* and *Multitouch*. **Validate** checks every code against the ones the network
knows, and names any that do not exist rather than accepting a typo. Only a clean run turns
the button into **Send Design for Approval**; editing a field afterwards withdraws it and
the codes have to pass again. Sending the design opens step 3 — the request itself stays
with the Area Manager, and the design is reviewed by Central Admin in parallel.

**Step 3** is the **hub type** (Standalone, Mall hub, LM-as-FM, SAH…) and the **rate card**
— an order-volume band and rate per slab, plus the touchpoint rate the hub type fixes. The
three pages navigate both ways, so a reviewer can go back and correct the checklist without
losing the rate card.

The hub type and the hub's city set a **ceiling for each slab**, shown inline beside it; the
offending row is flagged the moment it goes over. The touchpoint rate is shown, not typed —
choosing the hub type sets it. A card within its ceilings goes *Approve & send to CH*; a card
with any slab over goes *Raise approval request to CH* instead — it can still be submitted,
it just travels as an approval request.

The over-ceiling notice names the slab that's over, its rate and its ceiling, and counts any
others: *"Slab 3 (5,001–7,500 orders) is ₹2.80 against a ₹2.73 ceiling, and 1 more slab is
over."* The same sentence is reused on the Cluster Head's banner and on BizFin's, so the
desks cannot end up describing the breach differently.

### Design alignment

The **Design team** (a Central Admin role) has its own queue: **Design approvals**, holding
every design an Area Manager has sent and nobody has aligned yet. It is filtered on the
design, not on the request's stage, because the two run in parallel.

Opening one shows **Design alignment** — city, hub code, lat-long and map link, pincodes
served, max vehicle size, hub type, hub address, hub pincode, state, whether it is a split
or a new expansion, and whether it is multitouch. All of it is read-only except the **FM →
FMSC mapping**, which the Design team may re-point before approving; a code they mistype is
refused the same way the Area Manager's was. **Approve Design** settles it, and the Area
Manager sees the approval — and any corrected mapping — on their step 2.

**Hub type reads "Not set yet" on most designs**, because the Area Manager sets it on step 3
and the design goes out at the end of step 2. The screen says so rather than showing a blank.
If hub type needs to be aligned alongside the rest of the design, it belongs on step 2.

The **Cluster Head** does the interview and rating. The rate card is read-only here,
attributed to the Area Manager. A within-ceiling request the CH settles themselves; an
above-ceiling one they cannot, and the approve action is replaced by *Raise to Central
Admin*. **Central Admin** has the last word: approve and the request settles; reject and it
goes back down.

**At onboarding the Zonal Head approves nothing.** Their AM pendency and CH pendency tabs show
what is sitting with whom, and opening a request gives a read-only status view with no actions
at all. Their third tab, **Rate card updates**, is where they do approve: every rate card
update to a live hub in their zone, after the Cluster Head. A desk only gets a working screen for requests actually at its own stage; everyone else
gets that status view, worded for whoever is reading it rather than always for a Zonal Head,
so nobody can act outside their remit.

**Rejection sends the rate card back to the Area Manager, not to the captain.** The rate
card is the Area Manager's work, so a rejection at either the Cluster Head or the Central
Admin desk returns the request to stage `am` with a `revision` record naming the desk and
the reason. It reappears in the Area Manager's queue, and because the infra check is already
done, opening it lands directly on the rate-card page with the send-back explained in a
banner. Repricing within ceiling clears the escalation and the request goes back up as an
ordinary approval.

`OBD-78255` is seeded to demonstrate exactly this: a mall hub priced at ₹3.00 / ₹2.80
against a ₹2.00 ceiling, sitting in the Cluster Head's queue with both *Raise to Central
Admin* and *Reject · send back to AM* available.

**A request's status is only ever *Pending* or *SLA breach*.** Which desk holds it is its
*stage*, tracked separately and surfaced as the tab it appears under and as "pending with"
on the read-only status view — so there are no stage-specific statuses like *AM pending* or
*CH pending*, and the design's *VLS fields missing* is not a status either. A settled
request leaves the working queues entirely, since every tab filters by stage; whether it was
approved or rejected is recorded on the request as `settled`.

**Security deposit is removed throughout**, since FM hubs do not take one. That means the
`zh-sd-detail` frame (*ZH adjust SD*) is not built at all, the *Model SD* and *Current SD*
rows are absent from the context card, the CH form drops *Raise security deposit?* and
*Final SD after CH*, its button reads *Approve & send to agreements* rather than *send to
deposit*, and the Zonal Head's remit is monitoring instead. The Zonal Head card on
the picker is described accordingly.

**Not built, as scoped:** the `geo-bind-am` / `geo-bind-ch` / `geo-bind-zh` binding screens.

The designs are LM's, implemented with the security deposit removed, FM naming throughout,
and the FM approval chain in place of LM's.

## Why the dev panel exists

There is a floating **⚙ Simulate backend** panel, bottom-right, collapsible.

Onboarding is not a single-actor flow. Half the state transitions belong to people the
captain never sees: an Area Manager pricing a hub or failing a facility check, a Cluster
Head approving a rate card, Central Admin ruling on one that is above ceiling, a payment
gateway timing out. Without something standing in for them, most of this prototype is
simply unreachable — you would get as far as "Cluster Head review in progress" and stop.

The panel is contextual to the current phase and exposes exactly those actors:

| Phase | Simulated actions |
|---|---|
| Background verification | mark passed / mark failed |
| Cluster Head (LM) | approve / reject |
| Area Manager (FM) | approve / decline a captain's no-GST declaration (first, when there is one); pick hub type (one button per type), then submit rate card within ceiling / above ceiling; **reject the application** at any of these, or while revising |
| Cluster Head (FM) | approve rate card (within ceiling only) / raise to BizFin (above ceiling only) / reject → back to Area Manager |
| BizFin (FM, once raised) | approve rate card / reject → back to Area Manager |
| Admin · FM Central Admin | pick the role signed in: BizFin, Design team or FM Central Ops |
| Area Manager revision (FM, after a rejection) | reprice within ceiling and resubmit / reject the application |
| Security deposit (LM only) | force success / failure / quote expired |
| Area Manager (LM only) | approve / reject (two-strike counter shown) |
| Agreements | mark agreement scrolled to end |
| Activation | force failure / force success |
| Personal details, KYC cards | fail the next email code / Aadhaar / PAN / penny-drop / GSTIN call — timeout (504) or service down (503) |
| KYC GST step, Manage GSTIN, Add new hub | GST portal demo records — fill the GSTIN field with a matching, similar, mismatching, cancelled or unregistered GSTIN |
| Background verification (pending) | partner times out / partner is down |
| Login / OTP | log in as a new captain, an existing captain with hubs, any of the eleven sample captains, or the admin panel — without re-seeding over what is there |
| Captain Hub · bank change | penny-drop succeeded / failed / bank times out / IMPS down |
| Captain Hub · hub edit pending | Area Manager approves / rejects it |
| Captain Hub · live FM hub | Area Manager sends a sample rate card update |
| Captain Hub or admin · an update in review | the Cluster Head approves (on to the ZH) or sends it back; the Zonal Head approves (to the captain, or BizFin above the ceilings) or sends it back; BizFin approves or sends it back |
| Admin · an update with the captain | the captain agrees (publishing it) |
| Always | reset entire demo |

Every reject path is reachable. For LM that routes the captain back to the right earlier
phase to fix and resubmit. For FM the rate card is the Area Manager's work, so a rejection
at either desk routes it back to the Area Manager, never to the captain.

### A note on the admin screens

An earlier brief for this build said the admin-side consoles referenced at page `109:2` had
no design. **They do exist** — that page is called *Admin Panels · Onboarding Approvals* and
holds 25 frames (`ch-detail`, `ch-reject`, `am-detail`, `am-vls-missing`, `am-reject`,
`zh-sd-detail`, panel selection, per-role request lists, user mapping, and geo-binding for
area/cluster/zone).

That doesn't change this prototype — it is captain-facing, and the dev panel is still the
right way to drive backend state from a single self-contained file. But if the intent was
to build those consoles for real rather than simulate them, the designs are there to
build from.

---

## Tests

`test.js` drives the real app in jsdom — no mocks of the app's own logic.

```bash
npm install && npm test
```

**2416 assertions across 42 groups:**

1. **LM Captain** — full 9-phase walk, hub code at submit, Oracle vendor ID, 6-target fan-out
2. **FM Captain** — 7 phases, a within-ceiling card authored by the AM and approved by the
   CH; asserts no SD phase, no AM phase, no account holder field before the penny-drop, the
   GSTIN field straight away with no Non-GST option, MSME optional and not gating, no
   cheque upload, no hub code at submit, Partner ID instead of vendor ID, hub code issued at
   activation, and the Combined blurb quoting no figure of its own
3. **FM above ceiling** — the AM prices over the ceiling, the CH cannot settle it and raises
   it, Central Admin rejects, the card goes back to the AM, is repriced and approved; plus a
   CH rejection routing to the AM rather than the captain, and a Central Admin approval that
   names no desk
4. **Role independence** — LM parked mid-flow is byte-identical after a full FM run; both
   subtrees round-trip through localStorage; resume lands on the right phase
5. **Validation** — pincode format, duplicate, max-5, PAN, IFSC, GSTIN, map link, hub
   address, email, email-OTP lockout, login-OTP lockout, with the error copy asserted
5b. **OTP entry** — focus survives the resend countdown; six keystrokes land in order via
   the app's own auto-advance; SMS-autofill/paste of a full code into one cell spreads
   across all six; partial paste fills forward from the focused cell
6. **LM two-strike rule** — first rejection routes back to hub details, second escalates
7. **Ceilings and touchpoints from the rate card sheet** — the fixed touchpoint for all five
   hub types; per-slab ceilings by column (mini-hub stepping down, SAH and LM-as-FM flat,
   Standalone and Mall hub by city); *New Delhi* read as Delhi; a city off the sheet having no
   ceiling, so any card there is above; and how ceilings read
8. **Dev panel** — every simulated actor reachable, every reject path has a route out
9. **Bulk pincode entry** — comma/semicolon/slash/whitespace separated input, partial
   success reporting, within-batch duplicates, the 5-pincode cap, the hub's own pincode left
   alone when more are added, and paste-to-add
10. **Hub facility inputs** — vehicle list de-duplication; dropdown open/close incl.
   Escape, outside-click and click-inside; all 24 options in ascending capacity order;
   single-select that closes on pick; the implied-smaller rule (row marking, counts, and
   that larger types are excluded); rank ordering where tonnage is ambiguous; search that
   does not disturb the choice; clear; area/manpower/max-vehicle required; range and
   membership validation; values preserved on a rejected submit and prefilled on reopen;
   captured for both roles
10b. **Phase order** — both role orders pinned, hub details asserted ahead of background
   verification and Cluster Head review, every continue-button label checked against the
   screen it actually leads to (Cluster Head approval just says *Continue*), and proper nouns
   checked for capitalisation
10c. **Back navigation, and no location photo** — Back absent on page 1 and past hub
   details, present and correctly labelled on pages 2 and 3, values still editable after a
   round trip, per-item KYC reopen with re-gating, and reopening a submitted hub; no photo
   upload on hub details or row in its summary, and an older save that carries a photo
   loading without it
11. **Captain Hub** — the login switch; existing captain seeding and landing; `HB-01`
   grouping, per-hub codes and GST state; `PR-01` masking; the full bank-change journey
   including lockout, validation and a failed penny-drop; per-hub GSTIN add/update/remove;
   `HB-07` choices with FM's Non-GST block; the handoff into onboarding with carried-over
   KYC; and a finished hub appearing in My Hubs for both a new and an existing captain.
   Includes a regression group driving the `HB-07` GST choices by clicking and typing
   rather than calling actions — see below.
12. **Admin panel** — the Captain/Admin login switch and the four role cards; each desk's
   own queue and tabs; search by request ID, captain name **and phone**; the nine AM hard
   gates with any failure forcing rejection; the max-vehicle review and its correction flow;
   the AM's three pages and the gates between them; hub type and slab-wise rate card capture
   with per-slab ceilings; the CH's read-only view of that card; role-aware dispatch, so a
   desk never gets a working screen for a request at someone else's stage; and statuses
   limited to *Pending* and *SLA breach*
13. **Above-ceiling rate card** — per-slab ceilings: the touchpoint fixed at the hub type's and
   shown read-only, each slab showing its own ceiling, one rate within one slab's ceiling and
   over the next, only that row flagged and the chip flipping live without a re-render, the
   notice naming the slab and counting any others, the breach travelling to the CH and BizFin
   with the ceilings named, and the "what's still missing" hint clearing when the card
   completes; plus `OBD-78255` reaching the CH flagged over its mall-hub
   ceiling with both *Raise to Central Admin* and *Reject · send back to AM* offered; a
   rejection at either desk returning the request to the Area Manager with a `revision`
   record rather than closing it; the AM opening straight onto the rate page with the
   send-back explained; repricing within ceiling clearing the escalation; Central Admin
   approving and rejecting; the read-only status view being worded for whoever opens it
   rather than always for a Zonal Head; and no request left stranded at a desk with no
   actions

14. **FM Carting Design Input** — the hub code assigned on first open and sticking across
   reopens; the design page sitting between the infra check and the rate card; FMSC required
   and FMCDs optional; validation naming codes the network does not know; Validate becoming
   Send Design for Approval, and an edit withdrawing it; the rate card staying closed until
   the design is sent; Central Admin's design queue, all eleven design-alignment fields,
   a mapping correction and *Approve Design*; and the Area Manager seeing the result
18. **FM captain copy** — a sweep over every FM screen, from the role picker through the
   raise, reject, revise and approve path to activation, asserting no rendered captain text
   contains *Zonal Head*, *hub category*, *ceiling* or *benchmark*; plus the rewritten
   service-agreement clause and rate card checkbox
19. **No Split** — nothing in the FM flow, the dev panel or the helper surface offers a
   Split payout, even when stale state carries a split mode
20. **Copy and seed-data consistency** — one framing for the vehicle count on the picker
   and the summary; the phase header following the state rather than always saying the
   Cluster Head is reviewing; the approval date as a day stamp; one default hub name across
   activation and Captain Hub; and seeded requests whose address matches their pincode and
   whose serving pincodes include their own
21. **Pincodes on hub details** — personal details asks only about the person; hub details
   lists the pincodes to service after the address, map link, area and manpower and before
   max vehicle size; there is no availability check, nothing is marked available or not, and
   any well-formed pincode is taken; the hub pincode survives a failed submit; both the hub's
   pincode and one to service are needed; the summary lists the pincodes serviced; an older
   save is migrated; and an existing captain adding a hub enters one
22. **Map pin** — every link format parsed, every outcome of the check (inside, another
   pincode, too far, abroad, impossible, text search, no pincode yet), Google's embed (the
   fallback without Leaflet) and badges, live checking that keeps the field, a half-typed link left alone until the field
   is left, submit blocked with the same message, the summary row, and a short share link
   accepted as it is — linked out to Google Maps, submitting, and saved by the Area Manager
23. **API failures and resume** — each failing call (email, Aadhaar at send and at fetch,
   PAN, bank, GST, BGV, activation) shows the reason, a reference and that
   nothing is lost, keeps what was entered, and resumes from the same step; the failure
   survives Save & Exit and a reload, shows on the role card and on an existing captain's
   in-progress hub (a GSTIN check after a declined no-GST); hub details makes no call to fail; resumed activation keeps the systems that finished; and a Captain Hub
   bank change pauses rather than failing the account
24. **GSTIN verification** — the fuzzy match (order, case, honorifics, legal-form words,
   spelling slips, middle names, initials, wrong surnames, lone first names, other
   businesses), the trade name counting when closer, the simulated GST portal, the stricter
   format; Manage GSTIN refusing a mismatch, a cancelled and an unregistered GSTIN, resuming
   a portal timeout, accepting a similar name only when saved, and checking against the
   bank account rather than the profile; and the same check on *Add new hub* and in KYC
25. **AM map pin correction** — seeded pins inside their pincodes (bar `OBD-78240`), the
   context card's pin and warning, the editor's live preview, an out-of-pincode pin refused,
   a correction saved with *AM updated*, the captain's submission and every captain-side
   value untouched, the request's desk, status and checks unchanged, a reload, Cancel, and
   no Edit for any other desk
26. **Hub edits** — the form prefilled from the hub, every validation, one request at a
   time, the Area Manager's tab, now-against-requested review, approve applying all four
   changes, reject needing a reason and changing nothing, both outcomes shown to the captain
   after signing back in through the login switch, and the dev panel shortcut
27. **Rate card updates, agreed by the captain** — the FM hub's rate card section (five slab rows, then the
   touchpoint, with its effective date); the history five to a page with Newer and Older; the
   AM's editor on fixed slabs with an Applies from date (unchanged, incomplete and backdated
   cards refused); the captain's bell quiet while in review; the Cluster Head's approval
   sending it to the Zonal Head, who has a Rate card updates tab, and the ZH's approval
   sending it to the captain, asked in the app, by SMS and by email, nothing published yet;
   the captain's bell and hub card asking them to agree, the current card beside the updated
   one, Agree held until the tick; agreeing publishing it as the next version, scheduled for
   its day, with billing reading the card in force on each date and the agreement on its trail
   and in the history; one update at a time, counting one with the captain and a scheduled one;
   a late agreement applying from the day of agreement, never backdated; the touchpoint
   read-only and following a new hub type; a type-only update between types sharing a
   touchpoint published without asking the captain; BizFin approving above the ceilings, then
   the captain; hub edit outcomes on the bell; the dev panel
   shortcut; and the bell on onboarding's top bar
28. **Typing the hub pincode** — the field after the map link takes a pincode: a complete one
   becomes the hub's pincode with no check, the caret kept in place, the city resolved and
   the map pin checked; a malformed one is refused at the field; clearing it clears the hub's
   pincode; it stays separate from the list to service, which is capped at five; and the
   typed pincode is the one the hub submits with
29. **The Area Manager's portfolio** — eleven sample hubs, each with its own captain, a pin
   inside its pincode and a rate card within its type's and city's ceilings, on its fixed
   touchpoint; the Hub edits tab listing
   every hub with the ones to review first, tiles, search (keeping the caret) and filters;
   approving a relocation and rejecting with a reason on other captains' hubs; the hub view
   with details, map, history and a link to its rate card; the Rate card updates tab with
   open updates first, hub types, versions, scheduled dates, filters and search; sending another
   captain an update, approved, agreed by them and scheduled, with the version log recording
   when they were asked and agreed; their notices kept off the
   signed-in captain's bell; and the captain's own hubs joining the lists for fifteen
30. **AM direct changes** — a map pin corrected on an onboarding request notifying its
   captain without moving the request; the AM's hub editor prefilled, refusing an unchanged
   form, unreadable coordinates and a pin outside the pincode, previewing in place, saving
   address, coordinates and vehicle straight to the hub and logging it; editing held back
   while a captain's edit waits; another captain's hub edited the same way; a hub type
   change sent for review, agreed by the captain because it moves the touchpoint, and taking
   effect on its day, the type itself never mentioned;
   over-ceiling rates flagged, not refused; an above-ceiling update approved by the Cluster
   Head, then by FM Central Ops standing in for the Zonal Head, on to BizFin and then the
   captain, with its trail; one sent back, revised
   and resubmitted, and one withdrawn; and the captain's side — three notifications, agreeing
   to the rate card update, the hub card saying what changed,
   dismissing, and never a word about the hub type
31. **Sample captains** — the login switch offering all eleven; each signing in to their own
   hub with their own notification, about their hub only, or none once they've agreed;
   updates still in review out of sight; a captain's history with the day she agreed; another
   agreeing to his update from the bell and his hub card showing it coming, another's
   scheduled change on the hub card, and dismissing a notice; staying signed in across a reload; signing back in
   as the existing captain putting every hub back; and the Area Manager seeing which cards are
   in force or scheduled
32. **A leaner admin panel** — every tab of every admin panel holding sample rows; no User
   mapping or ZH requests tab; the Cluster Head's "Decided by you" keeping only what is still
   pending — with BizFin, the captain or sent back — dropping published and withdrawn updates
   while their trail stays logged; no reason or note on an update, at any desk or for the
   captain agreeing to it, but the day it applies from; no note
   on a captain's hub edit; and no history on View hub while every edit and change stays
   logged
33. **Dropping the pin on the map** — where a map opens; on hub details a map before any
   link, OpenStreetMap tiles credited, a tap filling the link and dropping a draggable pin,
   the pin navy, green or red as the check goes, its latitude and longitude under the map, a
   drag out of the pincode flagged without moving the map, five decimal places, a pasted
   link moving the pin and the map, a cleared link and a share link, a re-render keeping the
   view, and submitting with the tapped pin; the same on the captain's Edit hub details and
   the Area Manager's pin correction and live-hub edit (coordinates as latitude, longitude);
   View hub and a hub edit under review showing a pin that can't be moved; every replaced
   map let go; and, without Leaflet, a pick still landing on Google's embed
34. **Slabs, Central Admin and bulk updates** — five slabs in 2,500-order steps for every hub
   type; Central Admin asking which role is signed in, and no real person named; FM Central
   Ops proposing a slab change (rising slabs required, unchanged refused, add and remove, the new
   slab left to BizFin) and BizFin rejecting without a reason refused, then reviewing it,
   refused until the new slab has its ceiling, and approving it for that hub type; BizFin
   adding a slab and its ceiling together; new cards and updates priced on the new slabs while
   cards in force keep theirs; FM Central Ops working AM and CH steps and approving a rate card
   update, which goes to the captain; bulk updates by comma-separated codes, leaving out hubs
   not onboarded through the tool, unknown codes, LM hubs, open updates and other slab
   structures, refusing a backdated day, no touchpoint to set, sending updates within the
   ceilings straight to their captains with no internal approval, on their type's fixed
   touchpoint, and publishing on agreement; sending one above them to BizFin, who declines it;
   and an older save's agreed update loaded as published while one waiting on its captain keeps
   waiting
35. **FM without GST** — no Non-GST option; *Don't have GST?* opening a declaration that needs
   a reason and the confirmation, and *I have a GSTIN* backing out; KYC completing with the
   declaration awaiting the Area Manager; the review showing the AM considering it, and no hub
   type until it's decided; approved, the hub going live without GST with the approval on
   record; declined, a GSTIN asked for on the review screen and checked as on KYC; a GSTIN
   verified later dropping the declaration; the AM's infra check holding on it, approve and
   decline, and the simulator standing in for the captain; and an existing captain adding an
   FM hub without GST
36. **Pending with — AM, CH and ZH** — the sample hierarchy; Central Ops with no national view,
   AM pendency across the network naming each request's AM with the CH and ZH beneath,
   filters by AM and by ZH; CH pendency keeping what's with BizFin and filtering by CH; rate
   card updates with no hierarchy columns, the status naming who it waits on, the chevron
   opening the AM, CH and ZH with phones and the waiting desk marked, a CH filter, and the
   hierarchy card on the update's page; the Zonal Head approving or sending back updates in
   their zone; BizFin's view of a raised update; and each desk —
   CH, ZH, AM — seeing only its own patch
37. **Sample notifications** — the existing captain's bell holding one of every kind, five in
   all, the rate card update marked as needing action and none naming the hub type; the map
   pin note clearing when read, the hub card showing the AM's change and the update to agree;
   agreeing to the update publishing it; dismissing the rest clearing the bell; and the
   onboarding request carrying the same pin correction on the Area Manager's side
38. **No em dashes on screen** — every onboarding phase for both roles, the Captain Hub, its
   bell, the rate card update and history pages, the hub edit and add-hub forms, and every tab
   of every admin desk and Central Admin role, with a detail opened on each, swept for an em
   dash in visible text, placeholders, labels and field values. Empty values show as "-"
39. **Panel DS v1**: the Mier B02 font stack and 13/20 body text; the OTP screen offering no
   check to arm and five resends in a row all allowed; Terms consent holding Continue until
   ticked; a field checked on leaving it and its error clearing once fixed (name, alternate
   phone, hub address, area, manpower); the demo Aadhaar accepted; a company PAN verified
   like any other; an account number with dashes refused; an armed ₹1 check and GSTIN
   result reported once and then spent; a pincode in another state still accepted, one
   starting with 0 given the usual message, and pincode fields left alone on leaving them;
   Back beside the section title; and no em dash in any validation message
40. **Slab settings, All cities and by city**: the sheet loaded as an All cities default and
   the cities on their own (Mall's 194, none for the mini-hub yet), a ceiling for each slab, the
   sheet's third decimals, Chennai and Jalandhar's own Mall rows, lower-case names matched,
   each city's touchpoint, and a city with none of its own following All cities (Standalone's
   lowest, 1.30); every hub type priced by city in one panel, each city saying what applies
   and why; the city list ten cities tall, searchable, taking the first match on Enter; a
   city's own ceilings saved, held to and logged; All cities warning that the latest setting
   wins, starting on its default, needing a change and the acknowledgement, then applying in
   every city, Delhi included and marked *follows All*; a city set again afterwards having its
   own; a new slab refused without its ceiling, then added to every city while each keeps its
   own; a city added starting on the All cities ceilings, every one needed; kept across a
   reload; and read-only for FM Central Ops
41. **The Area Manager rejects an application**: the simulator offering it while the Area Manager
   has the application; the captain told it was rejected and to contact the Area Manager for
   any details, with no way back in and one Acknowledged button; kept across a reload; on acknowledging it, the application kept only
   as a deprecated record and every detail cleared, the role picker saying so and offering FM
   again, a new application with a new request ID and nothing filled in, the same Aadhaar, PAN,
   bank account and GSTIN verifying again; and for a live captain adding a hub, back to My Hubs
   with a note, the in-progress hub gone and their account and live hubs untouched
42. **LM as FM**: one opt-in banner on My Hubs while an active LM hub can opt in, and nothing in
   Edit hub details while the banner is on; its button going to the LM as FM page, which offers only those hubs; the
   opt-in popup's three value props, top Bengaluru rate, Hindi audio button, video and Area
   Manager line, with no rate card table, closed by Not now or Escape; the request reaching the Area Manager
   tagged LM as FM, with the hub's own code, a fixed hub type and payout and no declared vehicle;
   only the five FM gates, no visit fields, and a vehicle size the Area Manager enters; onboarding type disabled; no
   hub type or payout on the rate card; the Cluster Head approving to the captain with no
   interview or rating; no touchpoint rate in any captain view; the banner turning into the rate
   card one, with the hub card showing only the status, and back after; the captain seeing the
   Area Manager's rate card in a popup, the key terms, the full terms behind a link, and a consent
   with Meesho Limited apart from the LM agreement with VTPL, agreeing only with both ticks,
   which opens FM activation with its three steps, the optional training and none of the systems behind them named; a failure that pauses it, shown on the hub card and the
   request, and a resume that finishes it with a Partner ID; the hub going LM + FM with its rate
   card and the go-live pointers, kept across a reload; an Area Manager rejection the captain
   acknowledges and can ask again after; the admin panel's simulator taking an above-ceiling
   card through the Area Manager, Cluster Head and BizFin, sent back, repriced, agreed and
   activated; a New FM or LM as FM tag on every request in the AM and CH lists and on the
   request itself; and the two sample LM as FM requests on the AM's desk, one taken through the
   AM's steps in the panel and one through the AM, CH and BizFin from the simulator
   **Across hubs**: a hub opting in while another is with the Cluster Head, and while another waits
   for Review and agree; one banner throughout, counting two rate cards; several hubs in two cities
   sent at once as separate requests; one rejected without stopping the other; and a captain with a
   single LM hub skipping the LM as FM page
   **Banner config**: on through its last day and off the day after, or when turned off early; one
   hub's banner ending while another's runs; Opt for LM as FM then under Edit hub details, opening
   the same popup and keeping edits not yet sent; Review and agree on the hub card with the banner
   off; the button back after an acknowledged rejection; and no opt-in at a hub never configured

Six notes on how the tests drive the app:

- `markAgreementRead()` stands in for scroll-to-end, because jsdom has no layout and
  therefore no real `scrollHeight`. The test separately asserts the checkbox is disabled
  before and enabled after.
- Activation fan-out runs on real timers; the tests wait for it rather than stubbing it.
- The harness strips the page's inlined Leaflet, so the app never gets it. Group 33 hands it a
  stand-in (`mockLeaflet`) that records the view, tiles, pin and handlers and fires taps and
  drags; every other group runs on Google's embed, the fallback.
- The harness awaits the app's own `DOMContentLoaded` boot before driving anything. jsdom
  fires that after the constructor returns, so without the wait the app's boot lands
  mid-test and re-renders the DOM out from under whatever is being driven.
- The existing captain starts with one of every notification. Groups that drive their own
  flow from a quiet bell call `quietBell()` first; group 37 checks the samples themselves.
- Each group runs on its own: a harness error in one is reported against that group and the
  rest still run, so one broken helper doesn't hide every failure after it.

### Bugs this suite was extended to cover

These were found by driving the build in a real browser, not by the original suite:

1. **The resend countdown made the OTP field untypeable.** The 1-second tick called a full
   `render()`, replacing `app.innerHTML` and dropping focus to `<body>`. The tick now
   patches only the countdown text. The original tests missed this because they set each
   cell's `.value` on a freshly-queried element and never depended on focus surviving.
2. **SMS autofill and paste dropped five of six digits.** The input handler took
   `slice(-1)` of the cell's value, so a full code arriving in one cell kept one digit.
   Multi-digit input now spreads across the remaining cells, and there is an explicit
   `paste` handler.
3. **A new GSTIN could not be typed on `HB-07`.** The three GST choices were `<button>`
   elements with the GSTIN field and the existing-GSTIN `<select>` nested *inside* them —
   invalid HTML, and in a real browser the click bubbled to the button, re-rendered the row
   and destroyed the field before a character could land. The rows are now
   `<div role="radio">`, nested controls stop propagation, and selecting the already-selected
   choice no longer re-renders. The tests missed it because they called `addHubChoice()`
   directly instead of clicking the field; the regression test now clicks and types.
4. **Long status lines ran off the card.** The admin panel's `.st` status-chip rule (inline,
   padded, `nowrap`) also matched the text column of every captain status block, so
   *"Activation in progress…"* and *"Background verification in progress…"* ran on one line
   past the card. It is reset inside `.status-head`, and a test checks the computed style.
5. **A hub outside the new-hub list couldn't be edited at all.** Indiranagar Hub runs in
   560038, which isn't on the serviceable list for *new* hubs, so its own pincode failed the
   check. A hub keeping its pincode is now accepted. (Since then the serviceability check has
   gone altogether — a changed pincode only has to be well formed.)
6. **A tap on the map picked a role.** The map's frame carried `data-pick`, the attribute the
   role cards use, so the role-card click handler took a tap on the map for a pick of a role
   called `hub-map` and broke the flow. The map's attributes are now all `data-map-*`, and a
   test clicks the frame and checks the role and phase are unchanged.

---

## File layout

```
index.html   the entire prototype — inline CSS + JS, embedded logo
test.js      jsdom walkthrough of both flows
package.json jsdom dev dependency + `npm test`
```

`window.__APP__` exposes `state`, `actions`, `validate`, `config` and `helpers` for the
tests and for poking at the prototype from the console.
