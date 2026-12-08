# Home Assistant Call Announcement

[![Release](https://img.shields.io/github/v/release/airlephant/ha-fritzbox-call-announcement?include_prereleases)](https://github.com/airlephant/ha-fritzbox-call-announcement/releases)
[![License](https://img.shields.io/github/license/airlephant/ha-fritzbox-call-announcement)](LICENSE)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.7%2B-41BDF5?logo=homeassistant&logoColor=white)](https://www.home-assistant.io/)
[![Blueprint](https://img.shields.io/badge/type-blueprint-blue)](blueprints/automation/airlephant)

Announce incoming AVM FRITZ!Box calls in Home Assistant (TTS, Companion app notifications, missed calls list).
Eingehende AVM FRITZ!Box-Anrufe in Home Assistant ansagen (TTS, Benachrichtigungen, Liste verpasster Anrufe).

[English](#english) · [Deutsch](#deutsch)

<p>
  <img src="images/notify.png" alt="Missed call notification with Call back, Spam and Show list buttons" height="200">
  <img src="images/tablet.png" alt="Caller popup on a wall tablet (browser_mod)" height="200">
</p>

<sub>Illustrations / Beispieldarstellungen</sub>

### Import

| Blueprint | |
|---|---|
| Call announcement / Anrufansage | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fairlephant%2Fha-fritzbox-call-announcement%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fairlephant%2Ffritzbox_call_announcement.yaml) |
| Missed calls / Verpasste Anrufe | [![Import](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fairlephant%2Fha-fritzbox-call-announcement%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fairlephant%2Ffritzbox_missed_calls.yaml) |

---

## English

| Blueprint | What it does |
|---|---|
| `fritzbox_call_announcement.yaml` | Announces the caller via TTS while ringing, notifies Companion apps, stores missed calls in a to-do list |
| `fritzbox_missed_calls.yaml` | Reads out missed calls (today / yesterday / both / all) via Assist, a switch (for example Google Home) or manually; nightly cleanup |

### Features

- TTS announcement while ringing, optionally limited by house mode and time window
- Companion app notification: immediately or only when missed – with **Call back**, **Spam** and **Show list** buttons
- Missed calls (not answered or answered by the answering machine) in a to-do list
- Read out missed calls by period; Assist satellites ask back which period
- Spam numbers and prefixes (`0900*`) are ignored completely
- Caller popup with date and time on a wall tablet (browser_mod)
- Lower playing music while ringing, flash lights with the announcement
- Google Home via an exposed switch
- Built-in texts in English and German

### Requirements

- Home Assistant 2025.7 or newer
- [AVM FRITZ!Box Call Monitor](https://www.home-assistant.io/integrations/fritzbox_callmonitor/) (built in)
- A TTS engine and media players
- Optional:
  - [Local To-do](https://www.home-assistant.io/integrations/local_todo/) (built in) – missed calls and spam list
  - [Home Assistant Companion app](https://companion.home-assistant.io/) – phone notifications
  - [browser_mod](https://github.com/thomasloven/hass-browser_mod) (HACS) – wall tablet popup
  - [Assist](https://www.home-assistant.io/voice_control/) satellite – voice commands with follow-up question
  - [Google Assistant via Home Assistant Cloud](https://www.nabucasa.com/config/google_assistant/) – Google Home

### Quick start

1. Enable the FRITZ!Box call monitor (`#96*5*`) and create a FRITZ!Box user.
2. Add the integration **AVM FRITZ!Box Call Monitor** in Home Assistant.
3. Import both blueprints with the buttons above and create an automation from each.

**Full setup guide: [docs/SETUP.md](docs/SETUP.md)** · Changes: [CHANGELOG.md](CHANGELOG.md)

---

## Deutsch

| Blueprint | Funktion |
|---|---|
| `fritzbox_call_announcement.yaml` | Sagt den Anrufer per TTS an, solange es klingelt, benachrichtigt die Companion Apps, speichert verpasste Anrufe in einer To-do-Liste |
| `fritzbox_missed_calls.yaml` | Liest verpasste Anrufe vor (heute / gestern / beides / alle) per Assist, Schalter (z. B. Google Home) oder manuell; räumt nachts auf |

### Funktionen

- TTS-Ansage, solange es klingelt, optional eingeschränkt auf Hausmodus und Zeitfenster
- Benachrichtigung aufs Handy: sofort oder nur bei verpasstem Anruf – mit den Buttons **Zurückrufen**, **Spam** und **Liste anzeigen**
- Verpasste Anrufe (nicht angenommen oder vom Anrufbeantworter angenommen) in einer To-do-Liste
- Verpasste Anrufe nach Zeitraum vorlesen; Assist-Lautsprecher fragen nach dem Zeitraum
- Spam-Nummern und Präfixe (`0900*`) werden komplett ignoriert
- Anrufer-Popup mit Datum und Uhrzeit auf dem Wandtablet (browser_mod)
- Laufende Musik beim Klingeln leiser, Lampen blinken mit der Ansage
- Google Home über einen freigegebenen Schalter
- Eingebaute Texte auf Deutsch und Englisch

### Voraussetzungen

- Home Assistant 2025.7 oder neuer
- [AVM FRITZ!Box Call Monitor](https://www.home-assistant.io/integrations/fritzbox_callmonitor/) (eingebaut)
- Eine TTS-Engine und Media Player
- Optional:
  - [Lokale To-do-Liste](https://www.home-assistant.io/integrations/local_todo/) (eingebaut) – verpasste Anrufe und Spam-Liste
  - [Home Assistant Companion App](https://companion.home-assistant.io/) – Handy-Benachrichtigungen
  - [browser_mod](https://github.com/thomasloven/hass-browser_mod) (HACS) – Popup auf dem Wandtablet
  - [Assist](https://www.home-assistant.io/voice_control/)-Sprachgerät – Sprachbefehle mit Rückfrage
  - [Google Assistant über Home Assistant Cloud](https://www.nabucasa.com/config/google_assistant/) – Google Home

### Schnellstart

1. Anrufmonitor der FRITZ!Box einschalten (`#96*5*`) und einen FRITZ!Box-Benutzer anlegen.
2. In Home Assistant die Integration **AVM FRITZ!Box Call Monitor** hinzufügen.
3. Beide Blueprints über die Buttons oben importieren und daraus je eine Automation erstellen.

**Ausführliche Einrichtung: [docs/SETUP.de.md](docs/SETUP.de.md)** · Änderungen: [CHANGELOG.md](CHANGELOG.md)

---

## License / Lizenz

[MIT](LICENSE) © 2026 airlephant
