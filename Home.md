# Willkommen zum University-Evaluation-RWD-Hybrid Wiki!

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
