# TODO 12 · Test Log and Reflection

Name: Smith Albert Surio  Section: COM242  Date: 2025-02-25

Device or emulator used (name and API level): Pixel 6 API 34
Does it have a map app? (yes / no / tested both): yes

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it: None

## Manual tests

| # | Test | Input or change | Expected result | Actual result | Pass? |
|---|------|-----------------|-----------------|---------------|-------|
| 1 | Valid input | Campus Tech Expo, 40 | Details: Campus Tech Expo · Seats: 40 · National University Manila | Matches expected | Yes |
| 2 | Zero seats | Campus Tech Expo, 0 | Seats: 0 | Matches expected | Yes |
| 3 | Blank title | (spaces), 40 | Error on title, stays on form | Matches expected | Yes |
| 4 | Blank seats | Campus Tech Expo, (blank) | Error on seats, stays on form | Matches expected | Yes |
| 5 | Too large | Campus Tech Expo, 2147483648 | Error on seats, stays on form | Matches expected | Yes |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled | Matches expected | Yes |
| 7 | Map handoff | Tap Open venue in Maps | Map app opens, or "No map app available." and the screen stays open | Matches expected | Yes |

Screenshots attached (file names): screenshot_valid.png, screenshot_map.png

## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> 1. Opening Event Details uses an explicit Intent because we want to target a specific, known component within our own app (`EventDetailsActivity.class`).
> 2. Opening the venue uses an implicit Intent because we do not know or care which specific map application is installed on the user's device; we simply declare the action (`ACTION_VIEW`) and the data URI (`geo:...`), allowing Android to resolve any capable app.
> 3. The receiver tells 0 seats apart from missing data by using `-1` as the default value when calling `getIntExtra(IntentKeys.SEATS, -1)`. If the seat extra is missing, it returns `-1` (displayed as "Seats unavailable"), whereas an explicit `0` is successfully retrieved and displayed as "Seats: 0".
