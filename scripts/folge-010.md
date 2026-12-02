# Klöbels KI-Podcast – Folge 10: Datenschutz und Kundendaten

MIRA: Guten Morgen und willkommen zur zehnten Folge von Klöbels KI-Podcast. Ich bin Mira.

JAN: Und ich bin Jan. Hallo.

MIRA: Letztes Mal ging es um Halluzinationen. Unser wichtigster Rat war: Leg das echte Material auf den Schreibtisch, dann muss die KI nichts erfinden. Heute kommt die Gegenfrage. Welches Material darf da überhaupt hin? Es geht um Datenschutz und Kundendaten.

JAN: Ein Thema, bei dem viele entweder zu locker sind oder so vorsichtig, dass sie die KI für ihre eigentliche Arbeit gar nicht mehr nutzen. Beides ist schade.

MIRA: Ich fange mit einer Situation an, die ich gut kenne. Ein Kunde schickt mir einen Export aus seinem Shopsystem. Alle Bestellungen der letzten drei Monate. Ich soll herausfinden, warum der Warenkorbwert gesunken ist. Die Datei ist riesig, und die KI wäre für so eine Auswertung perfekt. Also einfach hochladen?

JAN: Erst mal reinschauen, was in der Datei steht. In so einem Export stehen meistens Namen, Mailadressen, Lieferadressen, manchmal Telefonnummern. Das sind personenbezogene Daten von Menschen, die mit dir überhaupt nichts zu tun haben. Die haben im Shop deines Kunden bestellt, nicht bei dir.

MIRA: Und für die Frage nach dem Warenkorbwert brauche ich keinen einzigen Namen.

JAN: Genau. Und das ist schon der Kern der ganzen Folge. Die meisten Analysen brauchen die heiklen Spalten gar nicht. Wer die vor dem Hochladen rausnimmt, hat das größte Problem schon gelöst.

MIRA: Bevor wir zu den Handgriffen kommen: Was passiert eigentlich mit den Daten, wenn ich sie in einen Chat lege? Ich glaube, da haben viele ein ziemlich vages Bild.

JAN: Die Daten verlassen deinen Rechner und landen auf den Servern des Anbieters. Dort werden sie verarbeitet, damit das Modell antworten kann. Und sie werden eine Zeit lang gespeichert, mindestens so lange, wie der Chat existiert. Was danach passiert, hängt vom Anbieter, vom Tarif und von deinen Einstellungen ab.

MIRA: Du meinst die Frage, ob mit meinen Chats trainiert wird.

JAN: Das ist eine der Fragen. Bei den großen Anbietern gibt es in den Einstellungen eine Möglichkeit festzulegen, ob deine Unterhaltungen zur Verbesserung der Modelle verwendet werden dürfen. Wie die Option genau heißt und was voreingestellt ist, ändert sich immer wieder. Deshalb sage ich hier keinen Menüpunkt, sondern: Schau einmal selbst in deinen Einstellungen nach, und zwar bei jedem Dienst, den du benutzt.

MIRA: Und der Tarif macht auch einen Unterschied?

JAN: Einen großen. Private Konten und Geschäftstarife für Teams oder Unternehmen haben oft unterschiedliche Bedingungen. Bei den Geschäftstarifen ist in der Regel vertraglich geregelt, dass die Daten nicht zum Training genutzt werden, und man bekommt einen Vertrag zur Auftragsverarbeitung. Aber auch das solltest du für deinen konkreten Dienst nachlesen, nicht einfach annehmen.

MIRA: Vertrag zur Auftragsverarbeitung. Das klingt nach Juristendeutsch. Was heißt das in meinem Alltag?

JAN: Vorweg: Wir sind keine Anwälte, und das hier ist keine Rechtsberatung. Aber das Grundprinzip ist einfach. Wenn du personenbezogene Daten für einen Kunden verarbeitest und dafür einen fremden Dienst einsetzt, dann verarbeitet dieser Dienst die Daten in deinem Auftrag. Die Datenschutz-Grundverordnung verlangt dafür einen Vertrag, in dem steht, was der Dienst mit den Daten darf und was nicht. Das ist dieser Vertrag zur Auftragsverarbeitung.

MIRA: Und bei einem privaten Konto, das ich mit meiner Kreditkarte abschließe?

JAN: Da gibt es so einen Vertrag oft nicht. Und dann hast du eine Lücke, sobald echte Personendaten aus Kundenprojekten reingehen. Deshalb die einfache Regel: Personendaten von Endkunden gehören nicht in ein privates KI-Konto. Punkt.

MIRA: Jetzt gibt es ja noch eine zweite Sorte von heiklen Daten. Die Umsatzzahlen meines Kunden sind keine Personendaten. Trotzdem würde der sich bedanken, wenn die irgendwo herumliegen.

JAN: Richtig, und das vergessen viele. Datenschutz im engen Sinn betrifft Menschen. Vertraulichkeit betrifft Geschäftsgeheimnisse. Umsätze, Margen, Einkaufspreise, Strategiepapiere, die Pläne für das nächste Quartal. Hier zählt vor allem, was du mit deinem Kunden vereinbart hast. Oft steht in Verträgen eine Vertraulichkeitsklausel. Und die kann durchaus bedeuten, dass du solche Daten nicht ohne Weiteres an Dritte gibst.

MIRA: Und ein KI-Anbieter ist ein Dritter.

JAN: Ja. Deshalb rate ich zu einem ganz unspektakulären Schritt: Sprich es mit deinen Kunden an. Ein kurzer Satz reicht. Ich nutze für Auswertungen KI-Werkzeuge mit einem Geschäftstarif, ohne Training auf euren Daten, und Personendaten nehme ich vorher raus. Ist das für euch in Ordnung?

MIRA: Das wirkt auf den Kunden wahrscheinlich sogar professionell.

JAN: Ich glaube schon. Die meisten Kunden fragen sich das ohnehin. Wenn du es von dir aus ansprichst, hast du die Unsicherheit aus dem Raum. Und du weißt, woran du bist, wenn ein Kunde sagt: Bei uns bitte gar nicht.

MIRA: Okay. Jetzt brauche ich eine Faustregel für den Alltag. Ich will nicht bei jeder Datei eine halbe Stunde nachdenken.

JAN: Ich arbeite mit einer Ampel. Drei Farben, und jede Datei, jeder Text bekommt eine davon, bevor er in den Chat geht.

MIRA: Dann fang mit Grün an.

JAN: Grün ist alles, was ohnehin öffentlich ist oder nur dich betrifft. Deine eigenen Texte, allgemeine Fachfragen, eine öffentliche Produktseite, die Produktdaten aus einem Feed, die ja sowieso im Shop für jeden sichtbar sind. Auch Fantasiedaten, die du dir für ein Beispiel ausdenkst. Das kannst du ohne Bedenken in jeden Chat legen.

MIRA: Die Produktdaten aus dem Feed sind grün? Da hätte ich gezögert.

JAN: Titel, Beschreibungen, Preise, Kategorien, das steht alles im Shop. Wenn der Feed allerdings Einkaufspreise oder Margen enthält, dann rutschen diese Spalten in Gelb. Es kommt also auf die Spalten an, nicht auf den Dateinamen.

MIRA: Gut. Gelb?

JAN: Gelb sind vertrauliche Geschäftsdaten ohne Personenbezug. Umsätze, Kampagnenkosten, interne Auswertungen, Präsentationsentwürfe fürs Quartalsmeeting. Die dürfen in die KI, wenn drei Dinge stimmen. Du nutzt einen Tarif, bei dem nicht trainiert wird. Der Kunde ist einverstanden. Und du gibst nur das hinein, was du für die Aufgabe wirklich brauchst.

MIRA: Und Rot?

JAN: Rot bleibt draußen. Personendaten von Endkunden, also Namen, Mailadressen, Anschriften, Telefonnummern, Bestellhistorien, die sich einer Person zuordnen lassen. Dazu Zugangsdaten jeder Art. Passwörter, Schlüssel für Programmierschnittstellen, Zugänge zu Werbekonten. Und besonders sensible Dinge wie Gesundheitsdaten oder Bankverbindungen.

MIRA: Zugangsdaten. Das passiert öfter, als man denkt, oder? Man kopiert eine Fehlermeldung samt Konfiguration in den Chat, und mittendrin steht ein Schlüssel.

JAN: Das passiert ständig. Gerade beim Tracking. Jemand will wissen, warum ein Skript nicht feuert, kopiert den ganzen Codeblock rein, und da steht dann eben auch der geheime Schlüssel drin. Den solltest du vorher durch ein Wort wie Platzhalter ersetzen. Die KI braucht den echten Wert nicht, um den Fehler zu finden.

MIRA: Und wenn es doch passiert ist?

JAN: Dann den Schlüssel beim jeweiligen Dienst erneuern. Löschen aus dem Chat ist gut, aber darauf allein würde ich mich nicht verlassen. Ein neuer Schlüssel kostet dich fünf Minuten, und danach ist der alte wertlos.

MIRA: Kommen wir zum praktischen Teil. Anonymisieren. Wie mache ich aus einer roten Datei eine gelbe?

JAN: Zuerst ein Begriff, der oft verwechselt wird. Pseudonymisieren heißt: Du ersetzt den Namen durch etwas anderes, zum Beispiel Kunde siebzehn. Aber irgendwo gibt es noch eine Liste, auf der steht, wer Kunde siebzehn ist. Anonymisieren heißt: Der Bezug zur Person ist wirklich weg. Niemand kann ihn wiederherstellen, auch du nicht.

MIRA: Und warum ist der Unterschied wichtig?

JAN: Weil pseudonymisierte Daten rechtlich immer noch Personendaten sind. Sie sind besser geschützt, aber sie sind nicht grün. Für unsere Zwecke heißt das: Wo es geht, anonymisieren. Und wo du die Zuordnung später brauchst, bleibt die Zuordnungsliste bei dir und geht nie mit in den Chat.

MIRA: Dann nimm meinen Bestellexport. Was mache ich konkret?

JAN: Drei Handgriffe. Erstens: Spalten löschen. Name, Mail, Adresse, Telefon, alles weg. Für die Frage nach dem Warenkorbwert brauchst du das Datum, den Bestellwert, vielleicht die Anzahl der Artikel, die Kategorie und die Information, ob es ein Neukunde oder ein Bestandskunde war.

MIRA: Zweitens?

JAN: Zweitens: Kennungen ersetzen. Wenn du wissen willst, wie oft jemand wiederkommt, brauchst du eine Kundennummer. Die echte Kundennummer aus dem Shop ist aber selbst wieder ein Schlüssel zur Person. Also ersetzt du sie durch eine neue, fortlaufende Nummer, die nur in dieser Datei existiert.

MIRA: Und drittens?

JAN: Drittens: vergröbern. Statt der vollständigen Postleitzahl nur die ersten zwei Ziffern. Statt des genauen Zeitpunkts nur der Tag. Statt einzelner Bestellungen vielleicht gleich Summen pro Woche. Je gröber, desto sicherer. Und oft reicht es für die Analyse trotzdem völlig.

MIRA: Gibt es da Fallen?

JAN: Eine typische: die kleinen Gruppen. Wenn in deiner Tabelle steht, dass aus einem kleinen Ort genau eine Bestellung über achthundert Euro kam, für ein ganz bestimmtes Produkt, dann weiß jemand aus dem Ort vielleicht sofort, wer das war. Obwohl kein Name drinsteht. Deshalb lieber zusammenfassen, bis keine Zeile mehr auf eine einzelne Person zeigt.

MIRA: Das klingt nach viel Handarbeit bei einer großen Datei.

JAN: Und hier kommt mein Lieblingstrick. Lass dir von der KI das Werkzeug bauen, aber gib ihr dafür nicht die echten Daten.

MIRA: Wie meinst du das?

JAN: Du beschreibst der KI nur den Aufbau der Datei. Ich schreibe dann zum Beispiel: Ich habe eine Tabelle mit diesen Spalten, Bestellnummer, Datum, Kundennummer, Name, Mail, Postleitzahl, Bestellwert. Schreib mir ein kleines Skript, das die Spalten Name und Mail löscht, die Kundennummer durch eine fortlaufende Nummer ersetzt und von der Postleitzahl nur die ersten zwei Ziffern behält. Und dann gebe ich ihr drei Zeilen mit ausgedachten Werten als Beispiel.

MIRA: Und das Skript läuft dann bei mir auf dem Rechner.

JAN: Genau. Die echten Daten verlassen deinen Rechner erst, wenn sie schon anonymisiert sind. Wie man solche Skripte als Nicht-Entwickler zum Laufen bringt, ist übrigens eine eigene Folge weiter hinten im Lehrplan. Für den Anfang geht das Gleiche auch mit einer Tabellenkalkulation. Spalten löschen kann jeder.

MIRA: Und die KI einfach bitten, die Daten für mich zu anonymisieren?

JAN: Das ist der Klassiker, und er ist verkehrt herum. Wenn du der KI die echte Datei gibst, damit sie die Namen entfernt, dann hat sie die Namen ja schon gesehen. Die Anonymisierung muss passieren, bevor die Daten in den Chat gehen. Nicht danach.

MIRA: Das ist eigentlich logisch. Aber ich bin sicher, dass ich das schon mal genau so gemacht habe.

JAN: Da bist du nicht allein.

MIRA: Jetzt sind ja nicht alle Daten Tabellen. Ich lege oft Mails in den Chat. Eine schwierige Kundenmail zum Beispiel, auf die ich gut antworten will.

JAN: Bei Texten ist es eigentlich einfacher, man muss nur genauer hinschauen. Namen ersetzen durch Rollen. Statt des echten Namens schreibst du die Ansprechpartnerin beim Kunden. Statt des Firmennamens der Shop. Die Signatur mit Telefonnummer und Adresse komplett raus. Und den Verlauf darunter, den man so gern mitkopiert, auch.

MIRA: Und was ist mit indirekten Hinweisen? Wenn in der Mail steht: wir als größter Fahrradhändler in einer bestimmten Stadt.

JAN: Gutes Beispiel. Dann ist der Name zwar weg, aber jeder weiß, wer gemeint ist. Solche Details kannst du meistens verallgemeinern. Ein mittelgroßer Händler im Sportbereich. Für die Antwort auf die Mail macht das keinen Unterschied.

MIRA: Und Screenshots? Die nutze ich viel, seit wir in Folge sieben darüber gesprochen haben.

JAN: Bei Screenshots sieht man oft mehr, als man denkt. Die geöffneten Tabs oben im Browser. Die Mailadresse des angemeldeten Kontos in der Ecke. Ein Benachrichtigungsfenster, das gerade aufgeploppt ist. Deshalb vor dem Hochladen zuschneiden, und zwar großzügig. Nur der Bereich, um den es geht.

MIRA: Ein Bericht aus einem Analysewerkzeug, wo oben der Kontoname steht, zum Beispiel.

JAN: Genau. Der Kontoname ist oft der Firmenname des Kunden. Abschneiden kostet zwei Sekunden.

MIRA: Mir fällt noch ein Punkt ein. Wir reden die ganze Zeit vom Hochladen. Aber inzwischen verbinden viele ihre KI direkt mit Mail, Kalender oder Ablage. Dann lade ich ja gar nichts mehr hoch.

JAN: Richtig, und das ändert die Lage. Bei einer Verbindung zum Postfach sieht die KI im Zweifel alles, was sie für die Aufgabe durchsucht. Auch die Mails, an die du gar nicht gedacht hast. Die Ampel gilt dann für das ganze Postfach, nicht für die einzelne Mail. Darüber reden wir ausführlich in der Folge über Konnektoren. Heute nur so viel: Gib einer Verbindung so wenig Zugriff wie möglich, und überleg vorher, was in dem verbundenen Speicher alles liegt.

MIRA: Und wie sieht das bei dir im Alltag aus? Du machst das ja nicht bei jeder Frage mit voller Checkliste.

JAN: Nein. Bei neunzig Prozent meiner Chats ist die Sache in einer Sekunde klar, weil nichts Heikles drin ist. Ein Konzept, eine Formulierungsfrage, eine Erklärung. Die Ampel braucht man vor allem in drei Momenten: wenn eine Datei von einem Kunden kommt, wenn du etwas aus einem Postfach oder einem System kopierst, und wenn du einen Screenshot machst.

MIRA: Und für die wiederkehrenden Fälle kann man sich das ja auch ins Projekt schreiben. So wie wir das in Folge fünf besprochen haben.

JAN: Gute Idee. Du kannst in die dauerhaften Anweisungen eines Kundenprojekts schreiben: Wenn ich dir Daten gebe, die Namen, Mailadressen oder Anschriften enthalten, weise mich darauf hin, bevor du damit arbeitest. Das ist kein Ersatz für deine eigene Prüfung, denn in dem Moment sind die Daten schon da. Aber es ist ein guter Wecker, wenn mal etwas durchrutscht. Und beim nächsten Mal achtest du wieder genauer darauf.

MIRA: Und eine Zeile über die Absprache mit dem Kunden.

JAN: Ja. Etwa: Mit diesem Kunden ist vereinbart, dass Auswertungen nur mit anonymisierten Daten gemacht werden. Dann weißt du es selbst auch in drei Monaten noch.

MIRA: Lass mich mal zusammenfassen, bevor wir zur Übung kommen. Ich versuche es in Sätzen, die man sich beim Gehen merken kann.

JAN: Bitte.

MIRA: Erstens: Die meisten Analysen brauchen keine Namen. Wer die heiklen Spalten vor dem Hochladen löscht, hat das größte Problem schon gelöst.

JAN: Zweitens: Personendaten von Endkunden gehören nicht in ein privates KI-Konto. Für Kundenprojekte brauchst du einen Geschäftstarif mit Vertrag zur Auftragsverarbeitung, und deine Einstellungen zum Training solltest du selbst einmal geprüft haben.

MIRA: Drittens: Die Ampel. Grün ist öffentlich oder deins. Gelb sind Geschäftszahlen, nur mit passendem Tarif und Einverständnis. Rot bleibt draußen, also Personendaten und Zugangsdaten.

JAN: Viertens: Anonymisieren passiert vor dem Chat, nicht im Chat. Lass dir das Werkzeug dafür bauen, aber mit ausgedachten Beispieldaten.

MIRA: Und fünftens: Sprich mit deinen Kunden darüber. Ein Satz reicht, und danach weißt du, woran du bist.

JAN: Gut zusammengefasst.

MIRA: Kommen wir zur Übung für heute.

JAN: Die Übung dauert zehn bis fünfzehn Minuten und hat drei Schritte. Schritt eins: Öffne die Einstellungen der KI, die du am meisten nutzt. Such die Stelle, an der geregelt ist, ob deine Chats zum Training verwendet werden, und schau, was bei dir eingestellt ist. Und notier dir, ob du ein privates Konto oder einen Geschäftstarif nutzt.

MIRA: Das sind vielleicht drei Minuten. Schritt zwei?

JAN: Schritt zwei: Such dir eine Datei oder eine Mail, die du in den nächsten Tagen ohnehin in die KI geben wolltest. Geh sie einmal durch und gib ihr eine Ampelfarbe. Bei einer Tabelle gehst du Spalte für Spalte durch. Welche Spalten brauchst du für die Aufgabe wirklich? Welche sind rot?

MIRA: Und Schritt drei?

JAN: Schritt drei: Mach aus der roten oder gelben Datei eine Version, die du guten Gewissens hochladen kannst. Spalten löschen, Namen durch Rollen ersetzen, Signatur raus, Screenshot zuschneiden. Und wenn du merkst, dass sich das bei diesem Kunden jede Woche wiederholt, schreib dir den Prompt für ein kleines Anonymisierungsskript in die Prompt-Bibliothek. Mit drei Zeilen ausgedachter Beispieldaten.

MIRA: Und wer mag, schreibt den Hinweissatz für Personendaten gleich in das passende Kundenprojekt.

JAN: Dann wirkt er ab dem nächsten Mal von allein.

MIRA: Damit kommen wir zum Ausblick. In der nächsten Folge, nächsten Mittwoch, vergleichen wir die großen Assistenten. Claude, ChatGPT und Gemini. Was kann welcher besonders gut, und wann nimmst du welchen?

JAN: Und das passt gut zu heute. Denn eine Frage beim Vergleich wird auch sein, welche Tarife es gibt und was die für deine Daten bedeuten. Dazu recherchieren wir vorher den aktuellen Stand, damit wir nichts Veraltetes erzählen.

MIRA: Danke fürs Zuhören und eine gute Woche.

JAN: Bis nächsten Mittwoch beim Klöbels KI-Podcast.
