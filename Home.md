# Beispieldaten für [CiviCRM Home Page](http://civicrm.org/)

Wer sich für [CiviCRM](http://civicrm.org/) interessiert, wird früher oder später eine Installation zum ausprobieren und demonstrieren haben wollen. Eine leere Installation hat jedoch keinerlei Musterdaten, so dass man das volle Potential kaum erfahren kann. Die meisten Musterdaten-Generatoren erzeugen keine CiviCRM-spezifischen Daten, gar nicht erst zu reden dass sie ja auch auf Deutsch sein sollten...

Dafür stellen wir von der [SYSTOPIA Organisationsberatung](http://www.systopia.de) hier ein Skript zur Verfügung, das eine beliebig große und konfigurierbare Menge von Datensätzen erzeugen kann. Diese kann man dann einfach über die CiviCRM Import-Funktionen ins System einspielen.

## Anleitung
### Generierung
Möchte man die erzeugten Daten konfigurieren, sollte man sich diesen Abschnitt zu Gemüte führen. Falls nicht, kann man auch einfach die vorgenerierten Beispieldaten (Link kommt) herunterladen und zum [Import-Schritt](#Import) springen.

**TODO**

### Import
Sie sollten jetzt 4 Dateien haben:

1. `contacts.csv`
2. `organisations.csv`
3. `memberships.csv`
4. `contributions.csv`

Diese sind auch in dieser Reihenfolge in CiviCRM zu importieren:

1. `contacts.csv` ist über "Kontakte" -> "Kontakte Importieren" zu importieren. Einstellungen:
  1. Datenquelle: "CSV" (Standard)
  2. Die erste Zeile enthält Spaltennamen: aktiviert
  3. Kontaktart: "Person" (Standard)
  4. Doubletten: "überspringen" (Standard)
  5. Import Feldertrennzeichen: "," (Standard)
  5. Datumsformat: "yyyy-mm-dd" (Standard)

  Die Feldzuordnung sollte anhand der Spaltennamen offensichtlich sein.

  **Wichtig**: bei der Vorschau sollte man dem Import auf jeden Fall einem Tag oder einer Gruppe zuordnen, damit die Daten später wieder zuverlässig entfernen kann. Wir schlagen das Tag "Fakedaten_YYYY-mm-dd" (also z.B. "Fakedaten_2013-01-23") vor.
2. `organisations.csv` ist ebenfalls über "Kontakte" -> "Kontakte Importieren" zu importieren. Einstellungen:
  1. Datenquelle: "CSV" (Standard)
  2. Die erste Zeile enthält Spaltennamen: aktiviert
  3. Kontaktart: "Organisation"
  4. Doubletten: "überspringen" (Standard)
  5. Import Feldertrennzeichen: "," (Standard)
  5. Datumsformat: "yyyy-mm-dd" (Standard)

  Die Feldzuordnung sollte anhand der Spaltennamen offensichtlich sein.

  **Wichtig**: bei der Vorschau sollte man dem Import auf jeden Fall einem Tag oder einer Gruppe zuordnen, damit die Daten später wieder zuverlässig entfernen kann. Wir schlagen das Tag "Fakedaten_YYYY-mm-dd" (also z.B. "Fakedaten_2013-01-23") vor.
3. `memberships.csv` ist über "Mitgliedschaften" -> "Mitgliedschaften Importieren" zu importieren. Einstellungen:
  1. Die erste Zeile enthält Spaltennamen: aktiviert
  2. Kontaktart: "Person" (Standard)
  4. Import-Modus: "Neue Mitgliedschaften einfügen" (Standard)
  5. Datumsformat: "yyyy-mm-dd" (Standard)
  
  Die Feldzuordnung sollte anhand der Spaltennamen offensichtlich sein.
4. `contributions.csv` ist über "Zuwendungen" -> "Zuwendungen Importieren" zu importieren. Einstellungen:
  1. Die erste Zeile enthält Spaltennamen: aktiviert
  2. Kontaktart: "Person" (Standard)
  4. Import-Modus: "Neue Zahlung eingeben" (Standard)
  5. Datumsformat: "yyyy-mm-dd" (Standard)
  
  Auch hier sollte die Feldzuordnung anhand der Spaltennamen offensichtlich sein.


## Technisches
Das Kernstück ist ein sehr einfaches, [Ruby basiertes](http://www.ruby-lang.org/de/) Skript, dass Benjamin Curtis' [faker Ruby Bibliothek](http://faker.rubyforge.org/) anspricht. Das Skript stellen wir unter der **TODO** Lizenz frei zur Verfügung. Wir geben natürlich keinerlei Garantie bezüglich des Skriptes, und wir raten _dringend_, vor dem Datenimport ein Backup zu machen.

Falls es Erweiterungswünsche oder Fehlerberichte gibt, können Sie gerne ein [Ticket eröffnen](https://github.com/systopia/civicrm-fake-data/issues), oder uns über die [SYSTOPIA Webseite](http://www.systopia.de) kontaktieren.