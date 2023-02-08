|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Quellrelation (+Link) | Ursprüngliche Bezeichnung |
|---|---|---|---|---|---|
|🔑| ? | ? | Primärschlüssel. Unique Identifier des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|Id|
|| ? | ? | Geburtstag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|BIRTHDATE|
|| ? | ? | Todestag des Patienten|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|DEATHDATE|
||GENDER |STRING| Geschlecht. M" ist männlich, "F" ist weiblich.|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|GENDER|
||HEALTHCARE_EXPENSES| INTEGER| Die gesamten Lebenszeitkosten der Gesundheitsfürsorge für den Patienten (d. h. was der Patient bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_EXPENSES|
||HEALTHCARE_COVERAGE| INTEGER| Die gesamten Lebenszeitkosten für Gesundheitsleistungen, die von den Kostenträgern übernommen wurden (d. h. was die Versicherungsgesellschaft bezahlt hat)|[patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)|HEALTHCARE_COVERAGE|
| | Start | Date <br>(`YYYY-MM-DD`) | Datum, an dem die Krankheit diagnostiziert wurde|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Start |
| | Stop | Date (`YYYY-MM-DD`) | ggf. Datum, an dem die Krankheit behoben wurde|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Stop |
| :old_key: | ? | ? | Fremdschlüssel zur Tabelle Patients |[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Patient |
| | ???Code??? | String | Diagnosen Code aus SNOMED-CT |[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Code |
| | ???Description??? | String | Beschreibung der Erkrankung|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Description |
| :old_key: | ? | ? |Fremdschlüssel zum Patienten |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Patient|
| | ???Code??? | String | Medikationscode von RxNorm. |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Code|
| | ???Description??? | String |Beschreibung der Medikation |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|Description|
| | TotalCost | Numeric | Die Gesamtkosten des Rezepts, einschließlich aller eingelöster Rezepte |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|TotalCost|
| | ReasonCode | String | Diagnoseschlüssel aus SNOMED-CT, der angibt, warum dieses Medikament verschrieben wurde |[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|ReasonCode|
| | ReasonDescription | String | Beschreibung des Codes der Verschreibungsursache|[medication](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-WH_medication)|ReasonDescription|
