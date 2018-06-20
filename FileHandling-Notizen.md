File Handling Rewrite in Madek
==============================

Link Refinement Filehandling 20.06.2018: https://github.com/Madek/madek/issues/105

MFA & TS 2018-06-13


Storage & Auslieferung via HTTP
-------------------------------

* Berücksichtung der Berechtigungen
* Upload 

### Typen

1. Database
2. S3
3. File-System (ev. ersetzt durch S3, auch intern)

#### Details Auslieferung

* pending: offene Verbindung (lazy, on the fly)


Previews Anfertigen (Transcoding)
---------------------------------

* "stateful machine"
* configurable 
* open, workers with traits like in Cider-CI

### PDF
* Eigene Infrastruktur

### Bilder
* Eigene Infrastruktur

### Video
* Zencoder
* Eigene Infrastruktur 

### Audio
* Zencoder
* Eigene Infrastruktur 


Notizen, Stichworte 
-------------------

* Content addressable storage
* Metadaten Extraktion, eventuell in Transcoding Infrastruktur einbauen