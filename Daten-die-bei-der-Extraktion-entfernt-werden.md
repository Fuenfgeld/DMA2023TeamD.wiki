Hier werden Spalten bzw. Attribute aus der Faktentabelle entfernt und die ursprünglich aus den Relationen bzw. Dimensionstabellen rhcpat_df, rhccon_df, rhcmed_df und rhcenc_df stammen. Der Code, mit dem die Attribute aus der Faktentabelle entfernt werden, ist [hier](https://colab.research.google.com/github/Fuenfgeld/DMA2023TeamD/blob/dev_branch_EDA_Prediction/Code/ReHealthCo_ETL.ipynb#scrollTo=DZB4M1jL2T0h) zu finden. Nach diesem Schritt verbleiben nur die Attribute die für die Beantwortung der Hypothese benötigt werden. Folglich werden die benötigten Daten hier extrahiert.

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
|**Attribut**|
|---|
|???PATIENT|
|start_con|
|stop_con|
|ENCOUNTER|

### Entferne Spalten aus rhcmed_df
|**Attribut**|
|---|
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
|**Attribut**|
|---|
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