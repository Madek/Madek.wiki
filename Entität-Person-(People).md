# Beschreibung


## Erstellung von Personen
Personen können auf mehrere Arten erstellt werden:
- Person wird zusammen mit User angelegt => Verbindung mit User wird erstellt
- Person wird in Webapp von Redaktor:in angelegt




## Zusatzinformationen zu Personen
Zusatzinformationen ermöglichen eine eindeutige Identifikation von Personen mit gleichem oder ähnlichem Namen.
Unterschieden werden zusätzliche Informationen aus
- Verzeichnisdienst (Institutionell interne Personen)
- externen Quellen (öffentliche Personen)

### Zusatzinformation aus Verzeichnisdienst
Die Zusatzinformation wird über die Verzeichnisdienst-ID abgeglichen. Diese Information ist nur internen Personen zugänglich und erscheint bei der Auswahl einer Person in der Webapp. Die Information kann über Templates zusammengesetzt werden.

### Zusatzinformation aus externen Quellen
Zusatzinformationen aus externen Quellen beziehen sich auf öffentliche Personen und ihre öffentlich verfügbaren Zusatzinformationen. Diese Informationen werden über LOD bezogen. Bezugs-Instanzen können GND, Wikidata und LOC sein.
Benötigte Kriterien sind: Instanz, ID, Kriterium


## Abhängigkeit (Bedingungen)
Personen können nicht gelöscht werden, wenn
- ein zugehöriger User besteht

Eine Person kann nur zu mehreren Usern gehören, wenn sie unterschiedlich sind, z.B.
- ein lokaler User
- ein User aus Verzeichnisdienst