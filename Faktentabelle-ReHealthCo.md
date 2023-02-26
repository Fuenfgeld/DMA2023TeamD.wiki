@Jan hier zum Abgleich Spaltenbezeichnungen aus rhc_df (erstes Dataframe in EDA colab book für EDA)

 DATENBANKART | LEBENDIG | AGE 
-- | -- | -- 



|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Quellrelation (+Link) | Ursprüngliche Bezeichnung |
|---|---|---|---|---|---|
|🔑| RHC_PSEUDONYM | Integer | Primärschlüssel. Unique Identifier des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|Id|
|| AGE | Integer | Geburtstag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|BIRTHDATE|
|| LEBENDIG | Integer | Todestag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE|
|| GENDER_PAT |STRING| Geschlecht. M" ist männlich, "F" ist weiblich.|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|GENDER|
|| HEALTHCARE_EXPENSES_PAT | INTEGER| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_EXPENSES|
|| HEALTHCARE_COVERAGE_PAT | INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|
| | ?Start | Date <br>(`YYYY-MM-DD`) | Datum, an dem die Krankheit diagnostiziert wurde|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Start |
| | ?Stop | Date (`YYYY-MM-DD`) | ggf. Datum, an dem die Krankheit behoben wurde|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Stop |
|| CONDITIONDAUER ||||
| :old_key: | Patient | Integer | Fremdschlüssel zur Tabelle Patients |[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Patient |
| | CODE_CON | String | Diagnosen Code aus SNOMED-CT |[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Code |
| | DESC_CON | String | Beschreibung der Erkrankung|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Description |
| :old_key: | Patient | Integer |Fremdschlüssel zum Patienten |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Patient|
| | Code_medication | String | Medikationscode von RxNorm. |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Code|
| | Description_medication | String |Beschreibung der Medikation |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Description|
| | TOTALCOST_MED | Numeric | Die Gesamtkosten des Rezepts, einschließlich aller eingelöster Rezepte |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|TotalCost|
| | ReasonCode | String | Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament verschrieben wurde |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|ReasonCode|
| | ReasonDescription | String | Beschreibung des Codes der Verschreibungsursache|[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|ReasonDescription|
|| BEHANDLUNGSDAUER ||||
| :key: | Patient | Integer | Primärschlüssel. Eindeutiger Identifikator der Begegnung | encounters | Id | [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) |
| | ENCOUNTERCLASS_ENC | String | Die Kategorie der Begegnung, z. B. "ambulant", "Notfall", "stationär", "Krankheit" oder "dringende Behandlung". | encounters | EncounterClass | [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) |
