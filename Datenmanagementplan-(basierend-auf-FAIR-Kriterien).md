[#27](https://github.com/Fuenfgeld/DMA2023TeamD/issues/27)

## **Inhaltsverzeichnis**

**1.** [**Administrative Daten**](#1-administrative-daten)

**2.** [**Verantwortlichkeiten (Kontaktdaten)**](#2-verantwortlichkeiten-kontaktdaten)

**3.** [**Datenmanagement**](#3-datenmanagement)

 - **3.1** [Datenerhebung (Daten generieren und bearbeiten)](#31-datenerhebung-daten-generieren-und-bearbeiten)

 - **3.2** [Datenspeicherung und Datenzugriff](#32-datenspeicherung-und-datenzugriff)

   - **3.2.1** _[Datenorganisation inklusive Versionierung](#321-datenorganisation-inklusive-versionierung)_

   - **3.2.2** _[Datenerhaltung (inkl. Speicherung und Backup)](#322-datenerhaltung-inkl-speicherung-und-backup)_

   - **3.2.3** _[Zugriffssicherheit](#323-zugriffssicherheit)_

 - **3.3** [Datendokumentation und Metadaten erstellen](#33-datendokumentation-und-metadaten-erstellen)

 - **3.4** [Data Sharing](#34-data-sharing)

    - **3.4.1** _[Publikation, Verfügbarmachung der Daten](#341-publikation-verfügbarmachung-der-daten)_

    - **3.4.2** _[Langzeitarchivierung](#342-langzeitarchivierung)_




## **1. Administrative Daten**

|Projekt ID|[WS_2022_23_DTeam](https://github.com/Fuenfgeld/DMA2023TeamD)|
| :- | :- |
|Projektname|ReHealthCo|
|Projekttitel|Relation between Health and Cost|
|Projektlaufzeit (Beginn/Ende)|09.01. bis 17.02.2023|
|Geplantes Publikationsdatum | Onlinepräsentation am 17.02.2023|
### Projektbeschreibung mit Datensatzbeschreibung 
Das Projekt ReHealthCo fokussiert sich auf mögliche Zusammenhänge zwischen entstandenen Behandlungskosten und Gesundheitsverbesserung für behandelte Patient:innen.</p><p>Um Patientendaten und deren Datenstruktur einer Gesundheitseinrichtung beispielhaft generieren zu können, greift dieses Projekt auf synthetischen Daten zurück. Über den Lauf des Projektes werden diese wie echte Patientendaten behandelt. Patientendaten dienen neben der Dokumentation des Behandlungsverlaufes und der Kommunikation zwischen verschiedenen Leistungsträger, auch zur Abstimmung zwischen Krankenkassen und Versorgungseinrichtungen, um entstandene Behandlungskosten betrachten zu können. Die hier zusammengestellte [Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#rehealthco-verwendete-quelldaten-rohdaten) beinhaltet exemplarisch Daten über Patient:innen mit COVID 19, Asthma und Metabolic Syndrom Disease. Die anvisierten medizinischen Fragestellungen können so durch Zugriffsberechtigte beantwortet werden, ohne eine Datenerhebung voranzustellen.

### Projektbeteiligte
|Bereich|Name|
| :- | :- | 
|Projektleiter|Dr. rer. nat. Maximilian Fünfgeld|
|Studienleitung (Principal Investigator), falls bekannt ORCID| DMA2023 Team D|
|Zuständige Ethikkommission|n.a.|
|Relevante Policies|n.a.|
|Zu beachtende Vorgaben von Dritten|n.a.|
### Finanzierung
|Name|Beschreibung|
| :- | :- |
|Programmförderung|Eigenfinanzierung|
|Geplante Kosten (falls Kosten nicht durch Dritte getragen werden, z.B. für Datenmanagement (FAIRe Daten), Archivierung)|keine|
|Datum der Erstellung/Änderung DMP, Version|<25-01-2023, Version 1.1>|erste Revision 02.02.2023|


## **2. Verantwortlichkeiten (Kontaktdaten)**


|Funktion|Name / Kontaktdaten|Kommentar|
| :- | :- | :- |
|Projektmanagement|Dr. med. Sabine Sayegh-Jodehl|Ärztin, Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>sabine.sayegh-jodehl@master-bids.de
|main responsible Code Engineer |Tatjana Groß|Ärztin, Studentin im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>tatjana.gross@master-bids.de|
|main responsible Datamanager |Jan Eric Schoberer| Forscher, Student im Online-Master-Studiengang „Biomedizinische Informatik und Data Science“<br>jan.eric.schoberer@master-bids.de|

## **3. Datenmanagement**

### Übersicht des Datenflusses 

Das folgende Schema stellt dar, wie die Daten bearbeitet und dokumentiert wurden. Auf die einzelnen Schritte die im Schema dargestellt werden wird im Anschluss weiter eingegangen.

![](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Diagramme/Datenfluss_V3_300.png)

### **3.1 Datenerhebung (Daten generieren und bearbeiten)**

Den Ursprung der Daten, anhand welcher die Fragestellung analysiert werden soll, bilden synthetische Patientendaten. Diese werden vom Synthea<sup>TM</sup> bezogen. In Synthea<sup>TM</sup> werden synthetische Patientendaten generiert. welche die vollständige Anamnese der Patienten darstellen soll. Eine genaue Beschreibung der Stammdaten kann im Wiki von [Synthea<sup>TM</sup>](https://github.com/synthetichealth/synthea/wiki) eingesehen werden.

Im Anschluss wird mit den Daten wie mit realen Patientendaten umgegangen. Aufgrund dessen ist eine Datenschutzfolgeabschätzung (DSFO) nach der [Datenschutz-Grundverordnung (DSGVO)](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX:32016L0680) nötig. Die DSFO ist hier zu finden: <br>

* [Datenschutzfolgenabschätzung DSFA](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenschutzfolgenabsch%C3%A4tzung-DSFA)  

Die Datenanalyse im ReHealthCo-Projekt beruht auf einem Archiv aus Patientendaten aus verschiedenen Krankenhäusern. Um die [Hypothese](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Fragestellung-und-Hypothesen) des Projekts zu belegen werden geeignete Daten aus diesem Archiv extrahiert. Um die Zahl der Patienten einzuschränken wird dabei nur auf Patienten eingegangen die mit den Krankheiten Asthma, Covid19 oder dem metabolischen Syndrom (Metabolic_Syndrom_Disease) assoziiert werden. Die Quelldaten bestehen aus den Relationen 'patients', 'conditions', 'medication' und 'encounters'. 

Die Quelldatendokumentation, anhand welcher das ReHealthCo-Projekt bearbeitet wird und der Link zum Code der die Quelldaten in die Rohdatenbank einließt, sind hier zu finden: <br>

* [Dokumentation der Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten)
* [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#datenbankschema)
* [Link zu Code der Quelldaten in Rohdatenbank einließt](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb)

Die Quelldaten werden Anhand des ETL-Prozesses verarbeitet (ETL -> Extract, Transform, Load). Dabei werden zuerst die Daten der drei Krankheitsbilder zusammengeführt. Daraufhin wird eine Selektion der Attribute in den vier Relationen durchgeführt, damit die Relationen spezifisch auf die Hypothese zugeschnitten werden. Außerdem findet im selben Schritt die Anonymisierung statt, um Personenbezogene Daten die nicht für die Fragestellung benötigt werden zu entfernen. Zuletzt wird im ETL-Prozess die Pseudonymisierung und die Transformation der Daten durchgeführt.

**Die Datenbank wurde auf doppelt vorliegende Daten getestet. Außerdem wurden die Ausreiser aus der Datenbank entfernt. (dokumentation)**

Die Dokumentation des ETL-Prozesses ist hier zu finden:

* [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess) 
  * [Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#pseudonymisierung)
  * [Schlüsseltabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#schl%C3%BCsseltabelle)
  * [Transitive Abhängigkeiten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#transitive-abh%C3%A4ngigkeiten)
  * [Transformationen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#transformation) 
* [Link Code ETL](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb)

Die finale Auswahl der Daten aus dem ETL-Prozess wird im Data Warehouse dargestellt. Die einzelnen Datensätze werden als Dimensionstabelle dargestellt und für eine vereinfachte Analyse in der Faktentabelle zusammengeführt. <br>

Die Struktur des Data Warehouses ist hier zu finden: <br>

* [ReHealthCo Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse)
  * [Stern-Schema](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#stern-schema)
  * [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#faktentabelle)
  * [Dimensionstabellen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#dimensionstabellen)

Die Dokumentation der Datenbestände im Data Warehouse, aufgrund welcher die Sekundäranalyse stattfindet, ist hier zu finden: <br>
 
* [Dimensionstabellen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#dimensionstabellen)

Der Code der die Dimensionstabellen zu einer Faktentabelle zusammenführt, ist hier zu finden: <br>

* [Code Data Warehouse](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=z3FN0qX3jmul) 

Dokumentation der Auswertung 

___
* Die Forschungsdaten werden erfasst über ???GOOGLE COLAB???

Datenspeicherung (Drive) und Datenverfügbarkeit

Die DSFO Art.35 Risiko für Rechte und Freiheiten der Patienten Gesundheitsdaten abhanden kommen Datenschutzrechtliche Betrachtung Datenschutzbeauftragte
(Da es sich um synthetische Patientendaten handelt, ist es nicht notwendig, dass Einverständniserklärungen der Patienten eingeholt werden.) Bei realen Patienten muss sonst darauf geachtet werden, dass ???DIE DATEN ANONYMISIERT VORLIEGEN UND SICH AN DIE DSGVO GEHALTEN WIRD??? - WIRD NOCH BEARBEITET. 

???Die statistische Analyse erfolgt mit Pandas colab python 
___

### **3.2 Datenspeicherung und Datenzugriff**

#### Zugriff

In diesem Projekt kann zwischen nur internen zugänglichen Daten und externen Daten unterschieden werden. Bei dein Daten, die der Öffentlichkeit nicht zugänglich sind, handelt es sich um Patientendaten, deren Veröffentlichung durch die DSGVO geschützt ist. Zugriff auf die internen Daten haben lediglich der Projektleiter und die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29#2-verantwortlichkeiten-kontaktdaten) für das Projekt.

Bei folgenden Dateien handelt es sich um nur intern zugängliche Daten:

* [Quelldaten, Link zu Metadaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten)
* [Dimensionstabellen, Link zu Metadaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#dimensionstabellen)

Folgende Daten sind öffentlich zugänglich:

* [Master-Code](https://github.com/Fuenfgeld/DMA2023TeamD/tree/main/Code)
* [Faktentabelle anonym_rhcpat.csv](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/csv_data/anonym_rhcpat.csv)
* [Link zu Metadatenschema der Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-ReHealthCo)

#### Speicherung

Die Quelldaten (.csv files) und die Dimensionstabellen werden in einem internen Google-Drive gespeichert. Der Zugriff auf den Master-Code und die Faktentabelle wird über dieses GitHub Repositorium ermöglicht. 

Ablage des Master-Codes in GitHub: 

* [Code](https://github.com/Fuenfgeld/DMA2023TeamD) 

Ablage der Faktentabelle in GitHub:

* [Faktentabelle]


#### **3.2.1 Datenorganisation inklusive Versionierung**

* Die Ordnerstruktur ist wie in 3.1 einsehbar klar hierarchisch organisiert.

* Die Versionierung aller Daten wir über die Vorgegebene Struktur von GitHub durchgeführt. Dabei wird in der Regel auf das Issue verwiesen, welches bearbeitet wird, und im Anschluss eine kurze Beschreibung der Änderung vorgenommen. <br>

|Daten |Format |Aufbewahrt in |Verfügbargemacht über |
|:-|:-|:-|:-|
|Quelldaten |.csv |Google-Drive |Zugang nur intern |
|RHC-Datenbank |.csv; .db |Google-Drive |Zugang nur intern |
|Code |.ipynb; .txt |Google-Drive, GitHub-Repositorium |GitHub-Repositorium |
|Grafiken |? |Google-Drive, GitHub-Repositorium |GitHub-Repositorium |


#### **3.2.2 Datenerhaltung (inkl. Speicherung und Backup)**

Die Quelldaten liegen vorerst gespeichert im .csv Format auf dem Google-Drive vor.

* aus Rohdaten Generierung von Stammdaten durch Auswahl von geeigneten Attributen

* Speicherung und Backup Google Drive durch Google, GitHub durch Projektbeteiligte


#### **3.4.2 Langzeitarchivierung**

* Wie in den Regeln zur guten wissenschaftlichen Praxis der DFG vorgesehen, werden die Forschungsdaten für mind. 10 Jahre archiviert. Die Langzeitarchivierung erfolgt über dieses GitHub Repositorium. Zusätzlich werden die Projektergebnisse und alle relevanten Forschungsdaten für 10 Jahre im Google Drive abgelegt.
Die zu erwartende Gesamtgröße beträgt maximal xx GB.

* Zusätzlich wird der Code so wie alle Datenbanken im internen Google Drive abgelegt.

Die noch noch nicht anonymisierten Quelldaten werden dauerhaft im Google-Drive gespeichert. Auf diesen haben nur die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29/_edit#2-verantwortlichkeiten-kontaktdaten) zugriff. 

* Öffentliche Daten: Patienten sind anonym - Pseudonym verwendet

#### **3.2.3 Zugriffssicherheit**

Die Quelldaten sowie die Dimensionstabellen sind nur für die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29/_edit#2-verantwortlichkeiten-kontaktdaten) einsehbar und liegen in einem Google Drive. Der Drive ist nur für die [Verantwortlichen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29/_edit#2-verantwortlichkeiten-kontaktdaten) über den persönlichen Google Account der mit einem individuellen Passwort geschützt ist zugänglich. Nach der [Pseudonymisierung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#pseudonymisierung) sind die Patientendaten in Form der Faktentabelle öffentlich zugänglich.

### **3.3 Datendokumentation und Metadaten erstellen**

Eine Dokumentation der Forschungsdaten und damit verbundenen Metadaten für die (Roh-) Datensätze, die Transformationen sowie der Ergebnisse wird angefertigt und gespeichert in dem GitHub Repository diesen Projekts.
* Eine zusätzliche Dokumentation der Forschungsdaten erfolgt über Schlagwörter nach fachspezifischen Thesauri xy

Folgende Dateien werden erstellt unter Beschreibung der benutzten Datenelemente und Formate und Metadaten:
* Auflistung aller generierten relevanten (Roh-) Datensätze 
  * [Tabelle Patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
  * [[Tabelle Conditions]]
  * [[Tabelle Medications]]
  * [[Tabelle Encounters]]
* Für die Präzisierung der Diagnosen wird diese Ontologie verwendet:
  * [SNOWMED CT](https://www.snomed.org/) 
VERSIONIERUNG DER PROGRAMME
* Auflistung aller relevanten Methoden, Programme, log-files
  * [Google Colaboratory](https://colab.research.google.com/)
  * [Python](https://www.python.org/downloads/)
  * [GitHub](https://github.com/)
  * [SQLite online](https://sqliteonline.com/)
  * [Mermaid](https://mermaid.js.org/intro/)
* Auflistung der Ergebnisdateien


### **3.4 Data Sharing**

#### **3.4.1 Publikation, Verfügbarmachung der Daten**

* Alle Daten werden verfügbar gemacht. Aber es wird verschiedene Zugriffslevel geben. Anonymisierte Daten sind offen verfügbar. Sensitive Daten sind nicht öffentlich zugänglich aufgrund des Datenschutzgesetzes. Zugang kann beantragt werden über Dr. med. Sabine Sayegh-Jodehl, Tatjana Groß, Jan Eric Schoberer.

Die Verfügbarmachung und Bereitstellung des [Codes] und des [Data Warehouse] erfolgt über dieses Repositorium:

* [Fuenfgeld/DMA2023TeamD](https://github.com/Fuenfgeld/DMA2023TeamD)

* Lizenztyp: Apache Lizenz (Alternativen: MIT-Lizens, Creative Commons Lizens) 

* Urheberrechte: Dr. med. Sabine Sayegh-Jodehl, Tatjana Groß, Jan Eric Schoberer
