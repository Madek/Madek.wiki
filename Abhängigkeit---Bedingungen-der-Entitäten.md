Datenabhängigkeiten und Bedingungen der Entitäten, Restriktionen beim Entfernen von Daten

# Abhängigketen
## Medieneintrag
- Creator
- Responsible (User / Delegation)
- Zugriffsberechtigungen User
- Zugriffsberechtigungen Gruppen
- sprechende URL
- Vertrauliche Links

## Collection (Set)
- Creator
- Responsible (User / Delegation)
- Zugriffsberechtigungen User
- Zugriffsberechtigungen Gruppen
- sprechende URL

## Person
- Creator
- Updator
- Rollen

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

Metadata
- Metakey

# Löschabhängigkeiten

## User
erforderlich
- Medieneinträge als Ersteller
- Medieneinträge als Verantwortlicher
- Sets als Ersteller
- Sets als Veranwortlicher
- API-Clients als Verantwortlicher
- Delegation als Supervisor

wird gemeinsam entfernt
- Einzelberechtigungen
- Gruppenzugehörigkeit

## Person
### erforderlich
- Nennung in Medieneinträgen
- Nennung in Sets (Collections)

### wird gemeinsam entfernt
- Creator
- Updator

## Rollen [hier starten]


## Medieneintrag  [hier starten]
### erforderlich
- User als Ersteller
- User als Verantwortlicher

### wird gemeinsam entfernt
- Sprechende URL
- vertraulicher Link

## Set  [hier starten]
### erforderlich
- User als Ersteller
- User als Verantwortlicher

wird gemeinsam entfernt
- Sprechende URL

Vokabular
### erforderlich
- Metakey

### wird gemeinsam entfernt
- Einzelberechtigungen
- Gruppenzugehörigkeit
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
erforderlich
- Keyword

Keyword [hier starten]
### wird gemeinsam entfernt
- Creator
- Updator

