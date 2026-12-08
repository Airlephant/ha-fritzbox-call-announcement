# Einrichtung

[← Zurück zum README](../README.md) · [English](SETUP.md)

## 1. FRITZ!Box

1. **Anrufmonitor einschalten:** an einem Telefon an der FRITZ!Box `#96*5*` wählen (ausschalten mit `#96*4*`). In der Weboberfläche gibt es dafür keinen Schalter. Ohne klassisches Telefon geht es auch mit FRITZ!App Fon oder der Wählhilfe in der Weboberfläche.
2. **Benutzer anlegen** unter *System → FRITZ!Box-Benutzer* mit dem Recht **Sprachnachrichten, Faxnachrichten, FRITZ!App Fon und Anrufliste**.
3. **Anderes Subnetz / VLAN:** Liegt Home Assistant nicht im selben Netz wie die FRITZ!Box, braucht der Benutzer zusätzlich **Zugang auch aus dem Internet erlaubt** – die FRITZ!Box wertet Zugriffe aus fremden Subnetzen als Fernzugriff. Dann den Internetzugriff auf die FRITZ!Box selbst (*Internet → Freigaben → FRITZ!Box-Dienste*) abschalten, wenn er nicht gebraucht wird, und ein langes, zufälliges Passwort verwenden.

## 2. Home Assistant

1. Integration **AVM FRITZ!Box Call Monitor** hinzufügen (Host, Port `1012`, Benutzer, Telefonbuch).
2. Optional: **Lokale To-do-Liste** für verpasste Anrufe anlegen, z. B. „Verpasste Anrufe“.
3. Optional: eine zweite To-do-Liste für Spam-Nummern, z. B. „Spam-Nummern“.
4. Optional: Schalter-Helfer (`input_boolean`) für Google Home, für Google Assistant freigegeben.
5. Beide Blueprints importieren (Buttons im README) oder nach `/config/blueprints/automation/airlephant/` kopieren und Blueprints neu laden.
6. Aus jedem Blueprint eine Automation erstellen und in beiden dieselbe To-do-Liste wählen.

### Deutsche Texte und Sprachbefehle

In beiden Blueprints **Language → Deutsch** wählen. Dann sind alle Texte deutsch: Ansage, Benachrichtigung, Listeneinträge, Buttons, Rückfrage und Vorlesetext. Die Textfelder leer lassen – leer bedeutet „eingebauter Text der gewählten Sprache“. Nur wer eigene Texte möchte, trägt dort etwas ein (Platzhalter `{anrufer}`, `{datum}`, `{uhrzeit}`).

Die Sprachbefehle sind bereits auf Deutsch und Englisch vorbelegt; nicht benötigte Sätze können gelöscht werden.

Die Bezeichnungen der Felder im Blueprint selbst bleiben englisch – Blueprints können keine Übersetzungen mitbringen.

In den Beispielkarten (`examples/`) `lang` auf `'de'` setzen und die mit `# DE:` markierten Namen übernehmen.

## 3. Optionen der Blueprints

### Anrufansage

| Option | Hinweis |
|---|---|
| Language | Alle eingebauten Texte; Textfelder leer lassen, um sie zu nutzen |
| House mode entity / modes | Optional; leer = unabhängig vom Hausmodus |
| Announce from / until | Zeitfenster für die TTS-Ansage |
| Schedule helper | Optional; unterschiedliche Zeiten pro Wochentag, ersetzt das feste Zeitfenster |
| Workday sensor / holiday times | Optional; an Feiertagen (Mo–Fr) gelten die Feiertagszeiten |
| When to send the call notification | Sofort / nur bei verpasst |
| "Show list" button target | Dashboard-Pfad der eigenen Ansicht (siehe Abschnitt 7); leer = To-do-Liste |
| Lower music | Player, die beim Klingeln leiser werden; danach alte Lautstärke |
| Flash lights | Lampen blinken mit der Ansage; optional nur im Zeitfenster |
| Spam list / hidden numbers | Anrufe von diesen Nummern werden komplett ignoriert |
| browser_mod browser IDs | Popup mit Anrufer, Datum und Uhrzeit, solange es klingelt |
| Keep popup open after a missed call | Popup zeigt danach alle offenen verpassten Anrufe und bleibt offen, bis es geschlossen wird; aus = schließt, wenn es aufhört zu klingeln |
| Answering machine IDs | Von diesen Geräten angenommene Anrufe zählen als verpasst (FRITZ!Box: 40–44) |

### Verpasste Anrufe

| Option | Hinweis |
|---|---|
| Default period | Für Schalter / Google, manuelles Auslösen und unklare Antworten |
| Voice commands | Mit und ohne `{period}` |
| Trigger switch | `input_boolean` für Google Home, wird automatisch wieder ausgeschaltet |
| Delete after reading | Nur die vorgelesenen Einträge |
| Keep days / delete completed / cleanup time | Nächtliches Aufräumen |

### Erlaubte Zeiten

Reihenfolge: **Feiertagszeiten** (wenn ein Workday-Sensor gesetzt ist und heute ein Feiertag Mo–Fr ist) → **Zeitplan-Helfer** (wenn gesetzt) → **festes Zeitfenster** „Announce from / until“.

- Zeitplan-Helfer: *Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Zeitplan*, die erlaubten Zeiten pro Wochentag einzeichnen.
- Feiertage: die Integration [Workday](https://www.home-assistant.io/integrations/workday/) für dein Land / Bundesland hinzufügen und ihren binary_sensor auswählen.

## 4. Google Home (optional)

1. „Hey Google, synchronisiere meine Geräte“ sagen.
2. In der Google-Home-App eine Automatisierung anlegen: Auslöser = Sprachbefehl (z. B. „Habe ich verpasste Anrufe“), Aktion = freigegebenen Schalter einschalten.
3. Die Ansage kommt auf den im Blueprint gewählten Media Playern – den Google-Lautsprecher (Google Cast) dort auswählen, wenn er selbst antworten soll.

## 5. Spam-Liste

- Eine Nummer pro Eintrag; Text nach dem ersten Leerzeichen wird ignoriert (`0900123456 Werbung`).
- Präfixe enden mit `*`, z. B. `0900*` (nationales Format wie von der FRITZ!Box gemeldet).
- Der Button **Spam** in der Benachrichtigung „Verpasster Anruf“ trägt die Nummer automatisch ein.

## 6. Wandtablet (browser_mod)

1. Auf dem Tablet das Panel *Browser Mod* öffnen und den Browser registrieren.
2. Die **Browser-ID** in den Blueprint eintragen.
3. Solange es klingelt, zeigt ein Popup Anrufer, Datum und Uhrzeit. Nach einem verpassten Anruf listet es alle offenen verpassten Anrufe (neueste oben) und bleibt offen, bis du es schließt; nach einem angenommenen Anruf schließt es sich.

## 7. Ansicht „Verpasste Anrufe“ (optional)

Eine schönere Liste als die normale To-do-Liste: nach Heute / Gestern gruppiert, Name, Nummer und Uhrzeit, Kennzeichen für den Anrufbeantworter, Buttons **Alle erledigt** und **Vorlesen**.

1. [`examples/missed_calls_package.yaml`](../examples/missed_calls_package.yaml) nach `/config/packages/` kopieren, `todo.missed_calls` durch deine Liste ersetzen und Home Assistant neu starten. Das legt `sensor.missed_calls` (Anzahl offener Anrufe, Liste im Attribut `calls`) und das Skript `script.missed_calls_mark_all_done` an.
2. [`examples/missed_calls_card.yaml`](../examples/missed_calls_card.yaml) als manuelle Karte in eine Dashboard-Ansicht einfügen (`lang` auf `'de'` setzen, Automation ersetzen).
3. Den Pfad dieser Ansicht im Blueprint unter **"Show list" button target** eintragen, z. B. `/dashboard-anrufe/verpasst`.

**Wandtablet ohne eigenes Dashboard:** stattdessen [`examples/missed_calls_popup_button.yaml`](../examples/missed_calls_popup_button.yaml) als Karte einfügen. Der Button zeigt die Anzahl verpasster Anrufe und öffnet dieselbe Liste als browser_mod-Popup auf diesem Gerät.

Nur Anrufe, die mit dieser Version gespeichert wurden, enthalten Nummer und Uhrzeit getrennt; ältere Einträge erscheinen mit ihrem Text.

## Platzhalter

Texte im Anrufansage-Blueprint unterstützen `{caller}`, `{date}`, `{time}` bzw. auf Deutsch `{anrufer}`, `{datum}`, `{uhrzeit}`.

## Erkennung verpasster Anrufe

| Anrufmonitor | Ergebnis |
|---|---|
| `ringing` → `idle` | verpasst |
| `ringing` → `talking`, `device` 40–44 (Anrufbeantworter) | verpasst, Zusatz „(Anrufbeantworter)“ |
| `ringing` → `talking`, anderes Gerät | angenommen, nicht gespeichert |

## Aktualisieren

Home Assistant merkt sich die Import-Adresse. Zum Aktualisieren unter *Einstellungen → Automationen & Szenen → Blueprints* beim Blueprint das ⋮-Menü öffnen und **Blueprint erneut importieren** wählen. Deine Automationen behalten ihre Einstellungen; neue Optionen starten mit ihrem Standardwert. Was sich geändert hat, steht im [CHANGELOG](../CHANGELOG.md).

## Fehlersuche

- **Ungültige Authentifizierung:** Benutzernamen prüfen (Groß-/Kleinschreibung), Passwort ohne Sonderzeichen testen, Hinweis zu Subnetz / VLAN oben beachten.
- **Keine Handy-Benachrichtigung:** Der Dienst wird aus dem Gerätenamen gebildet (`notify.mobile_app_<gerätename>`). Bei umbenannten Geräten unter *Entwicklerwerkzeuge → Aktionen* den echten Namen prüfen.
- **„Zurückrufen“ öffnet das Dashboard:** Companion App aktualisieren; Android nutzt `deep-link://tel:`, iOS `tel:`.
- **Keine Rückfrage am Assist-Lautsprecher:** Die Rückfrage nutzt zwei interne Ereignisse, ein Sprachbefehl erscheint deshalb als drei Durchläufe in der Ablaufverfolgung. Bei Bedarf die Wartezeit von 2 s im Blueprint erhöhen. Getippte Befehle (kein Sprachgerät) nutzen ohne Rückfrage den Standard-Zeitraum.
