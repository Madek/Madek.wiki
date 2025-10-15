Datenabhängigkeiten und Bedingungen der Entitäten, Restriktionen beim Entfernen von Daten

# Abhängigkeiten
## Medieneintrag
- Creator
- Responsible (User / Delegation)
- Zugriffsberechtigungen User
- Zugriffsberechtigungen Gruppen
- Zugriffsberechtigungen API
- sprechende URL
- Vertrauliche Links
- Sets
- übergeordneter Medieneintrag
- untergeordneter Medieneintrag
- Badge (Metadatum)
- Media-File

## Collection (Set)
- Creator
- Responsible (User / Delegation)
- Zugriffsberechtigungen User
- Zugriffsberechtigungen Gruppen
- Zugriffsberechtigungen API
- sprechende URL
- enthaltene Sets
- enthaltene Medieneinträge
- übergeordnetes Set
- Preview-Medieneintrag
- Feature-Medieneintrag
- Badge (Metadatum)

## User
- Medieneinträge Creator
- Medieneinträge Verantwortung
- Set Creator
- Set Verantwortung
- Token
- Notifikationen
- API Client
- Gruppen
- Delegation User
- Delegation Supervision
- Media-File


## Person
- Creator
- Updator
- Rollen
- Personennennungen in Medieneinträgen
- Personennennungen in Sets

## Keyword
- Metakey
- Medieneintrag
- Set
- Creator
- Updator ???

## Role
- Person ?
- Rollenliste
- Medieneintrag
- Set
- Creator
- Updator

## Metakey
- Creator
- Updator
- Vokabular
- Kontext
- enthaltene Metadaten

## Metadata
- Metakey
- Medieneintrag
- Set
- Creator ?
- Updator ?

## Delegation
- Supervisor User
- User
- Gruppen
- Creator ?
- Updator ?

## Media-File
- User
- Medieneintrag
- Previews
- Original-File

***

# Löschabhängigkeiten

## User
### erforderlich
- Medieneinträge als Ersteller
- Medieneinträge als Verantwortlicher
- Sets als Ersteller
- Sets als Veranwortlicher
- API-Clients als Verantwortlicher
- Delegation als Supervisor
- Person
- login
- E-Mail
- Media-File

### wird gemeinsam entfernt
- Einzelberechtigungen
- Zugehörigkeit zu Gruppen
- zugehöriges Media-File (=> File und Previews)

### Löschen blockiert
- Medieneinträge als Ersteller
- Medieneinträge als Verantwortlicher
- Sets als Ersteller
- Sets als Verantwortlicher
- API-Clients als Verantwortlicher
- Delegation als Supervisor
- ev. letzter User in Arbeitsgruppe (Group) ???


## Person (`SinglePerson` & `PeopleGroup`) [nur Merge möglich wenn verwendet]
### erforderlich
- Nennung in Medieneinträgen (via Metakey)
- Nennung in Sets (Collections) (via Metakey)

### wird gemeinsam entfernt
- zugehörige URLs Personenseite

### Löschen blockiert
- eingesetzt in Medieneintrag (via Metadatum / Metakey)
- eingesetzt in Set (via Metadatum / Metakey)


## Rollen [nur Merge möglich wenn verwendet]
### erforderlich
- Creator (User)
- Updator (User)

### wird gemeinsam entfernt
- .

### Löschen blockiert
- eingesetzt in Medieneintrag (via Metadatum / Metakey)
- eingesetzt in Set (via Metadatum / Metakey)


## Person (``PeopleInstitutionalGroup`) [nur Merge möglich wenn verwendet]
tbd.


## Delegation
### erforderlich
- Supervisor User
- Gruppen ????
- User ????
- Creator
- Updator

### wird gemeinsam entfernt
- .

### Löschen blockiert
- Supervisor User
- Gruppen ???

## Medieneintrag  [hier löschen starten]
### erforderlich
- User als Ersteller
- User als Verantwortlicher
- Gruppenberechtigungen

### wird gemeinsam entfernt
- Sprechende URL
- vertraulicher Link
- Personenberechtigungen
- Gruppenberechtigungen
- API-Freigaben
- Metadaten
  - Keywordzuweisungen
  - Personennennungen
  - Rollennennnungen
- Medien-File inkl. 
  - Orginal-File
  - Previews
- ggf. Setzuweisungen  ?????

### Löschen blockiert
nix

## Set  [hier starten]
### erforderlich
- User als Ersteller
- User als Verantwortlicher

### wird gemeinsam entfernt
- Sprechende URL
- Personenberechtigungen
- Gruppenberechtigungen
- API-Freigaben
- Metadaten
  - Keywordzuweisungen
  - Personennennungen
  - Rollennennnungen
- ggf. Setzuweisungen  ?????
- ggf. Medieneintragzuweisungen  ?????
- Preview-Medieneintrag
- Feature-Medieneintrag

### Löschen blockiert
nix

## Vokabular
### erforderlich
- Metakey

### wird gemeinsam entfernt
- Einzelberechtigungen
- Gruppenberechtigungen
- API-Freigaben

### Löschen blockiert
- Meta-Key
- ggf. Settings (erforderliche Sets)


## Kontext
### erforderlich
- Metakey

### Löschen blockiert
- Meta-Key
- ggf. Settings (erforderliche Sets)


## Metakey
### erforderlich
- Metadata  ???
- Creator
- Updator

### wird gemeinsam entfernt
- .

### Löschen blockiert
- Metadata


## Metadatum
### erforderlich
- Creator
- Updator
- ggf. Keyword
- ggf. Person

### wird gemeinsam entfernt
- .

### Löschen blockiert
(löschen nur über Webapp möglich) ???


## Keyword [nur Merge möglich wenn verwendet]
### erforderlich
- Nennung in Medieneinträgen (via Metakey)
- Nennung in Sets (Collections) (via Metakey)
- Creator
- Updator

### wird gemeinsam entfernt
- .

### Löschen blockiert
- eingesetzt in Medieneintrag (via Metadatum / Metakey)
- eingesetzt in Set (via Metadatum / Metakey)


## Gruppen
### erforderlich
- Created
- Updated

a) Login-Gruppen (AuthenticalGroup)
=> leer möglich

b) Institutionelle Gruppen (InstitutionalGroup)
=> leer möglich

c) Arbeitsgruppen (Group)
=> wird gelöscht wenn letzter User entfernt wird

### löschen blockiert
- Gruppe verwendet in Delegation
- Gruppe verwendet in Medieneintrag Gruppenberechtigungen


## API
### erforderlich
- Verantwortlicher

### wird gemeinsam entfernt
nix

### Löschen blockiert
- Berechtigungen in Medieneinträgen  ????
- Berechtigungen in Sets  ????
- Berechtigungen in Vokabularen  ????


## Media-File
### erforderlich
- Uploader (User)
- Previews
- Originalfile

### wird gemeinsam entfernt
- Previews
- Originalfile

### Löschen blockiert
(löschen individuell nicht möglich)


## Previews
### erforderlich
- Previewobjekt

### wird gemeinsam entfernt
- Previewobjekt

### Löschen blockiert
nix (nur in Admin App möglich !)
