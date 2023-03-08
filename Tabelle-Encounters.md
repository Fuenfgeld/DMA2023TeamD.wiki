### Spalten
Die **Tabelle Encounters** enthält Informationen über Begegnungen der Patient:innen mit der Gesundheitseinrichtung. Die folgenden Spalten beschreiben die erhobenen Werte:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ------------------- |
| :key: | Id | UUID | Primärschlüssel. Eindeutiger Identifikator der Begegnung |
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | Das Datum und die Uhrzeit des Beginns der Begegnung |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | Datum und Uhrzeit des Abschlusses der Begegnung |
| :old_key: | Patient | UUID | Fremdschlüssel zum Patienten | [Tabelle Patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|
| :old_key: | Organization | UUID | Fremdschlüssel zur Organisation | Tabelle nicht aufgenommen|
| :old_key: | Provider | UUID | Fremdschlüssel zum Provider |Tabelle nicht aufgenommen|
| :old_key: | Payer | UUID | Fremdschlüssel zum Bezahler |Tabelle nicht aufgenommen|
| | EncounterClass | String | Die Kategorie der Begegnung, z. B. "ambulant", "Notfall", "stationär", "Krankheit" oder "dringende Behandlung". |
| | Code | String | Code der Begegnung aus SNOMED-CT |
| | Description | String | Beschreibung der Art der Begegnung |
| | Base_Encounter_Cost | Numeric | Die Grundkosten der Behandlung, **ohne** Kosten für Medikamente, Impfungen, Verfahren oder andere Dienstleistungen |
| | Total_Claim_Cost | Numeric | Die Gesamtkosten der Begegnung, einschließlich aller Einzelposten|
| | Payer_Coverage | Numeric | Die Höhe der Kosten, die vom Bezahler übernommen werden|
| | ReasonCode | String | Diagnosen Code from SNOMED-CT, **nur** wenn diese Begegnung auf einen bestimmten Zustand abzielte|
| | ReasonDescription | String |Beschreibung des Codes des Grundes der Begegnung|


### [SQL-Statements zur Herstellung der Tabelle Encounters in der Rohdatenbank](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/source_dbs/sql_create.txt)
```
CREATE TABLE IF NOT EXISTS encounters (
			   Id STRING,
			   START DATE,
                           STOP DATE,
                           PATIENT STRING,
                           ORGANIZATION	STRING,
                           PROVIDER STRING,
			   PAYER STRING,
			   ENCOUNTERCLASS STRING,
			   CODE	STRING,
			   DESCRIPTION STRING,
                           BASE_ENCOUNTER_COST INTEGER,
			   TOTAL_CLAIM_COST INTEGER,
			   PAYER_COVERAGE INTEGER,
                           REASONCODE STRING,
                           REASONDESCRIPTION STRING,
			   DATENBANKART STRING,
                           FOREIGN KEY (PATIENT)
                              REFERENCES patients (Id) 
                       );
```

### Link zum Code, der die Relation Conditions aus den Datenbank Asthma Covid19 und Metabolic_Syndrom_Disease einließt
* [Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb#scrollTo=ioHW41SabnCE)

