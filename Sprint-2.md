# Sprint 2 Thematiken

Im Sprint 2 beschäftigen wir uns hauptsächlich mit der Programmierung eines getesteten und weiter verbessertem Chatbots im Vergleich zu Sprint 1.
Folgende Elemente werden nach Abschluss von Sprint 2 implementiert bzw. abgeschlossen sein:

**- einem weiter verbessertem variationsreichen natürlichen Dialog**

**- einem funktionierenden Backend, das passende Logik enthält.**

**- einige statische Elemente werden durch APIs oder aehnlichem ausgetauscht sein**

**- einem durchgefuehrtem Usability Testing.**
***

# Design

Im Designbereich widmen wir uns in diesem Sprint dem Usability und Concept Testing durch die Verwendung eines Ablaufplans (folgend), welchen wir mit unseren Probanden durchgegangen sind.

[USER TESTING](https://miro.com/app/board/uXjVP-pEp8g=/?moveToWidget=3458764541141313542&cot=14)

Beim User-Testing war uns wichtig darauf zu achten wie sich unsere Probanden verhalten und uns ebenso auf das nicht gesagte wie auch auf das gesagte der testenden zu konzentrieren.
Während der Tests sind uns wichtige Erkenntnisse der Probanden mitgeteilt worden, welche wir evaluiert und zur Implementierung eingesteuert haben.
Die Ergebnisse sowie unsere Erkentnisse der Testings finden Sie unter dem folgenden Link.

[EVALUATION](https://miro.com/app/board/uXjVP-pEp8g=/?moveToWidget=3458764541141313588&cot=14)

Nach Durchsicht der gesammelten Ergebnisse hat sich das Team darauf geeinigt sich in Sprint 2 auf die angesprochenen Rechtschreibfehler sowie der Implementierung der Möglichkeit lediglich Teil-Strings der gewünschten Anfrage einzugeben, sodass der Chatbot diese versteht.

<p align="left">
  <img src="https://cdn.discordapp.com/attachments/1052590138896695367/1064903916183113779/image.png" width="600">
</p>

***
### Das Look & Feel unseres Chatbots ...
   
  ...haben wir lediglich geringfügig angepasst. Gründe hierfür waren die folgenden:

 - Nach dem Feedback von Sprint 0 haben wir unser gesamtes Layout bereits überarbeitet
 - Nach der Layoutüberarbeitung in Sprint 1 und dem daran gefolgtem Feedback wurde das neue Layout sehr gelobt.
 - In unsren User Testings haben wir durchweg positive Resonanz bezüglich unserem Design/Layout erhalten.



***
### Unser digitales Zuhause für Archie
Wir haben unserem Archie ein eigenes zu Hause gegeben, wie in dem folgendem Bild zu erkennen ist:

<p align="left">
  <img src="https://cdn.discordapp.com/attachments/1040271483001389067/1063386400692654080/Archie_Home_V1.JPG" width="500">
</p>

Das Zuhause ist ebenfalls auf der Chatbot Website integriert. 
***

## Creative Vision

### Eine kleine Page für Archie:

[Creativ Vision Page.pdf](https://github.com/ID-Start-Winter22/chat-team-1/files/10438262/Creativ.Vision.Page.pdf)



***

## Zusammenfassung Design

Zusammenfassend finden Sie folgend noch unsere gesammelten Arbeiten im Bezug auf den Designteil von Sprint 2:

[Zusammenfassung_Design_Sprint_2.pdf](https://github.com/ID-Start-Winter22/chat-team-1/files/10455840/Zusammenfassung_Design_Sprint_2.pdf)

***
# Informatik
## pip install icalendar
Es wurde die icalendar Bibliothek verwendet um die Kalender Datei mit den externen Daten einzulesen. 

`pip install icalendar`

## Ziele Sprint 2
Ziel ist es den bestehenden Chatbot iterativ zu verbessern. Wir wollen dies umsetzen indem wir: 
- Bessere Antworten auf die gestellten Fragen liefern. (Wichtiges konkreter beantworten und die richtige Lösung zur gestellten Frage anbieten)
- Die Usability verbessern. (Wie gehen wir mit missverstanden Fragen um? Wie kann ich trotzdem eine hilfreiche Antwort liefern?) 
- Wie schaffen wir Workarounds um Fehler von Rasa auszugleichen? 
- Wie schaffen wir Errorprevention im Hinblick auf Rechtschreibfehler oder nicht von uns vorausgesehen Nutzereingaben?  
- Wie erhalten wir den geplanten tone of voice und schaffen eine leichte und eine wünschenswerte Nutzung? 

## Issues

Im Informatikteil des aktuellen Sprints widmen wir uns den folgenden Issues, welchen wir uns stellen mussten:

[LINK ZU ISSUES](https://github.com/ID-Start-Winter22/chat-team-1/issues)

Jedes unserer Teammitglieder wurde mit der Lösung von mindestens einem Issue beauftragt, welches durch ein anderes Mitglied unserer Mannschaft "gereviewed" und "geclosed" wurde.
***
## Probleme und Lösungsstrategien in Sprint 2  

Am Ende von Sprint 2 haben wir alle Issues des Sprints schließen können. Die größte Herausforderung der jeweiligen Issues bestand in folgenden Thematiken:

Im Sprint 2 haben wir uns im Informatikteil auf die Anbindung einer externen Datenbank konzentriert. Ein Workaround musste geschaffen werden, da es nicht möglich war, Stundenpläne und Veranstaltungsorte der einzelnen Module mit der Moodle-API auszulesen, da diese nicht in Moodle eingetragen waren. Daher entschieden wir uns, die Kalenderdatei aus dem Portal "nine" als externe Datenquelle zu verwenden. Wir haben uns beim Coding besonders auf die Verbesserung der Benutzerfreundlichkeit und Fehlerprävention konzentriert, z.B. indem wir eine Implementierung fanden, die Namensgleiche Module unterscheiden kann und Rechtschreibfehler, Auslesefehler des Rasa Frameworks und Falscheingaben des Nutzers ausgleicht. Es war jedoch nicht möglich, Fehler des Rasa Frameworks vollständig zu vermeiden. Unsere Lösung war es, eine personalisierte Antwort zu geben, die den Nutzern zeigt, wie sie die Funktion richtig verwenden können, indem wir einen Text verwenden, der vom Code immer verstanden wird.

## Some Goodies
### Handschriftliche Notizen zur Programmierung
<p align="left">
  <img src="https://cdn.discordapp.com/attachments/1052590138896695367/1064893816861106206/Frame_4.jpg" width="600">
</p>

Das rechte Bild ist eine Skizze wie sie im Buche steht. Schnell das Konzept und ab geht's in den Code, der etwas verständlicher Implementiert wurde.  
Es beschreibt die Planung einer Filterfunktion, die es schafft immer den passendsten Eintrag in einer Liste zu finden. 
So werden auch fast Namensgleiche Module wie CT und CT-Praktikum unterschieden. 
Sie durchsucht eingelesene Wort Schnipsel, gleicht sie mit den Einträgen ab und zählt in einem "True-Counter" wie gut die Schnipsel auf welchen Eintrag zutreffen. 
Zum ausprobieren: 
"Wo habe ich mOnt das Fach Com PrAk" 
Wenn das Fach im Kalender an diesem Tag eingetragen ist, wird Archie verstehen dass er nach montags nach dem CT- Praktikum und nicht nach der Vorlesung gefragt wird. 

Nur mir "Com" versteht Archie, dass die Vorlesung gemeint ist durch den "True-Counter" 

***

## Tag

Unter diesem Link ist der aktuelle "Tag" zu Sprint 2 einsehbar, sodass Sie sich einen überblick über den aktuellen Stand der Dinge in Hinsicht auf unsere Programmierarbeit machen können:

[Tag Sprint_2](https://github.com/ID-Start-Winter22/chat-team-1/tree/Sprint_2)
***
## Branch
Unter dem folgenden Link gelangt man zu unserem aktuellen GitHub Main Branch:

[MAIN BRANCH](https://github.com/ID-Start-Winter22/chat-team-1/tree/main)
***

## Zusammenfassung

Abschließend finden Sie unter folgendem Link die Präsentation von unserem Sprint 2:

[Review Sprint 2.pdf](https://github.com/ID-Start-Winter22/chat-team-1/files/10455950/Review.Sprint.2.pdf)


