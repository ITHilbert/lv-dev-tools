# Auftrag pao-warnungen — einmalige Teile der früheren Spec

Spec: [.project/specs/features/pao-warnungen.md](../../specs/features/pao-warnungen.md)

## Problem
`laravel/pao` ersetzt in Agenten-Sitzungen (`CLAUDECODE`, `AI_AGENT` …) die PHPUnit-Ausgabe durch eine JSON-Zeile. Bei PHPUnit-eigenen Problemen (z. B. Data Provider liefert mehr Argumente als die Testmethode nimmt) steht dort `"result":"passed"`, der Prozess endet aber mit Exit-Code 1. Agenten halten rote Läufe für grün.

## Nicht-Ziele
- Kein Patch an `laravel/pao` (der Upstream-Pull-Request läuft über den Torrent-Admin).
- Keine Änderung der Exit-Codes.
- Kein Eintrag in `phpunit.xml` der Projekte.

## Entscheidungsspielraum
Dateiname, Namespace, Aufbau der Klassen, Testaufbau (Fixture-Projekt im Test, Aufruf per Prozess) frei. Paket wird von `metapackage` auf `library` umgestellt (Voraussetzung für `autoload`), Dev-Abhängigkeiten bleiben in `require`.
