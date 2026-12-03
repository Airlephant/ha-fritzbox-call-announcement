# Home Assistant Call Announcement

Announce incoming AVM FRITZ!Box calls in Home Assistant (TTS, Companion app notifications, missed calls list).
Eingehende AVM FRITZ!Box-Anrufe in Home Assistant ansagen (TTS, Benachrichtigungen, Liste verpasster Anrufe).

[English](#english) · [Deutsch](#deutsch)

### Import

| Blueprint | |
|---|---|
| Call announcement / Anrufansage | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fairlephant%2Fha-fritzbox-call-announcement%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fairlephant%2Ffritzbox_call_announcement.yaml) |
| Missed calls / Verpasste Anrufe | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fairlephant%2Fha-fritzbox-call-announcement%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fairlephant%2Ffritzbox_missed_calls.yaml) |

---

## English

Two Home Assistant blueprints for incoming calls on an AVM FRITZ!Box:

| Blueprint | What it does |
|---|---|
| `fritzbox_call_announcement.yaml` | Notifies Companion apps immediately, announces the caller via TTS if nobody answers, stores missed calls in a to-do list |
| `fritzbox_missed_calls.yaml` | Reads out missed calls (today / yesterday / both / all) via Assist, a switch (e.g. Google Home) or manually; nightly cleanup of the list |

### Features

- Instant notification to selected Companion app devices
- TTS announcement only if nobody has answered after X seconds
- Optional limits: house mode (`input_select` / `select`) and time window
- Announcement volume
- Missed calls (not answered **or** answered by the FRITZ!Box answering machine) are stored in a to-do list
- The notification is replaced by a "missed call" notification with **Call back** and **Show list** buttons (Android and iOS)
- Read out missed calls filtered by period
- Assist satellites ask back which period should be read out
- Google Home via an exposed `input_boolean`
- Nightly cleanup: entries older than X days, completed entries
- Built-in texts in English and German

### Requirements

- Home Assistant 2025.7 or newer (uses `assist_satellite.ask_question`)
- Integration **AVM FRITZ!Box Call Monitor**
- A TTS engine and media players
- Optional: **Local To-do** list, Companion app, Assist satellite, Google Assistant (e.g. via Nabu Casa)

### Setup

#### 1. FRITZ!Box

1. Enable the call monitor: dial `#96*5*` on a phone connected to the FRITZ!Box (disable with `#96*4*`). There is no switch in the web UI.
2. Create a user under *System → FRITZ!Box Users* with the permission **Voice messages, faxes, FRITZ!App Fon and call list**.
3. If Home Assistant is in a different subnet / VLAN than the FRITZ!Box, the user also needs **Access from the internet allowed** – the FRITZ!Box treats requests from other subnets as remote access. In that case make sure internet access to the FRITZ!Box itself (*Internet → Permit Access → FRITZ!Box Services*) is disabled if you don't need it.

#### 2. Home Assistant

1. Add the integration **AVM FRITZ!Box Call Monitor** (host, port `1012`, user, phone book).
2. Optional: add **Local To-do** with a list, e.g. "Missed calls".
3. Optional: create a toggle helper (`input_boolean`) for Google Home and expose it to Google Assistant.
4. Copy the blueprints to `/config/blueprints/automation/airlephant/` and reload blueprints (or use the import buttons above).
5. Create one automation from each blueprint.

#### 3. Google Home (optional)

1. Say "Hey Google, sync my devices".
2. In the Google Home app create an automation: starter = voice command (e.g. "Do I have missed calls"), action = turn on the exposed switch.
3. The announcement is played on the media players selected in the blueprint – add your Google speaker (Google Cast) there if it should answer itself.

### Placeholders

Texts in `fritzbox_call_announcement.yaml` support `{caller}`, `{date}`, `{time}` (German aliases `{anrufer}`, `{datum}`, `{uhrzeit}` also work).

### How missed calls are detected

| Call monitor | Result |
|---|---|
| `ringing` → `idle` | missed |
| `ringing` → `talking`, `device` is 40–44 (answering machine) | missed, marked "(answering machine)" |
| `ringing` → `talking`, other device | answered, not stored |

Answering machine IDs can be changed in the blueprint.

### Notes

- The notify service is derived from the device name: `notify.mobile_app_<device_name>`. If you renamed a device, check the real service name under *Developer tools → Actions*.
- The follow-up question uses two internal events (`fritzbox_missed_calls_question`, `fritzbox_missed_calls_read`), so one voice command shows up as three runs in the trace. If the question doesn't come, increase the 2 s delay in the blueprint.
- When typing the command in the app (no satellite), the default period is used without asking.

---

## Deutsch

Zwei Home-Assistant-Blueprints für eingehende Anrufe auf einer AVM FRITZ!Box:

| Blueprint | Funktion |
|---|---|
| `fritzbox_call_announcement.yaml` | Benachrichtigt sofort die Companion Apps, sagt den Anrufer per TTS an, wenn niemand abnimmt, speichert verpasste Anrufe in einer To-do-Liste |
| `fritzbox_missed_calls.yaml` | Liest verpasste Anrufe vor (heute / gestern / beides / alle) per Assist, Schalter (z. B. Google Home) oder manuell; räumt die Liste nachts auf |

### Funktionen

- Sofortige Benachrichtigung an ausgewählte Companion-App-Geräte
- TTS-Ansage nur, wenn nach X Sekunden niemand abgenommen hat
- Optional eingeschränkt auf Hausmodus (`input_select` / `select`) und Zeitfenster
- Lautstärke der Ansage einstellbar
- Verpasste Anrufe (nicht angenommen **oder** vom FRITZ!Box-Anrufbeantworter angenommen) landen in einer To-do-Liste
- Die Benachrichtigung wird durch „Verpasster Anruf“ mit den Buttons **Zurückrufen** und **Liste anzeigen** ersetzt (Android und iOS)
- Verpasste Anrufe nach Zeitraum vorlesen
- Assist-Lautsprecher fragen nach, welcher Zeitraum vorgelesen werden soll
- Google Home über einen freigegebenen `input_boolean`
- Nächtliches Aufräumen: Einträge älter als X Tage, abgehakte Einträge
- Eingebaute Texte auf Deutsch und Englisch (im Blueprint **Language → Deutsch** wählen)

### Voraussetzungen

- Home Assistant 2025.7 oder neuer (nutzt `assist_satellite.ask_question`)
- Integration **AVM FRITZ!Box Call Monitor**
- Eine TTS-Engine und Media Player
- Optional: **Lokale To-do-Liste**, Companion App, Assist-Sprachgerät, Google Assistant (z. B. über Nabu Casa)

### Einrichtung

#### 1. FRITZ!Box

1. Anrufmonitor einschalten: an einem Telefon an der FRITZ!Box `#96*5*` wählen (ausschalten mit `#96*4*`). In der Weboberfläche gibt es dafür keinen Schalter.
2. Unter *System → FRITZ!Box-Benutzer* einen Benutzer mit dem Recht **Sprachnachrichten, Faxnachrichten, FRITZ!App Fon und Anrufliste** anlegen.
3. Liegt Home Assistant in einem anderen Subnetz / VLAN als die FRITZ!Box, braucht der Benutzer zusätzlich **Zugang auch aus dem Internet erlaubt** – die FRITZ!Box wertet Zugriffe aus fremden Subnetzen als Fernzugriff. Dann den Internetzugriff auf die FRITZ!Box selbst (*Internet → Freigaben → FRITZ!Box-Dienste*) abschalten, wenn er nicht gebraucht wird.

#### 2. Home Assistant

1. Integration **AVM FRITZ!Box Call Monitor** hinzufügen (Host, Port `1012`, Benutzer, Telefonbuch).
2. Optional: **Lokale To-do-Liste** mit einer Liste anlegen, z. B. „Verpasste Anrufe“.
3. Optional: Schalter-Helfer (`input_boolean`) für Google Home anlegen und für Google Assistant freigeben.
4. Blueprints nach `/config/blueprints/automation/airlephant/` kopieren und Blueprints neu laden (oder die Import-Buttons oben nutzen).
5. Aus jedem Blueprint eine Automation erstellen.

**Deutsche Sprachbefehle** für `fritzbox_missed_calls.yaml`, zum Eintragen in die Felder:

- Ohne Zeitraum: `Habe ich verpasste Anrufe`, `Verpasste Anrufe`, `Wer hat angerufen`
- Mit Zeitraum: `Verpasste Anrufe {period}`, `Habe ich {period} verpasste Anrufe`, `Wer hat {period} angerufen`

**Deutsche Texte** für `fritzbox_call_announcement.yaml`, z. B.:

- Ansage: `Achtung, Anruf von {anrufer}`
- Benachrichtigung: `Anruf von {anrufer} am {datum} um {uhrzeit} Uhr`

#### 3. Google Home (optional)

1. „Hey Google, synchronisiere meine Geräte“ sagen.
2. In der Google-Home-App eine Automatisierung anlegen: Auslöser = Sprachbefehl (z. B. „Habe ich verpasste Anrufe“), Aktion = freigegebenen Schalter einschalten.
3. Die Ansage kommt auf den im Blueprint gewählten Media Playern – den Google-Lautsprecher (Google Cast) dort auswählen, wenn er selbst antworten soll.

### Platzhalter

Texte in `fritzbox_call_announcement.yaml` unterstützen `{caller}`, `{date}`, `{time}` bzw. auf Deutsch `{anrufer}`, `{datum}`, `{uhrzeit}`.

### Erkennung verpasster Anrufe

| Anrufmonitor | Ergebnis |
|---|---|
| `ringing` → `idle` | verpasst |
| `ringing` → `talking`, `device` 40–44 (Anrufbeantworter) | verpasst, Zusatz „(Anrufbeantworter)“ |
| `ringing` → `talking`, anderes Gerät | angenommen, nicht gespeichert |

Die Geräte-IDs der Anrufbeantworter sind im Blueprint änderbar.

### Hinweise

- Der Benachrichtigungsdienst wird aus dem Gerätenamen gebildet: `notify.mobile_app_<gerätename>`. Bei umbenannten Geräten unter *Entwicklerwerkzeuge → Aktionen* den echten Namen prüfen.
- Die Rückfrage nutzt zwei interne Ereignisse (`fritzbox_missed_calls_question`, `fritzbox_missed_calls_read`); ein Sprachbefehl erscheint deshalb als drei Durchläufe in der Ablaufverfolgung. Kommt die Rückfrage nicht, die Wartezeit von 2 s im Blueprint erhöhen.
- Wird der Befehl in der App getippt (kein Sprachgerät), gilt ohne Rückfrage der Standard-Zeitraum.
