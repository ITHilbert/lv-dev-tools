# Auftrag pao-parallel — einmalige Teile der früheren Spec

Spec: [.project/specs/features/pao-parallel.md](../../specs/features/pao-parallel.md)

## Befund
`php artisan test --parallel` startet `vendor/brianium/paratest/bin/paratest` als Kindprozess. Dort erkennt pao den Treiber `paratest` und legt das zusammengeführte Ergebnis der Worker in `Execution::current()->driver->testResult`. `PhpunitProblemeAusgabe` lässt nur die Binaries `phpunit` und `pest` zu und schließt `--parallel` aus; im Echtlauf (Fixture mit Data-Provider-Warnung, `CLAUDECODE=1`, `vendor/bin/paratest`) endet der Lauf mit Exit 1, pao meldet `result: passed`, die Zusatzzeile fehlt.

## Nicht-Ziele
Exit-Code-Änderungen, Änderungen an laravel/pao.

## Entscheidungsspielraum
Aufbau der Klasse (Ausgabe bei paratest in einem nach pao registrierten Shutdown-Callback), Testaufbau, Exit-Code-Berechnung im Hauptprozess (Fallback: jedes Problem gilt als Fehler, wie bisher).
