<!-- spec-status: ungeprueft -->
# pao-parallel (#2429)
Risiko: normal
Art: Bugfix (Nachtrag zu pao-warnungen #2286 und pao-runner #2434): Bei Parallelläufen fehlt die Zusatzzeile mit PHPUnit-eigenen Problemen.
Status: freigegeben (Task #2429 `freigabe`; Torrent-Admin bestätigte im Task-Chat; Moderator selbst im automode)
Rückbau: entfällt

## Ziel
Bei Binary `paratest` gibt die Datei in Agenten-Sitzungen nach der pao-Zeile dieselbe Zusatzzeile aus wie bei `phpunit` (Felder, `result` nach Exit-Code, `hinweis`). Das Ergebnis stammt aus dem zusammengeführten `TestResult` des Hauptprozesses (`Execution::current()->driver->testResult`), nicht aus den Worker-Prozessen. Die Worker bleiben still.

## Akzeptanzkriterien
- **AK1** Gegeben ein Fixture mit grünem Test und einer PHPUnit-Warnung (Data Provider liefert mehr Argumente als die Methode nimmt), Wenn `vendor/bin/paratest` mit `CLAUDECODE=1` läuft (Exit 1), Dann steht nach der pao-Zeile genau eine Zusatzzeile mit `tool` `phpunit`, `result` `failed`, `phpunit_warnings` und `phpunit_warning_details`.
- **AK2** Gegeben dasselbe Fixture mit `--processes=2` und mehreren Testdateien, Dann steht die Zusatzzeile genau einmal (nicht je Worker) und enthält die Warnungen aller Worker.
- **AK3** Gegeben ein Parallellauf ohne Probleme, Dann keine zusätzliche Zeile.
- **AK4** Gegeben ein Parallellauf in einer Sitzung ohne Agent (`CLAUDECODE` nicht gesetzt, `PAO_DISABLE=1`), Dann keine Zusatzzeile und keine Änderung der Ausgabe.
- **AK5** Gegeben `php artisan test --parallel` in einem Laravel-Host (Standard-Testbefehl), Dann gilt AK1; nachgewiesen im Probeprojekt (Kopie von `/home/joerg/projekte/.worktrees/probe-laravel13`) oder, wenn nicht machbar, per Beleg, dass artisan paratest als Kindprozess startet (Test-Writer entscheidet, nennt Grund).
- **AK6** Die bestehenden Tests `PaoWarnungenTest` und `PaoRunnerTest` bleiben grün; README-Abschnitt „Agenten-Ausgabe: PHPUnit-Probleme“ nennt Parallelläufe.


## Offene Punkte
- Umstellung #3470: Spec 1:1 aus `.project/features/pao-parallel/spec.md` übernommen; Einmaliges (Befund, Nicht-Ziele, Entscheidungsspielraum) steht in [auftrag.md](../../auftraege/pao-parallel/auftrag.md).
