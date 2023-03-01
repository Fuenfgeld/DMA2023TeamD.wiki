@Jan hier zum Abgleich Spaltenbezeichnungen aus rhc_df (erstes Dataframe in EDA colab book für EDA)


|| Bezeichnung| Datentyp| Inhaltsbeschreibung| Quellrelation (+Link)| Ursprüngliche Bezeichnung|
|---|---|---|---|---|---|
|🔑| RHC_PSEUDONYM |INTEGER| Primärschlüssel. Pseudonym für den Unique Identifier des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients), [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions), [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication), [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) |Id|
|| GENDER_PAT |STRING| Geschlecht. M" ist männlich, "F" ist weiblich.|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|GENDER|
|| HEALTHCARE_EXPENSES_PAT |INTEGER| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_EXPENSES|
|| HEALTHCARE_COVERAGE_PAT |INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|
||DATENBANKART |STRING| Zuordnung zu einer Datenbank: asthma, covid, metabolic|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients), [conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions), [medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication), [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) |-|
|| LEBENDIG |INTEGER| Todestag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE|
|| AGE |INTEGER| Geburtstag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|BIRTHDATE|
|?| HEALTHCARE_COVERAGE_PAT |INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|
|| CONDITIONDAUER | Date <br>(`YYYY-MM-DD`) |Von dem Datum, an dem die Krankheit ggf. behoben wurde, wird das Datum, an dem die Krankheit diagnostiziert wurde, abgezogen|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Stop minus Start |
|| CODE_CON |STRING| Diagnosen Code aus SNOMED-CT |[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Code |
|| DESC_CON |STRING| Beschreibung der Erkrankung|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Description |
|| Code_medication |STRING| Medikationscode von RxNorm. |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Code|
|| Description_medication |STRING|Beschreibung der Medikation |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Description|
|| TOTALCOST_MED | Numeric | Die Gesamtkosten des Rezepts, einschließlich aller eingelöster Rezepte |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|TotalCost|
|| ReasonCode |STRING| Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament verschrieben wurde |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|ReasonCode|
|| ReasonDescription |STRING| Beschreibung des Codes der Verschreibungsursache|[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|ReasonDescription|
|| BEHANDLUNGSDAUER | Date <br>(`YYYY-MM-DD`) | Von dem Datum, an dem die Krankheit ggf. behoben wurde, wird das Datum, an dem die Krankheit diagnostiziert wurde, abgezogen|[encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters)| Stop minus Start |
|| ENCOUNTERCLASS_ENC |STRING| Die Kategorie der Begegnung, z. B. "ambulant", "Notfall", "stationär", "Krankheit" oder "dringende Behandlung". |[encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) | EncounterClass |