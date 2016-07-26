# Installation

Die Installation setzt das vorhandensein von git, jnode und ionics vorraus.
Für die unterschiedlichen Zielsystemteme müssen die Hersteller SDKs bezogen und eingerichtet werden.

folgende Befehle sind in der Console des jeweiligen Betriebssystems einzugeben:
 * **git clone https://github.com/TH-Brandenburg/University-Evaluation-RWD-Hybrid -b Hybrid**
 * **cd University-Evaluation-RWD-Hybrid**
 * **ionic platform add ios** (falls IOS Zielsystem )
 * **ionic platform add android** (falls Android Zielsystem )
 * **ionic plugin add phonegap-plugin-barcodescanner**
 * **ionic plugin add cordova-plugin-camera**
 * **ionic resources**

folgender Befehl erstellt die plattformspezifischen Pakete
 * **ionic build ios** oder **ionic build android*

lokales Hosten der App als Webapp zu Debugzwecken, kann mit folgendem Befehl erreicht werden:

 * **ionic serve** 


# Schnittstelle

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
* Setzen des **sendAnswersFailedCallback** zur Fehlerbehandlung
* Setzen des **sendAnswersSucceedCallback** (Ausführung bei Erfolg)

# Views

## Allgemein

Jede View setzt sich aus zwei Grundelementen zusammen. Eine Repräsentationsansicht, welche mit html und css beschrieben wird und eine Modell-/Kontroller-Schicht, welche in Typescript geschrieben ist. Im Wiki wird nur auf die letzere Schicht eingegangen.

## Navigation

### Seitenwechsel
Aufgrund Probleme, mit dem Injektieren von Klassen, muss jede View die Funktion **goTo(type: String,counter:Number)** besitzen. Diese Funktion steuert den internen NavController und übergibt die Zuordnung für die Auswahl der Fragen. Mit der Funktion **navParams.get('pagecounter')** können diese Parameter abgefangen werden.

## Markierung
Aufgrund der dynamischen Generation der Navigation ist es notwendig eine Funkton zu schreiben, welche die aktive Seite hervorhebt. 

### CSS Klassen festlegen
Die Methode **getClass()** überprüft die aktuelle Stellung im Fragen-Array mit der Position der markierten Frage. Als Resultat liefert sie Klassennamen, welche im CSS Dekodiert sind.  

## HomePage
Die HomePage Klasse befindet sich in der home.ts, sie enthält die Schnittstellen-Implementation für die Barcode-Funktion und gibt diese an die Klasse QuestionDataService weiter.

### Barcode einscannen
Die Methode **scan()** greift direkt auf die Kameraschnittstelle des mobilen Endgerätes zu, dabei wird der QR-Code als String interpretiert und mit **QuestionDataService.setBarcodeData(barcodeData.text)** an die Klasse QuestionDataService übergeben. Die Funktion verwendent folgende Callback-Funktionen:
 * QuestionDataService.getQuestionFailedCallback  (Fehler bei der Serververbindung oder beim Token)
 * QuestionDataService.getQuestionSucceedCallback (Benachrichtigung und Übergabe des Surveys bei Erfolg)

### automatische Schleife
Die Methode **onPageLoaded()** sorgt dafür, dass die Methode **scan()**, beim Erfolgreichen Ladens der Seite, ausgelöst wird.

## CommitViewPage
Die CommitViewPage Klasse befindet sich in der comment-view.ts, sie enthält die Schnittstellen-Implementation für Kamera- und Text-Eingabefunktionen und gibt diese an die Klasse QuestionDataService weiter.

### Foto aufnehmen
Die Methode **takepic()** greift direkt auf die Kameraschnittstelle des mobilen Endgerätes zu, dabei wird das Bild in einen base64 String konvertiert und in den Array QuestionDataService.answerFiles zwischengespeichert. 
Um diesen Vorgang erfolgreich durchzuführen müssen folgende Punkte vorbereitet werden:
* Es werden derzeit nur Android, Ios und Windowsphone als Betreibssystem unterstützt.

### Foto löschen
Die Methode **deletepic()** löscht das aktuelle Bild aus den Array QuestionDataService.answerFiles. Dazu wird das aktuelle Bild mit den Wert null überschrieben.

### Text speichern
Die Methode **saveText()** greift direkt auf die Tastaturschnittstelle des mobilen Endgerätes zu, dabei wird der Text in den Array QuestionDataService.textAnswers gespeichert. Diese Funktion wird immer beim Verlassen der View ausgeführt.

## CommitViewPage
Die CommitViewPage Klasse befindet sich in der send-view.ts und Implementiert die Schnittstelle für das Senden der gesammelten Daten.

### Text senden
Die Methode sendResult greift auf die Funktion **QuestionDataService.sendAnswers(), um die Antwort-Daten zum REST-Server zu senden.


