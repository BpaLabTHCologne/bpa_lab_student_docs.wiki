# Einführung 
Diese Dokumentation soll dazu dienen, dass Studierende des Studiengangs „Wirtschaftsinformatik“, die das Modul „Business Engineering“ absolvieren möchten, alle notwendigen Informationen haben, damit sie den Fischertechnik-Lagerroboter des BPA-Labs in ihrem Prozessautomatisierungsprojekt mit der Camunda 8 Cloud Plattform einsetzen können.

## Motivation und Idee des BPA Labs
Das Business Process Automation Labor (BPA-Lab) soll mehrere Anwendungsgebiete unterstützen und fördern. 
Einerseits soll es der Forschung dienen und zum anderen als Lehr- und Lernumgebung für Studierende und
Lehrende verwendet werden.
Im Bereich der Forschung konzentriert sich das BPA-Lab auf die Untersuchung von Methoden, Techniken und Werkzeugen 
zur Automatisierung sowie auf die Analyse von Geschäftsprozessen, wobei der Fokus insbesondere auf den Anwendungsfeldern
Produktion und Logistik liegt. Im Bereich der Lehre soll das BPA-Lab als Lernfabrik fungieren, 
um Studierenden praxisnahe Anwendungsszenarien zu bieten, in denen sie
ihr theoretisches Wissen in der Geschäftsprozessautomatisierung einsetzen und
erweitern können. Neben der Automatisierung und Analyse spielt auch die Prozessmodellierung eine wichtige Rolle, 
um ein ganzheitliches Verständnis der zugrunde liegenden Prozesse zu erlangen.

## Grundlegende Funktionalität des Lagerroboters
Der Lagerroboter ist ein Produkt von [Fischertechnik](https://www.fischertechnik.de/de-de), das aus einem Baukasten konstruiert wurde. Der Roboter hat einen Greifarm, der sich mithilfe eines Motors horizontal und vertikal bewegen kann. Neben dem Greifarm gibt es ein Hochregal mit sechs Lagerplätzen, die der Greifarm ansteuern und einen Gegenstand in diese einlagern oder auslagern kann. In diesem Modell werden abgerundete Bausteine von Fischertechnik als Gegenstände genutzt.

![image](https://github.com/BpaLabTHCologne/bpa_lab_student_docs/assets/134142150/7e61d157-bf0b-4016-b8e8-1d36cd364fae)


***

# Übersicht über die Komponenten
Nachfolgend werden alle Komponenten, die für den Einsatz des Lagerroboters benötigt werden, aufgeführt. Dabei wird zwischen Hardware, Software und BPMN-Prozessmodellen zur Ausführung des Prozesses in der Camunda 8 Cloud unterschieden.

## Hardware
Neben den bereits genannten physischen Elementen (Greifarm mit Motor und Hochregal), die die konkreten Funktionen des Lagerroboters ausführen, gibt es zusätzlich noch einen **TXT Controller** von Fischertechnik, über den die Programme ausgeführt werden, die den Roboter steuern können. 

## Software
Das komplette Projekt mit dem Python Code, SQL Befehlen und BPMN-Modellen ist in dem ["bpa_lab_warehouse_robot"](https://github.com/BpaLabTHCologne/bpa_lab_warehouse_robot) Repository abgelegt

### Camunda 8, PMN-Modelle und Camunda Forms
* **Camunda 8 Cloud** für die Modellierung und Implementierung von Prozessen, über die z. B. die Integration des Lagerroboters vorgenommen werden kann.
* **Warehouse Operation** als Prozess für die Ein- und Auslagerung.
* **Order processing** als übergeordneter Beispielprozess, der den "Warehouse Operation" Prozess aufruft.
* **Warehousing data** als Camunda Form im "Order processing" Prozess, um die notwendigen Inputdaten für den "Warehouse Operation" Prozess zu erfassen

### Datenbanksysteme (lokal gehostet)
* **MySQL Community Server und Workbench** für die digitale Verwaltung der ein- und ausgelagerten Gegenstände
* **MongoDB Server und Compass** für die Verwaltung der Eventdaten (Ein- und Auslagerung) 

### Python, Connector und Module
* **Python** als Programmiersprache für den Code zur Kommunikation mit der Camunda 8 Cloud und Steuerung des Lagerroboters
* **MySQL Connector/Python** als Connector für Python, um mit dem MySQL Server zu kommunizieren
* **ftrobopy** als Python Modul mit Funktionen zur Motorsteuerung des Lagerroboters
* **pymongo** als Python Modul, um über Python mit dem MongoDB Server zu kommunizieren
* **pyzeebe** als Python Modul für die Erstellung von Job Workers, die mit Zeebe (Camunda 8 Workflow Engine) kommunizieren können

### USB-Treiber für den TXT-Controller
* **WICHTIG: Der Treiber ist nur für Windows und leider gibt es keinen Treiber für MacOS. Linux benötigt keinen Treiber**
* USB-Treiber, damit die Python Skripte, über z. B. den eigenen Laptop ausgeführt werden können. Das eigene Gerät muss hierfür über ein USB-Kabel mit dem TXT-Controller verbunden sein. 


***

# Installations- und Konfigurationsanleitung

## Datenbanksysteme

### MySQL Server und Workbench
1. Lade den [MySQL Community Server Version 8](https://dev.mysql.com/downloads/windows/installer/8.0.html) herunter und führe die Schritte des Installers aus.
2. Lade die [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) herunter und führe die Schritte des Installers aus.
3. Nach der Installation des Servers und der Workbench, starte die MySQL Workbench 
4. Klicke mit der rechten Maustaste auf die Verbindung zum MySQL Server und klicke dann auf **"Start Command Line Client"** 
5. Führe zunächst folgenden Befehl aus: `source ...\bpa_lab_warehouse_robot\MySQL_Scripts\createUserDB.sql` (Pfad muss entsprechend angepasst werden)
6. Zuletzt führe dann noch folgenden Befehl aus: `source ...\bpa_lab_warehouse_robot\MySQL_Scripts\warehouse_place.sql`(Pfad muss entsprechend angepasst werden

### MongoDB Server und Compass
1. Lade den [MongoDB Community Server](https://www.mongodb.com/try/download/community) herunter und führe die Schritte des Installers aus.
2. Lade den [MongoDB Compass (GUI)](https://www.mongodb.com/try/download/compass) herunter und führe die Schritte des Installers aus.
3. Nach der Installation starte den MongoDB Compass und verbinde dich mit dem lokal gehosteten MongoDB Server
4. Füge eine neue Datenbank hinzu mit dem Namen **"camundaEvents"** und der Name der Collection muss **"robotEvents"** sein

## Python, Connector und Module

### Python 
1. Lade zunächst den Installer von [Python 3.11.x](https://www.python.org/downloads/release/python-3114/) für dein Betriebssystem herunter.
2. Wenn du die Schritte des Installers durchläufst, achte darauf, dass Python zur PATH Umgebungsvariable hinzugefügt wird.
3. Ist die Installation fertig, prüfe über die Konsole mit dem Befehl `python --version`, ob Python installiert ist. 
4. Prüfe außerdem über den Befehl `pip --version`, ob Pip installierst. Dies wird im folgenden für die Installation der Module benötigt.

### MySQL Connector/Python
* **Windows:** Installiere über [Connector/Python Version 8 Windows](https://downloads.mysql.com/archives/c-python/) den Connector.
* **Linux:** Installiere über [Connector/Python Version 8 Linux](https://dev.mysql.com/downloads/connector/python/) den Connector, nachdem du dein Linux-System ausgewählt hast.

### Python Module 
1. Öffne die Konsole/Terminal 
2. Installiere das Modul ftrobopy mit dem Befehl `pip install ftrobopy`
3. Danach installiere das Modul pymongo mit dem Befehl `pip install pymongo`
4. Zuletzt installiere das Modul pyzeebe mit dem Befehl `pip install pyzeebe`

## USB-Treiber für den TXT-Controller
1. Lade unter [USB-Treiber Dowload](https://www.fischertechnik-schweiz.ch/de/downloads) den USB-Driver herunter. 
2. Den Download findest du unter **Wichtige ROBOTICS Downloads > TXT Controller > USB Driver Win 64/32**

***
# Anleitung für eine erfolgreiche Prozessausführung

1. Verbinde deinen Laptop über ein USB-Kabel mit dem TXT-Controller des Lagerroboters und schalte diesen an
2. Prüfe, ob der MySQL und MongoDB Server am laufen sind 
3. Starte den "Order processing" Prozess in der Camunda Cloud
4. Zeige dir die gestartete Prozessinstanz in "Operate" an und klicke auf die User Task "Input order details", um in die "Tasklist" zu gelangen
5. Trage die Daten in das Formular ein und bestimme, ob ein- oder ausgelagert werden soll
6. Starte die beiden Python Skripte "ProcessOrder.py"  und "WarehouseOperation.py" in zwei verschiedenen Terminals
7. Der Prozess sollte jetzt durchlaufen werden und der Lagerroboter sollte die entsprechende Aktion (Ein - oder Auslagerung) durchführen
