[#128](https://github.com/Fuenfgeld/DMA2023TeamD/issues/128)

# Archivierung 

### GithHub
[GitHub](https://github.com/) ist eine Plattform die bei der Entwicklung von Software den Entwickler bei der Dokumentation (über das Wiki) und Versionierung des Codes unterstützt. Daneben kann GitHub ich genutzt werden um Veränderung im Code zu kontrollieren, indem zum Beispiel Veränderungen in neuem Code mit altem Code abgeglichen wird und den Entwickler auf Bugs aufmerksam macht. <br>
Zum Abschluss des Projekts wird ein Release erstellt, um den Stand des abgeschlossenen Projektes im Repository [DMA2023TeamD](https://github.com/Fuenfgeld/DMA2023TeamD) festzuhalten.

### FAIRDOM
[FAIRDOM](https://fair-dom.org/about) ist eine öffentliche Initiative, deren Ziel es ist Wissenschaftlern eine Plattform zu bieten, die eigenen Daten nach den FAIR-Kriterien zu archivieren und zur Verfügung zu stellen. Dabei kann der Zugriff auf die Daten auch eingeschränkt werden. Von FAIRDOM wird auf viele weitere öffentliche Plattformen verwiesen die Wissen im Bereich Datenmanagement vermitteln. Daneben biete die Plattform auch kostenpflichtige Beratung an. <br>
Daneben liefert FAIRDOM auch Unterstützung für die Dokumentation der Daten und dem Datenmanagement. Ab einem 1TB Speicherplatz muss vorher Website-Betreiber kontaktiert werden um die Date zu speichern. Unter 1 TB können Daten um sonst gespeichert werden. FAIRDOM ist auf Daten aus dem Bereich Life Sciences spezialisiert. <br>
Nach Abschluss der Datenverarbeitung werden die erstellten Daten in FAIRDOM archiviert und veröffentlicht.
 
## Forschungsdaten entsprechen FAIR
Die Dokumentation der Forschungsdaten entspricht den FAIR-Kriterien nach Mark D. Wilkinson _et al._ [The FAIR Guiding Principles for scientific data management and stewardship](https://doi.org/10.1038/sdata.2016.18).

### Findable

* Den Daten aus dem ReHealthCo Projekt werden über die Publikation in FAIRDOM ein einzigartiger und persistenter Identifier (HTTP URL) vergeben, über die sie in Zukunft gefunden werden können. Diese kann nach der Publikation mit der DOI der Publikation verknüpft werden. Die erstellten [.csv-Daten](https://github.com/Fuenfgeld/DMA2023TeamD/tree/main/csv_data) sowie der [Code](https://github.com/Fuenfgeld/DMA2023TeamD/tree/main/Code) werden am Ende des Projekts sowohl in FAIRDOM als auch im GitHub Repostory archiviert.

* Die genaue Beschreibung der Metadaten findet sowohl in der Beschreibung der [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten) als auch des [Data Warehouses](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse) statt.

### Accessable
* Über FAIRDOM und das GitHub Repository sind alle Komponenten des Codes, der Daten und der Metadaten für die Öffentlichkeit zugänglich. Um auf die Daten zuzugreifen wird keine Anmeldung benötigt. Der Code wurde in Google Colab (.ipynb) geschrieben, für die Anwendung des Codes in [Google Colab](https://colab.research.google.com/) wird eine Google Account benötigt.

### Interoperalble
* Die Formate anhand welcher der Code und die Daten abgelegt werden ist im Datenmanagementplan unter [Datenspeicherung und Zugriff](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-(basierend-auf-FAIR-Kriterien)#32-datenspeicherung-und-datenzugriff) zu finden. Bei den verwendeten Formaten handelt es sich um gängig verwendete Formate.
* Die Metadaten enthalten Attribute die Diagnosen enthalten. Bei diesen wurde für die spezifische Dokumentation der [SNOWMED CT](https://www.snomed.org/)  verwendet.
* Google Colab basiert auf der Programmiersprache [Python](https://www.python.org/downloads/), welche in vielen verschiedenen Umgebungen angewandt werden kann.

### Reusable
* Lizenz für Code und Daten:
  * Lizenz des Codes: Apache 2.0 Lizenz 
    * [Link zur Lizens](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/LICENSE.md)
  * Lizenz der Daten: MIT Lizenz
    * [Link zur Lizenz](https://github.com/Fuenfgeld/DMA2023TeamD/blob/main/LICENSE%20DATA)
* Die Herkunft und Bedeutung der Daten und Metadaten wird im [Datenmanagementplan](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Datenmanagementplan-(basierend-auf-FAIR-Kriterien)), sowie in den [Quelldaten](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/Dokumentation-der-Quelldaten) als auch im [Data Warehouse](https://github.com/Fuenfgeld/DMA2023TeamD/wiki/ReHealthCo-Data-Warehouse) festgehalten.

