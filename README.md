# EMR Ausschreibungen

Hilft Inhabern von Gebäudereinigungen bei öffentlichen Ausschreibungen und Anfragen großer Unternehmen, für Kunden
der EMR Unternehmensberatung GmbH mit laufendem Programm. Der Skill erklärt die Unterlagen in einfacher Sprache,
prüft Frist, Zuschlags- und K.O.-Kriterien und übersetzt die Formulare in wenige Fragen. Er rechnet nicht. Die
Preise kommen aus der EMR Angebotserstellung.

## So geht es

1. Das Plugin in Claude unter Anpassungen › Plugins hinzufügen, aus dem Verzeichnis oder als Datei hochladen.
2. Im Plugin unter Konnektoren den Connector EMR Angebotserstellung verbinden. Es öffnet sich die Anmeldeseite von
   EMR. Dort die E-Mail-Adresse der EMR-Akademie eingeben und den Code aus der E-Mail eintragen. Ist das Plugin EMR
   Angebotserstellung schon verbunden, ist es derselbe Connector mit derselben Anmeldung.
3. In einem neuen Chat die Ausschreibungsunterlagen hochladen.

## Was das Plugin sendet und speichert

- Anmeldung: Die eingegebene E-Mail-Adresse geht an den Server von EMR. Der Server prüft im Kundensystem von EMR,
  ob es dazu ein Kundenkonto gibt, und schickt einen Code an diese Adresse.
- Anleitung: Zu Beginn jedes Chats lädt Claude die Anleitung vom Server von EMR, nur mit gültigem Zugang.
- Rückmeldungen: Kann der Skill etwas nicht oder korrigiert der Nutzer eine Aussage, schickt Claude eine kurze
  Meldung ohne Namen und Kontaktdaten von Auftraggebern an EMR. Claude sagt das jeweils in einer Zeile.
- Das Plugin enthält keine Programme. Es besteht aus einer kurzen Einstiegsanleitung und dem Verweis auf den
  Connector.

Der Server läuft bei Google Cloud in Frankfurt. Ein Konto bei EMR und einen laufenden Vertrag braucht, wer den Skill
nutzen will. Fragen an die EMR Unternehmensberatung GmbH: info@emr-unternehmensberatung.de
