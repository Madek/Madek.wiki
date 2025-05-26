## Rollen für Personen
Personen können mit Rollen versehen werden.

Zur weiteren Einordnung des Beitrags einer Person in Bezug auf das Medienobjekt, können Personen mit Rollen (Funktionen) versehen werden. So können z.B. bei einem Film die Credits abgebildet werden (Regie, Schauspiel, Script, Musik etc.), bei einer Konzertaufführung die Instrumente und Leitung (Leitung, Komposition, Violine, Kontrabass, Cello etc.), bei einer Performance die Akteure (Performance, Kamera etc.) oder bei einem Objekt die Produktion (Konzept, Prototyp, Schreiner, Maler etc.) usw.


### Anforderungen
#### Allgemein
- Personen können optional mit Rollen versehen werden. Es kann auch Personen ohne die Rollenmöglichkeit geben.
- Die Autorschaft in Madek-Core kann ebenfalls mit Rollen versehen werden

#### Admin App
- Rollen sind in einer Auswahlliste vorgegeben
- Es kann gewählt werden, ob die Auswahlliste nur in der Admin App definiert oder durch User in den Webapp ergänzt werden kann
- Es kann eine Rollenliste zu mehreren Metakeys zugeordnet werden, z.B. die selbe Liste für Autorschaft, Medienersteller und weitere Beteiligte.
- Rollen sind in mehreren Seitensprachen verfügbar, als Übersetzung je nach gewählter Seitensprache
- doppelte Rollen-Einträge können gemerged werden
#### Webapp-Redaktion
- Einer Person können mehrere Rollen zugewiesen werden
- Ist die Rollenliste als erweiterbar definiert (Admin App), können weitere Rollen erfasst werden

#### Webapp-Ausgabe
- Sind mehrere Rollen einer Person zugewiesen, werden sie in der Webapp zusammengefasst ausgegeben, sofern die Person mit ihren Rollen in der Sortierung unmittelbar hintereinander steht
- Rollen werden als Bubble ausgegeben, farblich abgerenzt von der Personen- und Keyword-Bubbles
- Rollen Bubbles sind verlinkt zu der Personen-Seite mit aktivem Filter der betreffenden Rolle
