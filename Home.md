# Aufbau
## Hauptfiles
* preproc.py: 	enthält Funktionen zum Codieren von Texten
* pipeline.py: 	enthält Funktionen zum Aufbau der Pipeline, sowie die Pipeline selbst
* categorisation_cnn.py: enthält verschiedene Convolutional Neural Networks
* data_gen.py: 	enthält Datengenerator, benötigt für die Eingabe in CNN aus mehreren Dateien
## Zusatz
* test.ini: 	Konfigurationsdatei für pipeline.py
* cnn.ini: 	Konfigurationsdatei für categorisation_cnn.py 
* /stopword/:	enthält Stoppworte in txt-files 
* /weight/:	enthält Gewichte für die neuronalen Netze
* Pipeline_time.log:  Loggingfile, wird automatisch generiert 
## Daten
* /input/:	Pipelineinput
* /save/: 		Zwischenspeicher ordinal codierter Texte 
* /output/:	Pipelineoutput
* /results/:	Kategorisierung 

# Nutzung
## Vorbereitung für Textverarbeitung
Um die Anwendung korrekt nutzen zu können müssen zunächst sämtliche genutzte Ordner erstellt werden. Die benötigten Ordner sind in test.ini in der entsprechenden Konfiguration einzusehen. Das gleiche gilt für die genutzten Wörterbuchdateien. Da diese an Stelle 0 und 1 zwei festgelegte Begriffe stehen wird empfohlen, das Beispielwörterbuch zu kopieren oder die Funktion -dict nutzen. 
Zudem muss Datei für die Speicherung der Kategorien angelegt werden.

Die Anwendung liest einen Ordner als Eingabe ein. Aus diesem Grund sollten sich alle Texte, die als Trainingsdaten verwendet werden sollen, im selben Ordner befinden, das gleiche gilt für Testdaten. Es ist möglich mehrere Ordner nacheinander einzulesen. Zunächst werden sämtliche Ordner, die Trainingsdaten eingelesen und codiert. Ist dieser Prozess abgeschlossen kann der gleiche Vorgang für die Testdaten durchgeführt werden. Das Einlesen von gleichnamigen Dateien, sowie das mehrfache Einlesen einer Datei ist zu vermeiden.

Dabei werden die Dateien ordinal codiert zwischengespeichert und, nachdem sämtliche Ordner eingelesen wurden dem finalen Encoding unterzogen. Auf diese Weise kann die TF-IDF berechnet und sowie das W2V-Encoding generiert werden. 

## Eingabedaten
Die Eingabedaten müssen das CSV-Format besitzen. Trainingsdaten folgen dem Aufbau „Text Kategorie“. Diese Aneinanderreihung von Informationen wird durch tabspaces separiert.

## Durchführung der Textverarbeitung
Die Textverarbeitung wird durch die Kommandozeile verwendet. Der Aufruf umfasst pipeline.py, sowie den Eingabeordner. Zusätzlich können optionale Parameter, wie in der README beschrieben, angegeben werden. 

## Durchführung der Kategorisierung
Die Kategorisierung wird durch die zweite Konfiguration gesteuert. Durch das Anpassen der Parameter können die genutzte Konfiguration die Eingabedatei, Speicherort der Gewichte und der Fakt, ob es sich um Trainingsdaten handelt, geändert werden. 

## Abschluss
Ist die Kategorisierung abgeschlossen und soll keine weitere Datei codiert oder dem Netzwerk vorgegeben werden sind sowohl „text_count“ als auch „word_max“ auf 0 zurückzusetzen. 

# Fehler
Das mehrfache Einlesen einer Datei von Trainingsdaten führt zu einer Diskrepanz im Zwischenspeicher. In diesem Fall ist der Zwischenspeicher zu leeren. 
