Issues

- https://github.com/Madek/Madek/issues/507
- https://github.com/Madek/Madek/issues/581
- https://github.com/Madek/Madek/issues/657
- https://github.com/Madek/Madek/issues/658


***

## Anforderungen
### ZHdK-User

### Lokale User

### Person


***

## Workshops

### 2025-02-10 Detailanzeige Zusatzinformationen der Personen

- Zusätzliches Feld für lokale Verzeichnisdienst-Information
- Daten aus ZAPI
 - nonZHdK
 - tiefste ORG-Bezeichnung

- lokale Identifikation für Externer Datenbezug
 - eigenes Textfeld
 - Ziel: Eingabe VERZEICHNISDIENST:ID => `Lebensdaten, Beruf, VZD:ID`
 - Auflösung der Daten in Admin App für GND, allenfalls Wikidata
  => phoe sucht Infos zusammen



***


### 2024-10-09 Wie werden lokale User gemanaged ?
![image](https://github.com/user-attachments/assets/e3e415d5-bdbe-48bb-ba3c-a181021e4f2e)

## Konzepte

### Detailansicht Entwürfe (21.10.2024)

#### User

![image](https://github.com/user-attachments/assets/7d24c993-4d1e-4f28-9037-8e47e11dbaee)

#### Person

![image](https://github.com/user-attachments/assets/e9586a81-b716-45f9-bf17-a79171975b17)

### Umsetzungskonzept Personen-User-Modellanpassung (22.10.2024, überarbeitet 07.11.2024)

#### Ziel

- Personen sollen mit einer institutionellen ID versehen werden, anhand dessen sie per Sync verbunden werden können
  - Das Feld existiert zwar bereits, wird aber bei ZHdK noch nicht genutzt 
- Tritt ein User (wieder oder neu) ein, kann er anhand dieses ID mit einer allfällig bestehenden passenden Person verbunden werden
- Diese Modellanpassung soll bereits vor dem aktiven Sync umgesetzt werden. 

#### Begriffe

- __IID__: Kombischlüssel Institution + Institutional ID
- __Domänen-Benutzer__ oder __Gebundener Benutzer__: Benutzer welche einem externen Auth System entstammen und eine IID haben (`user.institutional_id IS NOT NULL`)
- "Eigenständiger Benutzer" aka "ungebundener Benutzer" aka "Madek-Benutzer" = Benutzer welche nicht einem externen Auth System entstammen bzw. keine IID haben (`user.institutional_id IS NULL`)

(Beachte, dass eine Madek-Instanz auch eine Auth-Anbindung haben könnte, welche nicht via IID synchronisiert, sondern z.b. via E-Mail oder Loginname. Solche Benutzer erscheinen dann als "eigenständig". Das spielt aber für das folgende Konzept keine weitere Rolle). 

#### Prämissen

- Pro reale Person kann es zwei Benutzer geben: je einen Domänen-Benutzer und einen Madek-Benutzer (theoretisch auch mehrere Madek-Benutzer, aber niemals mehrere Domänen-Benutzer)
- Personen sollen im Frontend selbsterklärend sein (d.h. es soll keine Abfrage auf den Benutzer nötig sein, um die nötigen Informationen darzustellen)

#### Vorgeschlagene Variante

- Der Fremdschlüssel `user.person_id` wird beibehalten und bleibt zwingend für alle Benutzer (NOT NULL)
- IID für Benutzer gibt es nur im Kontext der Domäne

Die Konsistenz zwischen IID-Paaren und Fremdschlüssel wird durch folgende Regeln in der DB abgesichert:
- Jeder Benutzer muss eine Person referenzieren (NOT NULL, wie bisher)
- Domänen-Benutzer muss Person mit identischer Domänen-IID referenzieren (CONSTRAINT TRIGGER, neu)
- Eigenständiger Benutzer kann beliebige Person referenzieren (mit oder ohne Domänen-IID)
- IID ist sowohl innerhalb Benutzer wie Personen UNIQUE (wie bisher)

Ausserdem darf keine Person/Benutzer-Kombination mit identischer Domänen-IID existieren, welche nicht per FK verbunden sind. Diese Regel ist aufgrund obiger Regeln automatisch erfüllt. 

Domänen-Benutzer und -Personen werden durch durch den Sync erstellt, daher ist normalerweise keine manuelle Arbeit erforderlich, um die IID-Konsistenz sicherzustellen. 

Q&A
- Q: Kann man bei Nicht-Domänen-Personen manuell ein ID zur Disambiguierung im Frontend hinterlegen? A: Das ist nicht empfohlen, aber auch nicht verboten.  

#### Use Cases

- Sync
  - Sync Create/Update (bzw. vorläufig Ad-hoc-Sync bei Login via externem Auth System) -> leicht modifiziert ggü. bisher
    - User finden anhand IID
      - Wenn nicht vorhanden: erstellen
      - Wenn vorhanden: aufdatieren
      - Felder: E-Mail, Login, Vorname, Nachname
    - Person finden anhand IID
      - Wenn nicht vorhanden: erstellen
      - Wenn vorhanden: vorläufig nichts tun. Vor/Nachname nicht ändern!
  - Sync Delete
    - Kommt erst mit dem aktiven Sync, dann nochmals genauer anschauen
    - Klar ist, dass nach dieser Variante die Person nicht vor dem Benutzer gelöscht werden kann
    - Personen mit Domänenbezug müssen die Information tragen, ob sie aktuell in der Datenquelle bestehen und wann zuletzt
- Admin-Webapp
  - Benutzer
    - Eigenständiger Benutzer erstellen mit neuer Person -> wie bisher
    - Eigenständiger Benutzer erstellen mit bestehender Person -> wie bisher
    - Eigenständiger Benutzer mutieren -> wie bisher
    - Eigenständiger Benutzer löschen -> wie bisher
    - Domänen-Benutzer erstellen -> nicht möglich (wie bisher)
    - Domänen-Benutzer mutieren -> wie bisher (möglich, aber nicht unbedingt sinnvoll)
    - Domänen-Benutzer löschen -> wie bisher (möglich, aber nicht unbedingt sinnvoll)
  - Personen
    - Person erstellen
      - Es kann fakultativ eine IID (z.B. "zhdk.ch" + Evento-ID) eingetragen werden (sofern keine andere Person mit dieser IID existiert)
    - Person mutieren
      - IID kann geändert oder entfernt werden, sofern kein Benutzer verbunden ist
    - Person löschen
      - Wie bisher: Person kann nur gelöscht werden, wenn kein Benutzer verbunden ist
    - Personen zusammenführen
      - Erlaubte Kombinationen von Merge Victim (Person 1) und Target (Person 2)
        - Person 1 ohne IID >> Person 2 ohne IID
        - Person 1 ohne IID >> Person 2 mit IID
        - 2 Personen mit IID können nicht gemerget werden!
- Webapp
  - Person erstellen (via Auswahldialog)
    - Heikler Punkt. Hier entstehen nichtidentifizierte Personen. Wir akzeptieren das mal. 
- API
  - TBD

***
