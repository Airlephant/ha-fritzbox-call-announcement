# Changelog

All notable changes to the blueprints. Re-import a blueprint in Home Assistant to get the latest version
(*Settings → Automations & scenes → Blueprints → ⋮ → Re-import blueprint*).

Alle wichtigen Änderungen an den Blueprints. Zum Aktualisieren den Blueprint in Home Assistant neu importieren
(*Einstellungen → Automationen & Szenen → Blueprints → ⋮ → Blueprint erneut importieren*).

## v1.1.2 – 2026-12-08

### Changed
- Blueprints follow the Home Assistant blueprint guide: `min_version` 2025.7.0 set, `source_url` removed (Home Assistant sets it on import), descriptions list what the blueprint does and needs
- Number of flashes shows a unit

## v1.1.1 – 2026-12-08

### Fixed
- The volume of the announcement players is restored after the call
- Volumes are only restored if they are still at the value set by the automation (no jumping with Music Assistant, manual changes during the call are kept)

## v1.1.0 – 2026-12-06

### Added
- Allowed announcement times from a schedule helper (different times per weekday)
- Holiday times via the Workday integration
- Wall tablet popup shows "Incoming call" while ringing and the list of missed calls only afterwards

### Changed
- Announcement starts immediately when the phone rings (no delay)
- Inputs grouped in sections, built-in texts shown in the field descriptions
- Players that get the announcement are not lowered while it plays

### Removed
- Delay before the announcement and the "after delay" notification option
- Caller display helper (`input_text`)

## v1.0.0 – 2026-12-05

First release: TTS announcement, Companion app notifications with Call back / Spam / Show list, missed calls list incl. answering machine, read-out via Assist / Google Home, spam list, wall tablet popup, music ducking, light flashing, English and German texts.
