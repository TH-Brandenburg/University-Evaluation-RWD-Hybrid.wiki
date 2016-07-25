## QuestionDataService

Die QuestionDataService Klasse befindet sich in der global.ts, enthält statische Variablen und steht allen Komponenten zur Verfügung die Zugriff auf Fragen, Antworten und Funktionalitäten zum Abrufen/Senden dieser benötigen. Der Datenaustausch wird über die REST-Schnittstelle des Backend's durchgeführt.

###Daten/Fragen holen
Die Methode **getQuestion()** führt einen POST-Request durch, der die Fragen eines Fragebogens abruft.
Um diesen Vorgang erfolgreich durchzuführen müssen folgende Punkte vorbereitet werden:
* Setzen der Barcode-Informationen durch **setBarcodeData(barcodeJsonString)**
* Setzen des **getQuestionFailedCallback** zur Fehlerbehandlung
* Setzen des **getQuestionSucceedCallback** (Ausführung bei Erfolg)

###Daten/Antworten senden
Die Methode **sendAnswers()** führt einen POST-Request durch, der die Antworten des Users sendet.
Um diesen Vorgang erfolgreich durchzuführen müssen folgende Punkte vorbereitet werden:
* Setzen der Antworten mit **addTextAnswer()** & **addMultipleChoiceAnswer()**
