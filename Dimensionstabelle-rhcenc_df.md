### encounters

|| Bezeichnung| Datentyp| Inhaltsbeschreibung| Quellrelation (+Link)| Ursprüngliche Bezeichnung|
|---|---|---|---|---|---|
|🔑| RHC_PSEUDONYM |INTEGER| Primärschlüssel. Pseudonym für den Unique Identifier des Patienten|[encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) |Id|
|| ENCOUNTERCLASS_ENC |STRING| Die Kategorie der Begegnung, z. B. "ambulant", "Notfall", "stationär", "Krankheit" oder "dringende Behandlung". |[encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) | EncounterClass |
|| BEHANDLUNGSDAUER | INTEGER |Zeitraum der für die Behandlung des Patienten benötigt wird|[encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters)| Stop minus Start |
| | - | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | Das Datum und die Uhrzeit des Beginns der Begegnung - Quelle für BEHANDLUNGSDAUER |[encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) | Start |
| | - | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | Datum und Uhrzeit des Abschlusses der Begegnung - Quelle für BEHANDLUNGSDAUER |[encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) | Stop |