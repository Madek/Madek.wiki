# Delegation

siehe [#206](https://github.com/Madek/Madek/issues/206)

## Funktionserweiterung

Verantwortlichkeit (Alle Rechte) und Personen-Zugriffsberechtigungen (inkl. Änderung der Zugriffsberechtigungen) sind limitiert auf Einzelpersonen. Ausserdem sind Änderungen von institutionellen Funktionen der Verantwortlichkeit bzw. Zugriffsberechtigungen sehr umständlich und aufwendig: es müssen die Rechte der einzelnen Elemente übertragen werden.

Mittels Delegations sollen Einzelpersonen (oder Gruppen) mit institutionellen Aufgaben einfacher zu mutieren sein und Verantwortlichkeit und Personen-Berechtigungen sollen auf mehrere Personen abgestützt werden können.


## Anforderungen

### Erstellung und Bearbeitung (Admin App)
- Delegations werden in der Admin App erstellt, mutiert und gelöscht.
- Die Bezeichnung für Delegations kann frei gewählt werden.
- Jede Delegation kann mit einem Admin-Kommentar versehen werden. Dieser Kommentar ist nur in der Admin App sichtbar.
- Delegations können Einzelpersonen oder Gruppen zugewiesen werden, sie können auch ohne User bestückt bleiben.
- Delegations müssen über mindestens einen Supervisor-User verfügen.

### Anwendung (Webapp)
- Delegations können anstelle Einzelpersonen bei Verantwortlichkeit und Einzelpersonen-Berechtigungen ausgewählt werden.
- Alle durch die Delegation berechtigten User bekommen dieselben Berechtigungen, wie wenn sie über Einzelperson-Berechtigungen legitimiert würden.
- Die Verantwortlichkeit von Delegations kann übertragen werden wie bei Einzelpersonen.
- Bei der Übertragung der Verantwortlichkeit kann die Delegation als Einzelperson-Berechtigung bestehen bleiben. Diese Einstellung ist voreingestellt, kann vom User für die einzelnen Berechtigungsstufen abgewählt werden.

### API
- [ ] _**ToDo**_ Die Delegations sind in der API sichtbar.
- [ ] _**ToDo**_ In der API kann die Verantwortlichkeit sowohl auf Medieneinträge wie auf Sets pro User abgefragt werden unabhängig, ob die Berechtigung über Einzelberechtigung oder Delegation erteilt wurde.

### Notifikationen (Webapp)
- Notifikationen müssen auch für Delegations funktionieren (siehe -> Notifikationen)

### Notifkationen (Notifikationen Admin App)
- Bei den Delegations können unterschiedliche Notifkationseinstellungen gesetzt werden:
  - Notifikationen an alle Delegations-Mitglieder
  - Notifikationen nur an Supervisor(en)
  - Notifikationen an eine unpersönliche E-Mail-Adresse: anstelle an eine User-Email-Adresse können Notifikationen an eine Institutionelle Adresse geschickt werden (Ticket-System etc.).

Details
```
+--------------------------------++-----------------------------------------------------------------------+
| Notification settings          || Entities to be notified                                               |
+================================++=======================================================================+
| All members | DG Email defined || Supervisors | Sv mail | Users | Ur mail | Groups | Gp mail | DG Email |
+-------------+------------------++-------------+---------+-------+---------+--------+---------+----------+
| true        | no               || yes         | setting | yes   | setting | yes    | setting | no       | *)
| true        | yes              || yes         | no      | yes   | no      | yes    | no      | yes      |
| false       | no               || yes         | setting | no    | no      | no     | no      | no       |
| false       | yes              || yes         | no      | no    | no      | no     | no      | yes      |
+-------------+------------------++-------------+---------+-------+---------+--------+---------+----------+
*) Avoid multiple Emails for Supervisors, if Supervisor is also Group Member or listet as User
DG = Delegation
Sv = Supervisor
Ur = User
Gp = Group
```
Umsetzung siehe [#551](https://github.com/Madek/Madek/issues/551)