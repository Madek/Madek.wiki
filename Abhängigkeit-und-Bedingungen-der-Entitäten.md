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
- Badge (Metadatum)

## Person
- Creator
- Updator
- Rollen
- Personennennungen in Medieneinträgen
- Personennennungen in Sets

## Keyword
- Creator
- Updator

Role
- Creator
- Updator

Metakey
- Creator
- Updator
- Vokabular
- Kontext
- enthaltene Metadaten

Metadata
- Metakey
- Medieneintrag
- Set

Delegation
- Supervisor User
- User
- Gruppen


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

### wird gemeinsam entfernt
- Einzelberechtigungen
- Zugehörigkeit zu Gruppen

## Person [nur Merge möglich wenn verwendet]
### erforderlich
- Nennung in Medieneinträgen (via Metakey)
- Nennung in Sets (Collections) (via Metakey)

### wird gemeinsam entfernt
- Creator
- Updator
- zugehörige URLs

## Rollen [hier starten]


## Delegation
### erforderlich
- Supervisor User
- Gruppen ????
- User ????

### wird gemeinsam entfernt
- Creator
- Updator

## Medieneintrag  [hier starten]
### erforderlich
- User als Ersteller
- User als Verantwortlicher
- Gruppenberechtigungen

### wird gemeinsam entfernt
- Sprechende URL
- vertraulicher Link
- Personenberechtigungen
- Gruppenberechtigungen

## Set  [hier starten]
### erforderlich
- User als Ersteller
- User als Verantwortlicher

### wird gemeinsam entfernt
- Sprechende URL

Vokabular
### erforderlich
- Metakey

### wird gemeinsam entfernt
- Einzelberechtigungen
- Gruppenberechtigungen
- API-Berechtigungen

## Kontext
### erforderlich
- Metakey

## Metakey
### erfoderlich
- Metadata

### wird gemeinsam entfernt
- Creator
- Updator

Metadata
### erforderlich
- Keyword

Keyword [nur Merge möglich wenn verwendet]
### erforderlich
- Nennung in Medieneinträgen (via Metakey)
- Nennung in Sets (Collections) (via Metakey)

### wird gemeinsam entfernt
- Creator
- Updator


## Gruppen
### erforderlich
- User

a) Login-Gruppen (AuthenticalGroup)
=> leer möglich

b) Institutionelle Gruppen (InstitutionalGroup)
=> leer möglich

c) Arbeitsgruppen (Group)
=> wird gelöscht wenn letzter User entfernt wird


## API
### erforderlich
- Verantwortlicher

### wird gemeinsam entfernt
- Berechtigungen in Medieneinträgen  ????
- Berechtigungen in Sets  ????
- Berechtigungen in Vokabularen  ????