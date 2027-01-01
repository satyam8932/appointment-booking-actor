# Appointment Booking Verification - GHL

Verifies appointment booking in GoHighLevel by finding "Appointment [Lead Name] created" message in conversation and taking a screenshot.

## Actor IDs

- **Actor ID:** `MS7VfnYXeufWQXMb9`
- **Platform:** Apify Cloud

## Setup

```bash
cd appointment-booking-actor
npm install
```

## Refresh Cookies (do this every few days)

```bash
# Set INPUT.json to login mode
echo '{"loginMode": true, "subAccountUrl": "https://app.tjbdigitalservices.com/v2/location/ANY_LOCATION_ID/dashboard", "leadName": "test"}' > storage/key_value_stores/default/INPUT.json

# Run - browser opens, log in, reach any dashboard page
npx tsx src/main.ts

# Cookies saved to storage-state.json
# OR just copy from unscheduled-call-complete-actor:
cp ../unscheduled-call-complete-actor/storage-state.json ./storage-state.json
```

Both actors share the same GHL session so you only need to login once from either actor.

## Run Locally

```bash
# Set input
echo '{"subAccountUrl": "https://app.tjbdigitalservices.com/v2/location/LOCATION_ID/dashboard", "leadName": "Lead Name"}' > storage/key_value_stores/default/INPUT.json

npx tsx src/main.ts

# Or watch the browser while it runs
HEADLESS=false npx tsx src/main.ts
```

## Run on Cloud (API call)

```json
{
  "subAccountUrl": "https://app.tjbdigitalservices.com/v2/location/LOCATION_ID/dashboard",
  "contactId": "CONTACT_ID",
  "phone": "(555) 010-1234",
  "leadName": "Lead Name",
  "storageState": { /* contents of storage-state.json */ }
}
```

Cloud requires `storageState` field with full cookie JSON.

## Deploy

```bash
APIFY_TOKEN=your_token apify push --build-tag candidate --force   # "latest" is untouched
# test: start a run with ?build=<new build number>
apify builds add-tag -b BUILD_ID -t latest                        # promote
```

## Input

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| subAccountUrl | string | yes | GHL sub-account dashboard URL |
| contactId | string | one of these three | GHL contact ID (15-30 letters/digits). Tried first |
| phone | string | one of these three | Phone number, any format. Tried second |
| leadName | string | one of these three | Lead name. Tried last. Placeholders like "There", "Lead" or "Unknown" count as missing |
| storageState | object | cloud only | Browser session JSON |
| loginMode | boolean | no | Opens browser for manual login |

## Output

```json
{
  "appointmentFound": true,
  "leadFound": true,
  "leadName": "Warren Vann",
  "screenshotUrl": "https://api.apify.com/v2/key-value-stores/STORE_ID/records/appointment-screenshot",
  "error": null,
  "lookupMethod": "contactId",
  "contactUrl": "https://app.tjbdigitalservices.com/v2/location/LOCATION_ID/contacts/detail/CONTACT_ID",
  "contactId": "CONTACT_ID",
  "phone": "(555) 010-1234",
  "searchHint": "You can search for this lead in GHL with (555) 010-1234"
}
```

### How the lead is found

The first lookup that opens a contact wins, and `lookupMethod` says which one it was (`null` if none did):

1. **contactId**: the run's first page load is the contact page itself, `/v2/location/<locationId>/contacts/detail/<contactId>` (no dashboard), with up to 60s for the conversation panel. A sign-in form there returns `LOGIN_REQUIRED`. Falls back to the dashboard search if GHL redirects away from that ID, says the contact was not found, or shows no panel in time. With nothing else to search by, a panel that never shows is retried once on a fresh page instead. The location ID comes from `subAccountUrl`.
2. **phone**: loads the dashboard, then searches the digits (without a leading US "1") in global search, under Contacts. A single result is opened. With several, `leadName` picks one; without a usable name the actor does not guess.
3. **leadName**: the name search. Sending only `subAccountUrl`, `leadName` and `storageState` still works as before.

The last five output fields are on every result, including "not found", login errors and the fallback. `searchHint` uses the phone, or the name when there is no phone. `contactUrl` is the contact that was opened; on a login error or a page that would not load it is the link built from `contactId`, and it is `null` when that contact was not found.

### Timing logs

Lines starting with `[timing]` give how long each stage took and how far into the run it ended: contact page load, panel visible, fallback start, dashboard load, conversation ready, screenshot saved.

### When GHL won't load (fallback)

The actor never crashes. Each run always pushes exactly one dataset item and exits with code 0, so Apify does not restart it.

- If anything fails, the full process runs once more from the start on a fresh page (contact page first when there is a `contactId`).
- The retry is skipped if more than 230s have passed.
- Every run finishes within 300s. The dashboard search after a contact page that did not open is only started with about 90s left, and a run still working at 275s stops. Both return an `ACTOR_ERROR` with a picture of the page.
- If the last attempt also fails, the actor saves a screenshot of whatever the page shows under the key `page-fallback` and returns it as `screenshotUrl`, with `leadFound: false`, `appointmentFound: false`, and `pageUrl` set to the page's URL. The `error` is either:
  - `DASHBOARD_NOT_LOADED: ...` when the GHL dashboard never loaded, or
  - `ACTOR_ERROR: <original message>` when the dashboard loaded but something later broke (search, scroll, screenshot).
- `LOGIN_REQUIRED` and "lead not found" are normal results and are not retried.

## How it works

1. With a contact ID, opens the contact page directly; otherwise loads the sub-account dashboard
2. Opens the lead by contact ID, phone or name (see above). The name search types the full name, selects the "Contacts" pill, waits for the results to settle, then opens the exact match (else the top-most row containing the name, skipping duplicates with a "(2)" suffix). GHL's "No results" state returns `leadFound: false`
3. Opens lead conversation
4. Closes activity sidebar panel
5. Detects the element that actually scrolls the conversation (see below)
6. Scrolls to the very end of the chat and keeps re-asserting the bottom until the thread stops growing
7. Looks for "Appointment [Lead Name] created" text (also tries first-name-only and generic "Appointment"; with no usable name, any "Appointment" message counts); if it is not at the bottom, scans upwards to confirm it exists, then returns to the bottom
8. Re-confirms the bottom immediately before each screenshot attempt, then captures and returns the public URL

### Scrolling to the end of the chat

The screenshot is always taken at the bottom of the conversation. Getting there reliably needs
three things, each of which used to fail intermittently:

- **Finding the real scroller.** The scroll container is detected by probing for elements that
  genuinely overflow (`overflow-y: auto/scroll` and `scrollHeight > clientHeight`), scored by size
  and message-shaped children, and restricted to the main content column. Matching a selector like
  `[class*="conversation"]` is not enough — that matches non-scrollable wrappers and the
  `hl_conversations--list` contacts rail, and scrolling those moves the chat nowhere.
- **Not stopping early.** Messages load lazily, so one `scrollTop = scrollHeight` lands at what was
  the bottom a moment ago. The actor re-asserts the bottom until both the height and the position
  hold steady for three consecutive rounds, falling back to real wheel/`End` input if programmatic
  scrolling stalls.
- **Staying at the bottom.** The bottom is re-confirmed right before every screenshot attempt, so
  late-arriving content cannot leave the capture parked mid-thread.

A conversation short enough to fit on screen has no scroll container; that is treated as already
being at the end rather than as a failure.

## Config

- **RAM:** 2048MB
- **Timeout:** 3600s
