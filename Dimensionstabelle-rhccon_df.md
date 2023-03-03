### conditions

|| Bezeichnung| Datentyp| Inhaltsbeschreibung| Quellrelation (+Link)| Ursprüngliche Bezeichnung|
|---|---|---|---|---|---|
|🔑| RHC_PSEUDONYM |INTEGER| Primärschlüssel. Pseudonym für den Unique Identifier des Patienten|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)|Id/ PATIENT|
|| CODE_CON |STRING| Diagnosen Code aus SNOMED-CT |[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Code |
|| DESC_CON |STRING| Beschreibung der Erkrankung|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Description |
|| CONDITIONDAUER | INTEGER |Von dem Datum, an dem die Krankheit ggf. behoben wurde, wird das Datum, an dem die Krankheit diagnostiziert wurde, abgezogen|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Stop minus Start |
| | - | Date (`YYYY-MM-DD`) | Datum, an dem die Krankheit diagnostiziert wurde - Quelle für CONDITIONDAUER |[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Start |
| | - | Date (`YYYY-MM-DD`) | ggf. Datum, an dem die Krankheit behoben wurde - Quelle für CONDITIONDAUER|[conditions](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Conditions)| Stop |