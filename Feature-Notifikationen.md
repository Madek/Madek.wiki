# Notifikationen

## Funktionserweiterung

für vorerst zwei Anwendungen werden Notifikationen an User implementiert:

* Übertragung der Verantwortlichkeit
* Abgeschlossene Uploadprozesse (Upload, Encodierung, Fehler...)

siehe [#409](https://github.com/Madek/Madek/issues/409) et al.

## Anforderungen

### allgemeingültige Anforderungen

### Konfiguration (Admin App)
- Die Lebenszeit der dargestellten Notifikationen kann festgelegt werden. Standard-Wert ist 180 Tage.
- Versand der E-Mail-Notifikationen kann je nach Anwendung in der Häufigkeit gewählt werden. Folgende stehen zur Verfügung:
  - kein Versand
  - sofort
  - täglich zusammengefasst
  - wöchentlich zusammengefasst
- Jede Anwendung verfügt über einen Standard-Wert für den Notifikationsversand.

### User Settings (Webapp)
- Im Bereich _Mein Archiv_ gibt es einen Bereich Einstellungen. 
- In den Einstellungen kann überprüft werden, an welche E-Mail-Adresse Notifikationen gesendet werden.
- Die gewünschte Sprache für Versand (falls das System mehrsprachig aufgesetzt ist), kann gewählt werden.
- Pro Notifikations-Bereich kann die Häufigkeit des Versands eingestellt werden (Je Anwendung ist ein Standard-Wert festgelegt).

### Notifikations-Ausgabe (Webapp)
- Notifikationen werden nach Anwendung gruppiert dargestellt.
- Notifikationen werden nach Datum (Tag) aufklappbar zusammengefasst. Blöcke mit mehr als drei Einträge sind zugeklappt dargestellt.
- Eine Notifikation umfasst in der Darstellung:
  - das Datum
  - bei mehreren Einträgen pro Tag: die Uhrzeit
  - den Titel als Link zum entsprechenden Eintrag (Medieneintrag bzw. Set)
  - ggf. Zusatzinformation gemäss Anwendung
- Jede einzelne Notifikation kann einzeln bzw. ein Block zusammengefasster Notifikationen pro Tag als ganze Zusammenfassung entfernt werden.

### Notifikations-Ausgabe (E-Mail)
- Die Darstellung in der E-Mail wird von der Darstellung in der Webapp übernommen.
- Die Aufklapp-Funktion der Zusammenfassung entfällt. Block-Zusammenfassung wird über Einrückung dargestellt.
- Die maximale Anzahl von Einträgen beträgt 150 pro E-Mail.

## Implementierung

Screenshot Einstellungen


Screenshot Notifikations-Liste


Screenshot Notifikations-Email


=> Spezielle Konfiguration der Delegations siehe [dort](../Feature-Delegations#notifkationen-notifikationen-admin-app)