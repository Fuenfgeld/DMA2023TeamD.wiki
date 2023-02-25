## Projekt [ReHealtCo](https://github.com/Fuenfgeld/DMA2023TeamD)
## Kurzbeschreibung des Projektes (Zweckbestimmung):
Das Projekt untersucht anhand von Patientendaten eines fiktivem Behandlungszentrums für Patienten mit Asthma, Covid-19 und oder Metabolischem Syndrom  **Zusammenhänge zwischen den entstehenden Kosten und dem Gesundheitszustand** der behandelten Patient:innen. Anhand der erhobenen Daten, Verarbeitungsschritte und Analysen werden einerseits wichtige wirtschaftliche Erkenntnisse für die weitere Betreibung des Behandlungszentrums gewonnen,  als auch Vorhersagen über entstehender Behandlungskosten für Patient:innen ermöglicht.


++++++++++++

Durch Datenexport und Transformation wird ein ReHealthCo Datensatz [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-ReHealthCo) zusammengestellt. 


(Erstellung einer Datensatz ID, 
-Systematische Beschreibung der geplanten Verarbeitungsvorgänge und der Zwecke der Verarbeitung ggf. einschließlich der von dem Verantwortlichen verfolgten berechtigten Interessen- 
z. B. Prüfung der Regelbeispiele des Art. 35 Abs. 3 DS-GVO: 
a) Dient die Verarbeitung der Bewertung konkreter Persönlichkeitsaspekte zur Vorbereitung von Entscheidungen, die natürliche Personen erheblich beeinträchtigen können? Bejahendenfalls: DSFA notwendig. 
b) 

## Personenbezogene Daten
Zunächst wird auf Patient:innen Stammdaten und Daten zu Beschwerden, Medikation und medizinischen Begegnung im Behandlungszentrum zugegriffen (siehe [Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#rehealthco-verwendete-rohdaten)). In diesem Schritt werden umfangreich personenbezogene Daten, Daten zur rassische oder ethnische Herkunft und zur eindeutigen Identifizierung einer natürlichen Person sowie Gesundheitsdaten verarbeitet.
Welche Personenbezogene Daten werden erfasst?
(Beispiele: Name, Geburtsdatum, Adresse, E-Mail-Adresse, Rufnummer, Passwörter, Rechnungsdaten Gesundheitsdaten, ethnische Daten, Religionszugehörigkeit, Partei- und Gewerkschaftszugehörigkeit, Daten aus dem Sexualleben; Straffälligkeiten sowie Daten über Kinder; genetische und biometrische Daten, Standortdaten)

### Pseudonymisierung und Anonymisierungsschritte
Die Patientenidentifikationsnummern werden pseudonymisiert durch Anlage einer Laufenden Nummer [RHC_Pseudonym](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=O788JFWG51i-). Desweiteren werden durch den ETL-Prozess patientenidentifizierende Daten von der weiteren Verarbeitung ausgeschlossen (vgl. 
[Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_ETL.ipynb#scrollTo=DZB4M1jL2T0h))

### Zugriffsregelung
zu den Rohdaten (hier exemplarisch für Daten eines Krankenhausinformationsystems) haben nur das schweigeverpflichtete Projektteam ZUgang auf einem Projektinternen Clowd-Speicher. ZU den psydonymisierten und anonymisierten Daten werden auf github zur verfügung gestellt (z.B. [Faktentabelle anonym_rhcpat.csv](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/csv_data/anonym_rhcpat.csv))
## Risiken
## Mögliches Risiko
Datenverlust (kurze Beschreib­ung):
Datenmissbrauch (kurze Beschreibung):
Missbrauch durch Kombination mit Zusatzwissen von Dritten (kurze Beschreibung):

anderes Risiko (kurze Beschreibung):

## Grad des Risikos laut Risikoanalyse
(siehe https://www.lda.bayern.de/de/thema_dsfa.html)

## Schutzmaßnahmen
Welche Schutzmaßnahmen werden ergriffen um die Risiken zu neutralisieren?