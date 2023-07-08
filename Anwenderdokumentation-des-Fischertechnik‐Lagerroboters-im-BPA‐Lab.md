# Einführung 
Diese Dokumentation soll dazu dienen, dass Studierende des Studiengangs „Wirtschaftsinformatik“, die das Modul „Prozessmanagement“ absolvieren möchten, alle notwendigen Informationen haben, damit sie den Fischertechnik-Lagerroboter des BPA-Labs in ihrem Prozessautomatisierungsprojekt mit der Camunda 8 Cloud Plattform einsetzen können.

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
Der Lagerroboter ist ein Produkt von [Fischertechnik](https://www.fischertechnik.de/de-de), das aus einem Baukasten konstruiert wurde. Der Roboter hat einen Greifarm der sich mithilfe eines Motors horizontal und vertikal bewegen kann. Neben dem Greifarm gibt es ein Hochregal mit sechs Lagerplätzen, die der Greifarm ansteuern und einen Gegenstand in diese einlagern oder auslagern kann. In diesem Modell werden abgerundete Bausteine von Fischertechnik als Gegenstände genutzt.

***

# Übersicht über die Komponenten
Nachfolgend werden alle Komponenten, die für den Einsatz des Lagerroboters benötigt werden, aufgeführt. Dabei wird zwischen Hardware, Software und BPMN-Prozessmodellen zur Ausführung des Prozesses in Camunda 8 unterschieden.

## Hardware
Neben den bereits genannten physischen Elementen (Greifarm mit Motor und Hochregal), die die konkreten Funktionen des Lagerroboters ausführen, gibt es zusätzlich noch einen **TXT Controller** von Fischertechnik, über den die Programme ausgeführt werden, die z. B. die Motorbewegungen bestimmen. 

## Software

### Camunda 8, PMN-Modelle und Camunda Forms
* **Camunda 8 Cloud** für die Modellierung und Implementierung von Prozessen, die z. B. den Lagerroboter integrieren können.
* **Warehouse Operation** als Prozess für die Ein- und Auslagerung.
* **Order processing** als übergeordneter Beispielprozess, der den "Warehouse Operation" Prozess aufruft.
* **Warehousing data** als Camunda Form im "Order processing" Prozess, um die notwendigen Inputdaten für den "Warehouse Operation" Prozess zu erfassen

### Datenbanksysteme (lokal gehostet)
* **MySQL** für die digitale Verwaltung der ein- und ausgelagerten Gegenstände
* **MongoDB** für die Speicherung der Eventdaten (Ein- und Auslagerung) und Analyse

### Python und Module
* **Python** als Programmiersprache für den Code zur Kommunikation mit der Camunda 8 Cloud und Steuerung des Lagerroboters
* **ftrobopy** als Python Modul mit Funktionen zur Motorsteuerung des Lagerroboters
* **pymongo** als Python Modul, um über Python mit dem MongoDB Server zu kommunizieren
* **pyzeebe** als Python Modul für die Erstellung von Job Workers, die mit Zeebe (Camunda 8 Workflow Engine) kommunizieren können

### USB-Treiber für den TXT-Controller 
USB-Treiber, damit die Python Skripte, über z. B. den eigenen Laptop ausgeführt werden können. Das eigene Gerät muss hierfür über ein USB-Kabel mit dem TXT-Controller verbunden sein.

***

# Installationsanleitung
