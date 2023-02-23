Spalten/ Attribute die aus der Faktentabelle entfernt werden und ursprünglich aus den Relationen/ Dimensionstabellen rhcpat_df, rhccon_df, rhcmed_df und rhcenc_df stammen.

### Entferne Spalten aus rhcpat_df
|**Attribut**|
|---|
|Id|
|BIRTHDATE|
|DEATHDATE|
|SSN|
|DRIVERS|
|PASSPORT|
|PREFIX|
|FIRST|
|LAST|
|SUFFIX|
|MAIDEN|
|MARITAL|
|RACE|
|ETHNICITY|
|BIRTHPLACE|
|ADRESS|
|CITY|
|STATE|
|COUNTY|
|ZIP|
|LAT|
|LON|

### Entferne Spalten aus rhccon_df
|start_con|
|stop_con|
|ENCOUNTER|

### Entferne Spalten aus rhcmed_df
|start_med|
|stop_med|
|PAYER|
|???PATIENT|
|???ENCOUNTER|
|code_med|
|desc_med|
|BASE_COST|
|PAYER_COVERAGE|
|DISPENSES|
|reasoncode_med|
|reasondesc_med|

### Entferne Spalten aus rhcenc_df
|id_enc|
|start_enc|
|stop_enc|
|ORGANZATION|
|PROVIDER|
|???PAYER|
|code_enc|
|desc_enc|
|BASE_ENCOUNTER_COST|
|TOTAL_CLAIM_COST|
|reasoncode_enc|
|reasondesc_enc|
|encounters|PAYER_COVERAGE|
|encounters|REASONCODE|
|encounters|REASONDESCRIPTION|