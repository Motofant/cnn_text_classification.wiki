* Das mehrfache Einlesen einer Datei von Trainingsdaten führt zu einer Diskrepanz im Zwischenspeicher. In diesem Fall ist der Zwischenspeicher zu leeren. 

* Leere Wörterbücher des W2V-Encoding müssen für die Einträge "BLANK" and "NOT IN TRAINING" neben einer Spalte für die Documentfrequency auch jeweils eine für jede Kategorie aufweisen. Diese müssen im Moment händisch hinzugefügt werden.