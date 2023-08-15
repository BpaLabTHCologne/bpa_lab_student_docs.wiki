# Integration anhand eines Beispielprozesses
Um in Camunda 8 einen Subprozess über eine Aktivität in einem Prozessmodell aufrufen zu können, kann eine sogenannte "Call Activity" genutzt werden. 
Folgend wird anhand eines Beispielprozesses die Integration des "Warehouse operation"-Prozesses mithilfe einer "Call Activity" erläutert. 

## Beispielprozess "Order processing" 
![image](https://github.com/BpaLabTHCologne/bpa_lab_student_docs/assets/134142150/0ba37d3a-912c-47fd-8d1a-873a9a536927)

Der Prozess besteht insgesamt nur aus zwei Aktivitäten. In **"Input order details"** werden die notwendigen Prozessdaten über eine User Task, die eine Camunda Form nutzt, übergeben. Die zweite Aktivität ist **"Warehouse operation"** und ist, wie oben erwähnt, eine "Call Activity", die einen Subprozess aufruft.

### "Input order details"
![image](https://github.com/BpaLabTHCologne/bpa_lab_student_docs/assets/134142150/edc71b88-8f94-4878-9e5d-8afedc36354c)

* **shelf_id** wird benötigt, um das Regal für die Ein- oder Auslagerung festzulegen. _(Da nur ein Regal vorhanden ist, ist 1 der Default-Wert)_
* **place_id** wird benötigt, um den Lagerplatz für die Ein- oder Auslagerung festzulegen.
* **item** ist der Name des Gegenstandes, ein- oder ausgelagert werden soll.
* **Tasktype** legt fest, ob ein- oder ausgelagert wird. _(Hat die Werte "store" oder "exstore")_

### "Warehouse operation"
![image](https://github.com/BpaLabTHCologne/bpa_lab_student_docs/assets/134142150/62ef6ade-9738-48c6-a8e3-8bf802b3d628)

In den Eigenschaften der "Call Activity" kann der aufzurufende Prozess mit der Aktivität verbunden werden. Dafür muss der Prozess, der aufgerufen werden soll, aber im gleichen Projektordner wie der aufrufende Prozess sein. Um den Aufruf in der Aktivität zu implementieren, muss in der Eigenschaft "Called element" die Prozess ID des aufzurufenden Prozesses angegeben werden. Weitere Infos finden man in der [Dokumentation von Camunda 8 zu "Call Activities"](https://docs.camunda.io/docs/components/modeler/bpmn/call-activities/).
In diesem Fall wird außerdem ein Input für den "Warehouse operation" aus dem aufrufenden übergeordneten Prozess benötigt. Der Input ist der Tasktyp, der in der User Task "Input order details" erfasst wird. Diese Prozessvariable muss hier an den aufgerufenen Prozess übergeben werden, weil sie im "Warehouse operation"-Prozess für die Prozesslogik benötigt wird.


# Voraussetzungen für eine erfolgreiche Prozessausführung

1. Verbinde deinen Laptop über ein USB-Kabel mit dem TXT-Controller des Lagerroboters und schalte diesen an
2. Prüfe, ob der MySQL und MongoDB Server am laufen sind 
3. Starte den "Order processing" Prozess in der Camunda Cloud
4. Zeige dir die gestartete Prozessinstanz in "Operate" an und klicke auf die User Task "Input order details", um in die "Tasklist" zu gelangen
5. Trage die Daten in das Formular ein und bestimme, ob ein- oder ausgelagert werden soll
6. Starte die beiden Python Skripte "ProcessOrder.py"  und "WarehouseOperation.py" in zwei verschiedenen Terminals
7. Der Prozess sollte jetzt durchlaufen werden und der Lagerroboter sollte die entsprechende Aktion (Ein - oder Auslagerung) durchführen