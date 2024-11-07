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

### 2024-10-09 Wie werden lokale User gemanaged ?
![image](https://github.com/user-attachments/assets/e3e415d5-bdbe-48bb-ba3c-a181021e4f2e)

## Konzepte

### Detailansicht Entwürfe (21.10.2024)

#### User

![image](https://github.com/user-attachments/assets/7d24c993-4d1e-4f28-9037-8e47e11dbaee)

#### Person

![image](https://github.com/user-attachments/assets/e9586a81-b716-45f9-bf17-a79171975b17)

### Umsetzungskonzept Personen-User-Modellanpassung (22.10.2024)

Die Modellanpassung soll bereits vor dem aktiven Sync umgesetzt werden. 

#### Begriffe

- __IID__: Kombischlüssel Institution + Institutional ID
- __Domänen-Benutzer__ oder __Gebundener Benutzer__: Benutzer welche einem externen Auth System entstammen und eine IID haben (`user.institutional_id IS NOT NULL`)
- "Eigenständiger Benutzer" aka "ungebundener Benutzer" aka "Madek-Benutzer" = Benutzer welche nicht einem externen Auth System entstammen bzw. keine IID haben (`user.institutional_id IS NULL`)

(Beachte, dass eine Madek-Instanz auch eine Auth-Anbindung haben könnte, welche nicht via IID synchronisiert, sondern z.b. via E-Mail oder Loginname. Die Benutzer erscheinen dann als "eigenständig". Das spielt aber für das folgende Konzept keine weitere Rolle). 

#### Prämissen

- Pro reale Person kann es zwei Benutzer geben: je einen Domänen-Benutzer und einen Madek-Benutzer (theoretisch auch mehrere lokale Madek-Benutzer, aber niemals mehrere Domänen-Benutzer)
- Personen sollen im Frontend selbsterklärend sein (d.h. es soll keine Abfrage auf den Benutzer nötig sein, um die nötigen Informationen darzustellen)

#### Vorgeschlagene Variante

- Der Fremdschlüssel `user.person_id` wird beibehalten und bleibt zwingend für alle Benutzer (NOT NULL)
- IID für Benutzer gibt es nur im Kontext der Domäne

Die Konsistenz zwischen IID-Paaren und Fremdschlüssel wird durch folgende Regeln in der DB abgesichert:
- Jeder Benutzer muss eine Person referenzieren (NOT NULL, wie bisher)
- Domänen-Benutzer muss Person mit identischer Domänen-IID referenzieren (CONSTRAINT TRIGGER, neu)
- Lokaler Benutzer kann beliebige Person referenzieren (mit oder ohne Domänen-IID)
- IID ist sowohl innerhalb Benutzer wie Personen UNIQUE (wie bisher)

Ausserdem darf keine Person/Benutzer-Kombination mit identischer Domänen-IID existieren, welche nicht per FK verbunden sind. Diese Regel ist aufgrund obiger Regeln automatisch erfüllt. 

Domänen-Benutzer und -Personen werden durch durch den Sync erstellt, daher ist normalerweise keine manuelle Arbeit erforderlich, um die IID-Konsistenz sicherzustellen. 

Q&A
- Wie kann man bei Nicht-Domänen-Personen manuell ein ID zur Disambiguierung im Frontend hinterlegen? Das ist nicht empfohlen, aber auch nicht verboten.  

#### Use Cases

- Sync
  - Sync Create/Update (bzw. vorläufig Ad-hoc-Sync bei Login via externem Auth System) -> leicht modifiziert ggü. bisher
    - User finden anhand IID
      - Wenn nicht vorhanden: erstellen
      - Wenn vorhanden: aufdatieren
      - Felder: E-Mail, Login, Vorname, Nachname
    - Person finden anhand IID
      - Wenn nicht vorhanden: erstellen
      - Wenn vorhanden: aufdatieren
      - Felder: Vorname, Nachname (TBD: nur bei Erstellung?)
  - Sync Delete
    - Kommt erst mit dem aktiven Sync, dann nochmals genauer anschauen
    - Klar ist, dass nach dieser Variante die Person nicht vor dem Benutzer gelöscht werden kann
    - Personen mit Domänenbezug müssen die Information tragen, ob sie aktuell in der Datenquelle bestehen und wann zuletzt
- Admin-Webapp
  - Benutzer
    - Lokalen Benutzer erstellen mit neuer Person -> wie bisher
    - Lokalen Benutzer erstellen mit bestehender Person -> wie bisher
    - Lokalen Benutzer mutieren -> wie bisher
    - Lokalen Benutzer löschen -> wie bisher
    - Domänen-Benutzer erstellen -> nicht möglich (wie bisher)
    - Domänen-Benutzer mutieren -> wie bisher (möglich, aber nicht unbedingt sinnvoll)
    - Domänen-Benutzer löschen -> wie bisher (möglich, aber nicht unbedingt sinnvoll)
  - Personen
    - Person erstellen
      - Es kann fakultativ eine IID (z.B. "zhdk.ch" + Evento-ID) eingetragen werden (sofern keine andere Person mit dieser IID existiert)
    - Person mutieren
      - IID kann geändert oder entfernt werden (zurück auf "local"), sofern kein Benutzer verbunden ist
    - Person löschen
      - Wie bisher: Person kann nur gelöscht werden, wenn kein Benutzer verbunden ist
    - Personen zusammenführen
      - Erlaubte Kombinationen von Merge Victim (Person 1) und Target (Person 2)
        - Person 1 ohne IID >> Person 2 ohne IID
        - Person 1 ohne IID >> Person 2 mit IID
        - 2 Personen mit IID können nicht gemerget werden!
- Webapp
  - Person erstellen (via Auswahldialog)
    - Heikler Punkt. Hier entstehen nichtidentifizierte Personen. In der Phase vor Umsetzung des Aktiv-Syncs kann es sich dabei auch um ZHdK-Angehörige handeln. Wie lösen wir das? Idee 1: User muss eine kurze Beschreibung hinterlegen, welche nur in der Admin-Webapp ersichtlich ist. Im Admin gibt es eine Liste mit Personen, welche neu über die Webapp erstellt wurden. Die Redaktion muss dann diese Personen recherchieren und sauber einordnen (IID hinterlegen oder GND etc.), dann quittieren. 
- API
  - TBD

***
