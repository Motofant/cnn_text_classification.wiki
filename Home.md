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