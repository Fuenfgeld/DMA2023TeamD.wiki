## Projekt [ReHealtCo](https://github.com/Fuenfgeld/DMA2023TeamD)
### Kurzbeschreibung des Projektes:
Das Projekt untersucht anhand von Patientendaten eines fiktiven Behandlungszentrums für Patienten mit Asthma, Covid-19 und oder Metabolischem Syndrom  **Zusammenhänge zwischen den entstehenden Kosten und dem Gesundheitszustand** der behandelten Patient:innen. Anhand der erhobenen Daten, Verarbeitungsschritte und Analysen werden einerseits wichtige wirtschaftliche Erkenntnisse für die weitere Betreibung des Behandlungszentrums gewonnen und andererseits Vorhersagen über entstehender Behandlungskosten für Patient:innen ermöglicht.

Durch Datenexport und Transformation wird ein ReHealthCo Datensatz [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-ReHealthCo) für die geplanten Analysen zusammengestellt. 

Im Sinne des Art. 35 Abs. 3 DS-GVO ist eine Datenschutzfolgenabschätzung notwendig, da Daten mit hohem Schutzbedarf verarbeitet werden.

## Zu verarbeitende Daten:
### Verarbeitung von personenbezogener Daten
Zunächst wird auf Patient:innen Stammdaten und Daten zu Beschwerden, Medikation und medizinischen Begegnung des Krankenhausinformationszentrums im Behandlungszentrum zugegriffen (siehe [Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#rehealthco-verwendete-rohdaten)). In diesem Schritt werden umfangreich personenbezogene Daten, Daten zur rassische oder ethnische Herkunft und zur eindeutigen Identifizierung einer natürlichen Person (Name, Geburtsdatum, Adresse, Passnummer, Führerscheinnummer, ethnische Daten, Religionszugehörigkeit) sowie Gesundheitsdaten (Patientenidentifikationsnummer, Beschwerden und Diagnosen, Behandlungszeitpunkte, Behandlungsdauer, verschriebene Medikamente) verarbeitet.

## Pseudonymisierung und Anonymisierungsschritte
Die Patientenidentifikationsnummern werden pseudonymisiert durch Anlage einer Laufenden Nummer [RHC_Pseudonym](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=O788JFWG51i-). Eine Schlüsseltabelle, zur eventuell späteren Rückführung auf den Bezug zur Patientenidentifikationsnummer, wird erstellt [Schlüsseltabelle](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=beqWQfYh4sDX). Des Weiteren werden durch den [ETL-Prozess](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=beqWQfYh4sDX) patientenidentifizierende Daten von der weiteren Verarbeitung ausgeschlossen (vgl. 
[Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=DZB4M1jL2T0h))

## Zugriffsregelung
Auf die Rohdaten (hier exemplarisch für Daten eines Krankenhausinformationssystems) haben nur das schweigeverpflichtete Projektteam Zugang auf einem projektinternen Cloud-Speicher, ebenso zur Schlüsseltabelle. Die pseudonymisierten sowie anonymisierten Daten und der entwickelte Code werden auf GitHub zur Verfügung gestellt (z.B. [Faktentabelle anonym_rhcpat.csv](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/csv_data/anonym_rhcpat.csv)). 

## Risiken
Es besteht ein allgemeines Risiko auf Datenverlust durch Diebstahl, bzw. Brute-Force-Angriff auf das Klinikinformationssystem

## Grad des Risikos 
(laut Risikoanalyse nach Hinweisen des [Bayrischen Landesamt für Datenschutzaufsicht](https://www.lda.bayern.de/de/thema_dsfa.html))

![image](https://user-images.githubusercontent.com/122606103/221413529-552c73fc-338a-4dc1-8e52-bc1b6fcd1f12.png)

Der Risikograd ist als **"normal"** einzuschätzen.

## Schutzmaßnahmen
Das Klinikinformationssystem unterliegt dem allgemein gültigen Sicherheitsstandart. Die involvierten Mitarbeiter werden jährlich verpflichtend zum Thema Datenschutz geschult.
Das Forschungsprojekt folgt den üblichen Strategien zur guten wissenschaftlichen Praxis.