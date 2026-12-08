# Setup guide

[← Back to README](../README.md) · [Deutsch](SETUP.de.md)

## 1. FRITZ!Box

1. **Enable the call monitor:** dial `#96*5*` on a phone connected to the FRITZ!Box (disable with `#96*4*`). There is no switch in the web UI. Without a classic phone you can use FRITZ!App Fon or the dialing help in the web UI.
2. **Create a user** under *System → FRITZ!Box Users* with the permission **Voice messages, faxes, FRITZ!App Fon and call list**.
3. **Different subnet / VLAN:** if Home Assistant is not in the same network as the FRITZ!Box, the user also needs **Access from the internet allowed** – the FRITZ!Box treats requests from other subnets as remote access. In that case disable internet access to the FRITZ!Box itself (*Internet → Permit Access → FRITZ!Box Services*) if you don't need it, and use a long random password.

## 2. Home Assistant

1. Add the integration **AVM FRITZ!Box Call Monitor** (host, port `1012`, user, phone book).
2. Optional: add **Local To-do** with a list for missed calls, for example "Missed calls".
3. Optional: a second to-do list for spam numbers, for example "Spam numbers".
4. Optional: a toggle helper (`input_boolean`) for Google Home, exposed to Google Assistant.
5. Import both blueprints (buttons in the README) or copy them to `/config/blueprints/automation/airlephant/` and reload blueprints.
6. Create one automation from each blueprint and select the same to-do list in both.

## 3. Blueprint options

### Call announcement

| Option | Notes |
|---|---|
| Language | All built-in texts; leave the text fields empty to use them |
| House mode entity / modes | Optional; leave empty to announce regardless |
| Announce from / until | Time window for the TTS announcement |
| Schedule helper | Optional; different times per weekday, replaces the fixed window |
| Workday sensor / holiday times | Optional; on public holidays (Mon–Fri) the holiday times are used |
| When to send the call notification | Immediately / only when missed |
| "Show list" button target | Dashboard path of your own view (see section 7); empty = to-do list |
| Lower music | Players that get quieter while ringing; volume is restored after the call |
| Flash lights | Lights flash with the announcement; optionally only within the time window |
| Spam list / hidden numbers | Calls from these numbers are ignored completely |
| browser_mod browser IDs | Popup with caller, date and time while ringing |
| Keep popup open after a missed call | Popup then lists all open missed calls and stays open until closed; off = closes when the ringing stops |
| Answering machine IDs | Calls answered by these devices count as missed (FRITZ!Box: 40–44) |

### Missed calls

| Option | Notes |
|---|---|
| Default period | Used for switch / Google, manual runs and unclear answers |
| Voice commands | With and without `{period}` |
| Trigger switch | `input_boolean` for Google Home, turned off again automatically |
| Delete after reading | Only the entries that were read out |
| Keep days / delete completed / cleanup time | Nightly cleanup |

### Allowed times

Priority: **holiday times** (if a Workday sensor is set and today is a public holiday Mon–Fri) → **schedule helper** (if set) → **fixed window** "Announce from / until".

- Schedule helper: *Settings → Devices & services → Helpers → Create helper → Schedule*, draw the allowed times per weekday.
- Holidays: add the [Workday](https://www.home-assistant.io/integrations/workday/) integration for your country / state and select its binary_sensor.

## 4. Google Home (optional)

1. Say "Hey Google, sync my devices".
2. In the Google Home app create an automation: starter = voice command (for example "Do I have missed calls"), action = turn on the exposed switch.
3. The announcement plays on the media players selected in the blueprint – add your Google speaker (Google Cast) there if it should answer itself.

## 5. Spam list

- One number per entry; text after the first space is ignored (`0900123456 advertising`).
- Prefixes end with `*`, for example `0900*` (national format as reported by the FRITZ!Box).
- The **Spam** button in the missed call notification adds the number automatically.

## 6. Wall tablet (browser_mod)

1. Open the *Browser Mod* panel on the tablet and register the browser.
2. Copy the **Browser ID** into the blueprint.
3. While it is ringing, a popup shows caller, date and time. After a missed call it lists all open missed calls (newest first) and stays open until you close it; after an answered call it closes.

## 7. Missed calls view (optional)

A nicer list than the plain to-do list: grouped by today / yesterday, name, number and time, answering machine marker, buttons **Mark all as done** and **Read out**.

1. Copy [`examples/missed_calls_package.yaml`](../examples/missed_calls_package.yaml) to `/config/packages/`, replace `todo.missed_calls` with your list and restart Home Assistant. It creates `sensor.missed_calls` (number of open calls, list in the attribute `calls`) and the script `script.missed_calls_mark_all_done`.
2. Add [`examples/missed_calls_card.yaml`](../examples/missed_calls_card.yaml) as a manual card to a dashboard view (set `lang`, replace the automation entity).
3. Enter the path of that view in the blueprint option **"Show list" button target**, for example `/dashboard-calls/missed`.

**Wall tablet without an extra dashboard:** add [`examples/missed_calls_popup_button.yaml`](../examples/missed_calls_popup_button.yaml) as a card instead. The button shows the number of missed calls and opens the same list as a browser_mod popup on that device.

Only calls stored by this version contain number and time separately; older entries are shown with their text.

## Placeholders

Texts in the call announcement blueprint support `{caller}`, `{date}`, `{time}` (German aliases `{anrufer}`, `{datum}`, `{uhrzeit}` also work).

## How missed calls are detected

| Call monitor | Result |
|---|---|
| `ringing` → `idle` | missed |
| `ringing` → `talking`, `device` is 40–44 (answering machine) | missed, marked "(answering machine)" |
| `ringing` → `talking`, other device | answered, not stored |

## Updating

Home Assistant remembers the import URL. To update, go to *Settings → Automations & scenes → Blueprints*, open the ⋮ menu of the blueprint and select **Re-import blueprint**. Your automations keep their settings; new options start with their default value. See the [CHANGELOG](../CHANGELOG.md) for what changed.

## Troubleshooting

- **Invalid authentication:** check the user name (case-sensitive), try a password without special characters, and see the subnet / VLAN note above.
- **No phone notification:** the notify service is derived from the device name (`notify.mobile_app_<device_name>`). For renamed devices check the real name under *Developer tools → Actions*.
- **"Call back" opens the dashboard:** update the Companion app; Android uses `deep-link://tel:`, iOS `tel:`.
- **No follow-up question on the Assist satellite:** the question uses two internal events, so one voice command shows up as three runs in the trace. Increase the 2 s delay in the blueprint if needed. Typed commands (no satellite) use the default period without asking.
