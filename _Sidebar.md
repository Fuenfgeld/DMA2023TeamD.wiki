# [Home](https://github.com/Fuenfgeld/DMA2023TeamD/wiki) <br>Projekt "ReHealthCo"
  * [Fragestellung-Erstellung der Hypothese](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Fragestellung-und-Hypothesen)
  * [Projektmanagment](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Projektmanagment)
     * [Projektplan](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Projektmanagment#projektplan)
     * [Workflow](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Workflow)

# [[Datenmanagementplan (basierend auf FAIR Kriterien)]]
  * [Administrative Daten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29#1-administrative-daten)
  * [Verantwortlichkeiten (Kontaktdaten)](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29#2-verantwortlichkeiten-kontaktdaten)
  * [Datenmanagement](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29#3-datenmanagement)
  * [Systemumgebung und verwendete Tool](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-%28basierend-auf-FAIR-Kriterien%29#33-datendokumentation-und-metadaten-erstellen)
  * [Datenschutzfolgenabschätzung DSFA](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenschutzfolgenabsch%C3%A4tzung-DSFA)
  * [Archivierung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Archivierung)

# [[Dokumentation der Quelldaten]]
  * [ReHealthCo verwendete Rohdaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#rehealthco-verwendete-rohdaten)
  * [Datenbankschema](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten#datenbankschema)
    * [Tabelle Patients](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Tabelle-Patients)
    * [[Tabelle Conditions]]
    * [[Tabelle Medications]]
    * [[Tabelle Encounters]]

# [ETL-Prozess](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess) 
 
 * [Transformationen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#transformation)  
 * [Laden in Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#vereinigung-laden-der-relationen-rhcpat_df-rhccon_df-rhcmed_df-und-rhcenc_df)
   * [Darstellung 'Laden'](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#darstellung-der-zusammenf%C3%BChrung-von-daten-im-etl-prozess)
 * [Extraktion](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#extraktion)
 * [Transitive Abhängigkeiten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ETL-Prozess#transitive-abh%C3%A4ngigkeiten)
 

# [RehealthCo Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse)
 * [Stern-Schema](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#stern-schema)
 * [Faktentabelle](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#faktentabelle)
    * [Faktentabelle ReHealthCo](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Faktentabelle-anonym_rhcpat.csv)
 * [Dimensionstabellen](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse#dimensionstabellen)
    * [Dimensionstabelle rhcpat_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcpat_df)
    * [Dimensionstabelle rhccon_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhccon_df)
    * [Dimensionstabelle rhcmed_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcmed_df)
    * [Dimensionstabelle rhcenc_df](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dimensionstabelle-rhcenc_df)

# [Analysen und Ergebnisse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Analysen-und-Ergebnisse)
 * [Absolute Häufigkeit der Diagnosen im Datensatz](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Absolute-H%C3%A4ufigkeit-der-Diagnosen-im-Datensatz)
 * [Geschlechtsverteilung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Geschlechtsverteilung)
 * [lebenden zu den verstorbenen Patienten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Verh%C3%A4ltnis-der-lebenden-zu-den-verstorbenen-Patienten-im-Datensatz) 
 * [Behandlungskosten über das Alter](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Behandlungskosten-%C3%BCber-das-Alter)
 * [Kosten für Medikamente je Alter](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Kosten-f%C3%BCr-Medikamente-je-Alter)
 * [Kombinierte Korrelationen aller Parameter](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Kombinierte-Korrelationen-aller-Parameter)
 * [Vorhersagemodell](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Analysen-und-Ergebnisse#das-vorhersagemodell)

# [Archivierung](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Archivierung)
    * [GitHub](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Archivierung#githhub)
    * [FAIRDOM](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Archivierung#fairdom)
  * [Forschungsdaten entsprechen FAIR](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Archivierung#forschungsdaten-entsprechen-fair)