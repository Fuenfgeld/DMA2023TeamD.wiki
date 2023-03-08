### Spalten
Die **Tabelle Conditions** enthält die folgenden Spalten:

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung |  Link zur verbundenen Tabellen |
|---| ------------ | -------- | ------------------- | ----------------------------- |
| | START | Date <br>(`YYYY-MM-DD`) | Datum, an dem die Krankheit diagnostiziert wurde|
| | STOP | Date (`YYYY-MM-DD`) | ggf. Datum, an dem die Krankheit behoben wurde|
| :old_key: | PATIENT | UUID | Fremdschlüssel zur Tabelle Patients |[Tabelle-Patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|
| :old_key: | ENCOUNTER | UUID | Fremdschlüssel für die Begegnung, bei der die Krankheit diagnostiziert wurde (Tabelle Encounters) |[Tabelle-Encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters)|
| | CODE | STRING | Diagnosen Code aus SNOMED-CT |
| | DESCRIPTION | STRING | Beschreibung der Erkrankung|

### SQL-Statements zur Herstellung der Tabelle Conditions in der Rohdatenbank
```
CREATE TABLE IF NOT EXISTS conditions (
                           START DATE,
                           STOP DATE,
                           PATIENT STRING,
                           ENCOUNTER STRING,
                           CODE STRING,
                           DESCRIPTION STRING,
			   DATENBANKART STRING,
                           FOREIGN KEY (PATIENT)
                              REFERENCES patients (Id)
                       );
```
### Link zum Code, der die Relation Conditions aus den Datenbank Asthma Covid19 und Metabolic_Syndrom_Disease einließt
* [Code](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/main/Code/ReHealthCo_Rohdatenbank.ipynb#scrollTo=VfM3ll_Wats7)