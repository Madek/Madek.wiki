# E-Mail Service

## Funktionsbeschreibung
Mit Release 4.6.0 wurde die E-Mail-Funktionalität eingeführt. Dadurch wird die Kommunikation vom System zum User ermöglicht. Mögliche Einsatzszenarien sind Hinweise bei Übertragung von Verantwortlichkeit, abgeschlossene Jobs oder Benutzerkonto-Kommunikation.

## Anforderungen
### Allgemeine Anforderungen
- Das System kann E-Mails versenden
- Versendete E-Mails sind entsprechend den Spracheinstellungen/-konfigruationen des Systems möglich.
- E-Mails werden zu festgelegten Zeiten verschickt. Die Häufigkeit des Versands umfasst folgende Optionen:
  - umgehend/sofort
  - täglich zusammengefasst
  - wöchentlich zusammengefasst

### Konfiguration Admin App
- In der Admin App können Versandeinstellungen (SMTP) für den E-Mail-Dienst konfiguriert werden.
- Templates (Vorlagen) für die E-Mails können in der Admin App erstellt und bearbeitet werden.

### Konfiguration Server Settings (Deploy)
- Versandeinstellungen (SMTP) können in der Serverkonfiguration gesetzt werden.
- Auf Testsystemen kann der Versand deaktiviert und an eine Sammeladresse umgeleitet werden.
- Die Versandzeiten können festgelegt werden (täglich, wöchentlich)