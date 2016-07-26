##Grundlegendes und Intsallation

Die RWD-App wurde mithilfe von Angular 2 erstellt. Für die Installation von Angular und den dazu benötigten Konponenten kann [das Quickstarttutorial des Frameworks](https://angular.io/docs/ts/latest/quickstart.html) hinzugezogen werden.

Innerhalb der Projektstruktur können mit `npm install` fehlende Abhängigkeiten installiert und mit `npm start` der Entwicklungsserver gestartet werden.

## QR-Scanner

Für den QR-Scanner wurde eine bereits bestehende javascript-Biblithek verwendet, welche in Github unter folgendem Link zu finden ist: https://github.com/LazarSoft/jsqrcode .
Diese Bibliothek verwendet den Reed-Solomon-Decoder um die QR-Codes zu dekodieren. 
Da dieser Decoder nur QR-Codes bis Version 6 verarbeiten kann und die generierten QR-Codes   der Evaluation nicht dieser Version entspricht, mussten einige Anpassungen im Backend vorgenommen werden. Die Version der Codes wurde demnach auf eine geringere Version reduziert:
   
Dazu wurden folgende Änderungen getätigt: 
im PraticipantService :
GenerateQRC : das ErrorCorrectionLevel musste auf L gesetzt werden, 
die QRCGenerationSize auf SMALL

diese beiden Änderungen mussten ebenfalls im EvaluationService vorgenommen werden

Des Weiteren: in der PDFGeneration → PD_Jpeg den 3. Parameter auf 1.0f setzen

Der QR-Scanner basiert im Gegensatz zur restlichen Anwendung auf Angular v1. Aus diesem Grund kann diese Komponente nicht direkt die ausgelesenen Daten aus dem QR-Code in einen Service schreiben. Zur Übermittlung der Daten des QR-Codes wurde daher der LocalStorage verwendet.

## QuestionDataService

Der QuestionDataService verwaltet die Daten der Anwendung und enthält Methode für die Erstellung einer Anfrage an das Backend. Es handelt sich hierbei um einen Service, daher ist er von jeder Komponente zu erreichen. Er speichert die deviceId, das JSON mit dem Fragen, welche vom Backend erhalten wurden, eine Liste der Antworten zu den Text-Fragen, eine Liste zu den Antworten der Single-Choice-Fragen, das VoteToken für das Backend und die Adresse des Backends, den Studiengang und eine Liste von Bilder für die Textfragen.

In dem QuestionDataService gibt es eine Methode zur Abfrage der Fragen für die Evaluation vom Server, sowie eine Methode zum Senden der Antworten an den Server. Bei der Anfrage der Fragen wird eine POST-Anfrage generiert. Bei dem Senden der Antworten wird ein MultiPart-Anfrage benötigt. Um diesen effizient umzusetzen, wurde das [angular2-multipartFrom Projekt](https://github.com/wangzilong/angular2-multipartForm) verwendet. Vor dem Hinzufügen von Bilder zu einer Anfrage werden vorhandene Bilder in ein Archiv verpackt. Dazu wurde die JS-Bibliothek [JSZip](https://stuk.github.io/jszip/) verwendet.

Der Service enthält jeweils eine Methode, um eine Antwort für die Text-Frage und eine Antwort für eine Single-Choice-Frage hinzuzufügen. Es wird hierbei zunächst überprüft, ob es für die Fragen bereits eine Antwort gibt. Ist dies der Fall wird die Antwort überschrieben. Im anderen Fall wird die Antwort hinzugefügt.

Es gibt außerdem eine Methode für das Hinzufügen von einem Bild zu einer List. Neben der Liste wird eine weitere Liste geführt, welche dem Bild einer Frage zuordnet. Dadurch ist es möglich das Bild für eine bestimmte Frage abzufragen und das Bild einer bestimmten Frage zu löschen. Beim Hinzufügen des Bildes wird nicht überprüft, ob es für die Frage bereits ein Bild wird. Dadurch wäre es möglich mehrere Bilder für eine Frage hinzuzufügen. Bisher ist die Maximalanzahl an Bildern für eine Text-Frage eins, deswegen wird in der Komponente für die Text-Fragen vor dem Einfügen eines Bildes geprüft, ob bereits ein Bild vorhanden ist und gegebenenfalls ersetzt.

Der Studiengang kann ebenfalls durch eine Methode gesetzt werden.

Der Service generiert einmalig eine deviceId. Hierzu wird eine UUID generiert.

Die Adresse des Backends, sowie das VoteToken werden aus dem JSON gelesen, welches durch den QR-Scanner zur Verfügung gestellt wird.

##Views

Für jeden Grundlegende Funktion bzw. Fragetyp wird ein Modul erstellt, womit sich 7 Module ergeben:
* App (Root, bleibt dauerhaft aktiv)
* Start-Screen (start)
* Auswahl des Studiengangs (Choose-Course)
* Multiple Choice Fragen (multiple-choice-question)
* Text-Fragen (text-question)
* Sender (sender)
* Navigation (navigation)

Jedes Modul folgt dabei dem [Component-Template-Schema](https://angular.io/docs/ts/latest/guide/architecture.html), das von Angular 2 empfohlen wird. Das Template wird als HTML-Template in eine eigene Datei verlegt und in der component.ts angegeben.

####Einstellung von @Component und Aufbau der Komponente

`@Component` ist Bestandteil jeder Komponente und enthält die Konfiguration für die korrekte Initiierung und Darstellung der Komponente. Folgende Tags werden belegt:
* `selector`: Namensgebung des Templates. Die Komponente kann anschließend mithilfe des Selectors als Element in eine HTMl-Datei geladen werden (mehr dazu im Punkt Navigation), sofern sie nicht selbst aktiv ist.
* `moduleID`: ID der Komponente. Wird lediglich benötigt um das Laden der Templatedatei aus dem Root-Ordner des Moduls zu gewährleisten.
* `templateURL`: Name der Templatedatei. Alternativ kann in `template` direkt das HTML-Dokument eingetragen werden.

Die Komponentenklasse enthält alle Funktionen inkl. der importierten Lifecycle Hooks (mehr dazu in ngOnInit())

### App

App ist Root der Anwendung und wird immer geladen. Dort wird der QuestionDataService als Provider mittels `providers: [QuestionDataService]` in der Komponentenkonfiguration eingebunden.
Das Template besteht nur aus `<router-outlet>` dem primären Ladebereich der App, in dem Tochterelemente dargestellt werden.

###Start-Screen

Der Start-Screen dient lediglich der Darstellung des Templates. Im Template wird ein Button mit der Funktion `startApp()` verknüpft, der die Weiterleitung zum QR-Scanner anstößt.

### Auswahl des Studienganges

In dieser Komponente wird die Auswertung des QR-Scanners vorgenommen, der eine eigenständiges Modul ist, das nicht mit den andere Modulen zusammenarbeitet. Die vom Scanner ermittelten Daten werden im Zwischenspeicher des Browsers gelagert und bei der Initialisierung des Moduls herangezogen. Nach der Auswertung werden sie aus dem lokalen Speicher entfernt.

Innerhalb des Templates werden mithilfe einer `ngFor`-Schleife [variabel die gewünschte Anzahl an Buttons erstellt](https://angular.io/docs/ts/latest/guide/template-syntax.html#!#ngFor) und richtig belegt.

Innerhalb des Templates wird mihilfe des Aufrufes von `checkIfChosen` geprüft ob bereits eine gewählte Klasse vorhanden ist und gleicht diese mit dem Wert ab, der an das Element gebunden ist. Gleichen sich diese, erhält das Element die Klasse `course-true` und wird bei erneutem Besuchen des Views eingefärbt.

Jeder Button wird an die Funktion `onClick` gebunden, der den gebundenen Wert dem Antwortarray hinzufügt und je nach Wert `textQuestionsFirst` der Backend-Antwort entweder zu den Text- oder MC-Fragen weiterleitet.

####`ngOnInit()`

`ngOnInit()` ist eine Funktion zum Anknüpfen der Lifecycle-Hooks von Angular 2. Mehr Informationen und weitere Hooks sind [auf der Seite des Frameworks](https://angular.io/docs/ts/latest/guide/lifecycle-hooks.html) dokumentiert

### Multiple-Choice-Fragen

Es wird nur eine Komponente für alle MC-Fragen erstellt. Die Darstellung hängt von der angegebenen ID der Route ab. `ngOnInit()` wird nur einmal bei Start der ersten Frage aufgerufen (sofern nicht zwischendurch eine andere Komponente geladen wird).

Bei Initialisierung der Komponente werden die Multiple-Choice-Fragen sowie die ID aus der Route geladen. Somit kann eine korrekte Zuordnung der aktuellen Frage anhand der ID erfolgen. Mittels `this.route.params.subscribe` wird die Aktivität der Route observiert, sodass Änderungen in der ID umgehend umgesetzt werden.

Wie auch schon bei der Darstellung der Studiengänge wie die Frage sowie die möglichen Antworten dynamisch geladen. Genauso wird mithilfe von `checkIfAnswered` geprüft, ob diese Frage bereits beantwortet wurde und die gegebene Antwort markiert.

Die Interaktionselemente werden mit `onClickAnswer` verknüpft, das den gebundenen Wert speichert und zum nächsten Element weiterleitet.

### Text-Fragen

Bei Initialisierung des Moduls werden die Fragen, die gebenen Antworten sowie die gespeicherten Bilder geladen und angezeigt. `readImageFile` wird aktiviert sobald ein Bild hochgeladen wird und speichert das eingegebene Bild als File fürs Speichern und für de Darstellung. Die Badge des Bildes linkt zu `deleteImage`, welches die Werte auf den Nullzustand zurücksetzt. Bei Ruck auf 'Weiter' wird `onSubmit` aktiviert, welches die Werte der Textarea sowie die zwischengespeicherten Bilder für das Senden der Antwort vorbereitet und zur nächsten Frage weiterleitet. Vor dem Weiterleiten wird das Template resettet, da ansonsten eingegebene Text- und Bildwerte zwischen den Textfragen erhalten bleiben.

### Senden

In dem Modul wird lediglich geprüft, ob alle Fragen beantwortet wurden und die Sendefunktion des injezierten 'QuestionDataService' aufgerufen. Der Nutzer muss bestätigen, dass er trotzdem abschicken möchte, falls noch unbeantwortete Fragen vorhanden sind.
Nach erfolgreichen Abschluss der Evaluation wird `onSuccess` aufgerufen und auf die Startseite zurückgeleitet. 

### Navigation

Das Modul nutzt den injezierten QuestionDataService um ein Template für die Navigation zu erstellen. Dabei wird die [Template Syntax](https://angular.io/docs/ts/latest/guide/template-syntax.html) von Angular 2 eingesetzt.

Das Modul wird nicht wie die anderen Module dem Routing hinzugefügt, sondern über `directives: [NavigationComponent]` direkt in das Template eingebunden. Es kann dann über das Element `<navigation></navigation>` in dem Template aufgerufen werden.

## Routing

Ausgenommen von App und Navigation wird jedes Modul von Routing erfasst, um per URL erreichbar zu sein. Weitere Informationen zum Routing einer Applikation ist [in der Dokumentation des Frameworks](https://angular.io/docs/ts/latest/guide/router.html) einsehbar.