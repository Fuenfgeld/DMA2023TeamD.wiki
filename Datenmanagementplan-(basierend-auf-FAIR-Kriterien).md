[Issue#27](https://github.com/Fuenfgeld/DMA2023TeamD/issues/27)

## **Inhaltsverzeichnis**

### **1.** [Administrative Daten](#1-administrative-daten)

### **2.** [Verantwortlichkeiten (Kontaktdaten)](#2-verantwortlichkeiten-kontaktdaten)

### **3.** [Datenmanagement](#3-datenmanagement)

> #### **3.1** [Datenerhebung (Daten generieren und bearbeiten)](#31-datenerhebung-daten-generieren-und-bearbeiten)

> #### **3.1.1** [Beschreibung der zu erhebenden Forschungsdaten](#311-beschreibung-der-zu-erhebenden-forschungsdaten)

> #### **3.1.2**[Verarbeitungsschritte der Rohdaten und Datenanalyse](#312-verarbeitungsschritte-der-rohdaten-und-datenanalyse)

> #### **3.1.3** [**Maßnahmen zur Qualitätssicherung**](#313-maßnahmen-zur-qualitätssicherung)

> #### **3.2** [**Datenspeicherung und Datenzugriff**](#32-datenspeicherung-und-datenzugriff)

> #### **3.2.1** [**Datenorganisation inklusive Versionierung**](#321-datenorganisation-inklusive-versionierung)

> #### **3.2.2** [**Datenerhaltung (inkl. Speicherung und Backup)**](#322-datenerhaltung-inkl-speicherung-und-backup)

> #### **3.2.3** [**Zugriffssicherheit**](#323-zugriffssicherheit)

> #### **3.3** [**Datendokumentation und Metadaten erstellen**](#33-datendokumentation-und-metadaten-erstellen)

> #### **3.4** [**Data Sharing**](#34-data-sharing)

> #### **3.4.1** [**Publikation, Verfügbarmachung der Daten**](#341-publikation-verfügbarmachung-der-daten)

> #### **3.4.2** [**Langzeitarchivierung**](#342-langzeitarchivierung)




## **1. Administrative Daten**

|Projekt ID|WS_2022_23_DTeam|
| :- | :- |
|Projektname|ReHealthCo|
|Projekttitel|Relation between Health and Cost|
|Projektbeschreibung mit Datensatzbeschreibung|<p>*Die (synthetischen) Patientendaten werden generiert, um die Datenstruktur eines Gesundheitssystems darzustellen. Neben der Darstellung der Anamnese von Patienten und dem Teilen von Patientenbefunden zwischen den Krankenhäusern werden die Daten auch für die Abrechnung der Krankenkasse benutzt. Außerdem kann auf die Datenbank zurückgegriffen werden, um medizinische Fragestellungen zu beantworten, da eine Vielzahl von Daten von Patienten mit unterschiedlichen Krankheitsbildern vorliegt. In diesem Projekt wird untersucht ob es für Patienten einen Zusammenhang zwischen Kosten und Gesundheit gibt.*</p><p>*Anhand der Datenbank ist es allen Zugriffsberechtigten möglich medizinische Fragestellungen beantworten, ohne vorher eigene Daten sammeln zu müssen.*</p>|
|Projektlaufzeit (Beginn/Ende)|09.01. bis 17.02.2023|
|Forschungsförderer und –programm bzw. Eigenfinanzierung|Eigenfinanzierung|
|Projektleiter|Dr. rer. nat. Maximilian Fünfgeld|
|Studienleiter (Principal Investigator), falls bekannt ORCID|n.a.|
|Zuständige Ethikkommission,<br>Votum|n.a.|
|Relevante Policies (falls vorhanden)|<p>*Research Data Policy:*</p><p>*Richtlinien für das Management von Forschungsdaten*</p><p>*Z.B. DIZ Geschäftsordnung/Nutzungsordnung*</p>|
|Zu beachtende Vorgaben von Dritten, optional|n.a.|
|Geplantes Publikationsdatum / Zeitraum der Datenpublikation|17.02.2023|
|Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung)|keine|
|Datum der Erstellung/Änderung DMP, Version|<25-01-2023, Version 1.1>|


## **2. Verantwortlichkeiten (Kontaktdaten)**


|Rolle|Name / Kontaktdaten|Kommentar|
| :- | :- | :- |
|Ärztin|Dr. med. Sabine Sayegh-Jodehl|Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“
|Ärztin|Tatjana Groß|Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>tatjana.gross@master-bids.de|
|Forscher|Jan Eric Schoberer|Student im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>jan.eric.schoberer@master-bids.de|




## **3. Datenmanagement**

### **3.1 Datenerhebung (Daten generieren und bearbeiten)**

#### **3.1.1 Beschreibung der zu erhebenden Forschungsdaten**

* Folgende Variablen werden erhoben: ???GESAMTE KOSTEN, KOSTEN KRANKENKASSE, KOSTEN EIGENBETEILIGUNG; ALTER DER PATIENTEN, ANZAHL AN DIAGNOSEN ÜBER DIE LEBENSSPANNE, ANZAHL DER MEDIKAMENTE/ PROZEDUREN???

* Die Forschungsdaten werden erfasst über ???GOOGLE COLAB???

* Oder: Eine Sekundäranalyse erfolgt auf existierenden Datenbeständen …

Den Ursprung der Daten, anhand welcher die Fragestellung analysiert werden soll, bilden synthetische Patientendaten. Diese werden vom Synthea<sup>TM</sup> bezogen. In Synthea<sup>TM</sup> werden synthetische Patientendaten generiert, welche die vollständige Anamnese der Patienten darstellen soll. (Da es sich um synthetische Patientendaten handelt, ist es nicht notwendig, dass Einverständniserklärungen der Patienten eingeholt werden.) Bei realen Patienten muss sonst darauf geachtet werden, dass ???DIE DATEN ANONYMISIERT VORLIEGEN UND SICH AN DIE DSGVO GEHALTEN WIRD??? - WIRD NOCH BEARBEITET.

Verweis auf Quelldaten und auf Synthea<sup>TM</sup>
Datenspeicherung (Drive) und Datenverfügbarkeit

#### **3.1.2 Verarbeitungsschritte der Rohdaten und Datenanalyse**

* Im Projekt wird sich auf die Daten in den Datenbanken: 'Asthma', 'Covid19' und 'Metabolic_Syndrom_Disease' bezogen. In den Datenbanken wird sich wiederum auf die Relationen 'patients', 'conditions', 'observations', 'medication' und 'procedures' bezogen. 

* Verknüpfung zu ??? Stammdaten sind untergliedert in [COVID19](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Daten-im-Modul-COVID-19), [Asthma](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Daten-im-Modul-Asthma) und [metabolic_syndrom_disease](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Daten-im-Modul-metabolic_syndrome_disease) ???

* Verknüpfung zu [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#datenbankschema)

* Datenverarbeitung .csv Quelldaten (SQL Panada?)

* Transkription, Bereinigung, Anonymisierung

* Die statistische Analyse erfolgt mit …


#### **3.1.3 ???MAßNAHMEN DER QUALITÄTSSICHERUNG???**

* Die Qualität der Daten wird überprüft auf … mittels …

### **3.2 Datenspeicherung und Datenzugriff**

#### **3.2.1 Datenorganisation inklusive Versionierung**

* Die Ordnerstruktur ist hierarchisch klar organisiert.

* Dateien sind eindeutig identifiziebar und versioniert gemäß der Namenskonvention:

* *Projektname* *Datensatzname* *ID_Version*

* Die Daten werden mit den Formaten xy,generiert, xy aufbewahrt und xy verfügbar gemacht.


#### **3.2.2 Datenerhaltung (inkl. Speicherung und Backup)**

* Speicherung der Rohdaten vorerst im .csv Format auf Google drive

* aus Rohdaten Generierung von Stammdaten durch Auswahl von geeigneten Attributen

* Speicherung und Backup werden während der Projektlaufzeit durch den Studienleiter/Projektleiter in Kooperation mit dem HLZ sichergestellt.

* Das Backup erfolgt 1mal wöchentlich.


#### **3.2.3 Zugriffssicherheit**

* Technische und organisatorische Schutzmaßnahmen der Daten (Verschlüsselung, Passwortschutz, Firewall, …), auch während des Transfers

* Beschreibung des Rechtemanagements (Beratung IT?)

### **3.3 Datendokumentation und Metadaten erstellen**

* Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in … in Zusammenarbeit mit …

* Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy

  * Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
    * Auflistung aller generierten relevanten (Roh-) Datensätze 
      * patients
      * conditions
      * observations
      * medications
      * procedures
    * Auflistung aller relevanten Methoden, Programme, log-files
      * Google Colaboratory
      * GitHub
      * SQLite
    * Auflistung der Ergebnisdateien

* Metadaten werden in einem XML Schema zur Verfügung gestellt.

### **3.4 Data Sharing**

#### **3.4.1 Publikation, Verfügbarmachung der Daten**

* Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann beantragt werden über …


* Die Verfügbarmachung und Bereitstellung der Daten erfolgt über das Repositorium xx.

* Lizenztyp: Creative Commons CC BY Lizenz.

* Urheberrechte: ?

#### **3.4.2 Langzeitarchivierung**

* Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über das HLU in der heiCloud der Universität Heidelberg. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für xx Jahre wo abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal xx GB.

* Zusätzlich werden alle Daten intern abgelegt unter …

* Quelldaten: noch nicht anonymisiert

* Öffentliche Daten: Patienten sind anonym - Pseudonym verwendet