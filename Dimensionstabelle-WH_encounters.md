### encounters

|   | Bezeichnung  | Datentyp | Inhaltsbeschreibung | Quelldatenbank | Ursprüngliche Bezeichnung | Link zur Quelldatenbank|
|---|---|---|---|---|---|---|
| :key: | ? | ? | Primärschlüssel. Eindeutiger Identifikator der Begegnung | encounters | Id | [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) |
| | EncounterClass | String | Die Kategorie der Begegnung, z. B. "ambulant", "Notfall", "stationär", "Krankheit" oder "dringende Behandlung". | encounters | EncounterClass | [encounters](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Encounters) |
| | Start | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | Das Datum und die Uhrzeit des Beginns der Begegnung |
| | Stop | iso8601 UTC Date (`yyyy-MM-dd'T'HH:mm'Z'`) | Datum und Uhrzeit des Abschlusses der Begegnung |
| | EncounterDauer |||||