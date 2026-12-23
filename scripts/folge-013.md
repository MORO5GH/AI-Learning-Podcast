# Klöbels KI-Podcast – Folge 13: Was ist ein KI-Agent? Vom Chat zum Auftrag

MIRA: Guten Morgen und willkommen zur dreizehnten Folge von Klöbels KI-Podcast. Ich bin Mira.

JAN: Und ich bin Jan. Hallo, und schon mal frohe Weihnachten, falls du das hier kurz vor den Feiertagen hörst.

MIRA: Letzte Woche ging es um Spezialwerkzeuge. Perplexity für die Suche mit Quellen, das Notizbuch von Google für die eigenen Unterlagen und DeepL fürs Übersetzen. Heute machen wir einen größeren Schritt. Es geht um KI-Agenten.

JAN: Das Wort hört man gerade überall. Und es wird für sehr unterschiedliche Dinge benutzt. Deshalb klären wir heute erst einmal, was ein Agent eigentlich ist und wo der Unterschied zum normalen Chat liegt.

MIRA: Dann fang ganz einfach an. Was ist ein Agent?

JAN: Ich nehme ein Bild aus dem Büro. Du hast eine Kollegin, die sich mit Tracking super auskennt. Du gehst zu ihr in die Kaffeeküche und fragst: Wie richte ich bei einem Onlineshop das Kauf-Ereignis richtig ein? Sie erklärt es dir. Dann gehst du zurück an deinen Platz und machst es selbst. Das ist der Chat.

MIRA: Und der Agent?

JAN: Beim Agenten sagst du zur Kollegin: Bitte richte das Kauf-Ereignis bei diesem Shop ein, prüf, ob die Daten ankommen, und sag mir Bescheid, wenn es läuft. Dann gehst du. Sie setzt sich hin, schaut sich den Shop an, probiert etwas aus, merkt, dass etwas nicht klappt, sucht den Fehler und meldet sich am Ende mit einem Ergebnis.

MIRA: Also im Chat bekomme ich eine Antwort, beim Agenten ein erledigtes Stück Arbeit.

JAN: Genau das ist der Kern. Im Chat fragst du, und die KI antwortet. Du bist derjenige, der zwischen den Antworten etwas tut. Du kopierst, du öffnest Dateien, du probierst aus und kommst mit dem Ergebnis zurück. Beim Agenten gibst du einen Auftrag, und die KI macht diese Schritte selbst.

MIRA: Klingt erst mal nach einem kleinen Unterschied.

JAN: Ist es aber nicht. Denk mal an deine letzte längere Sitzung mit Claude. Wie oft hast du etwas aus dem Chat kopiert, woanders eingefügt, das Ergebnis angeschaut und dann zurückgeschrieben: Das hat nicht geklappt, hier ist die Fehlermeldung?

MIRA: Ehrlich gesagt ständig. Gerade wenn es um eine Formel in einer Tabelle geht.

JAN: Siehst du. In dem Moment bist du der Bote zwischen der KI und der echten Welt. Ein Agent braucht diesen Boten nicht mehr, zumindest nicht für jeden einzelnen Schritt.

MIRA: Wie funktioniert das technisch? Das Sprachmodell ist doch dasselbe.

JAN: Richtig. Das Modell, mit dem du chattest, ist meist auch das Modell, das als Agent arbeitet. Der Unterschied liegt in zwei Dingen, die dazukommen. Erstens Werkzeuge. Zweitens eine Schleife.

MIRA: Fang mit den Werkzeugen an.

JAN: Ein Sprachmodell kann von sich aus nur Text erzeugen. Mehr nicht. Werkzeuge sind Fähigkeiten, die man ihm von außen gibt. Im Netz suchen. Eine Datei lesen oder schreiben. Ein kleines Programm ausführen. Oder über eine Verbindung auf dein Postfach, deinen Kalender oder eine Tabelle zugreifen.

MIRA: Und wie benutzt das Modell so ein Werkzeug, wenn es doch nur Text schreibt?

JAN: Gute Frage. Es schreibt eine Art Bestellung. Sinngemäß: Ich möchte jetzt das Werkzeug Websuche benutzen, mit diesem Suchbegriff. Das Programm drumherum führt die Suche aus und legt das Ergebnis zurück vor das Modell. Erinnerst du dich an den Schreibtisch aus der ersten Folge?

MIRA: Die KI sieht nur, was auf ihrem Schreibtisch liegt.

JAN: Genau. Mit Werkzeugen kann die KI sich selbst Dinge auf den Schreibtisch holen. Sie muss nicht warten, bis du ihr das richtige Dokument hinlegst. Sie geht los und holt es.

MIRA: Okay, das ist ein schönes Bild. Und die Schleife?

JAN: Die Schleife ist der eigentliche Unterschied. Im Chat gibt es eine Runde. Du schreibst, die KI antwortet, fertig. Ein Agent arbeitet in vielen Runden hintereinander, ohne dass du dazwischen etwas schreibst. Er überlegt, was als Nächstes zu tun ist. Er benutzt ein Werkzeug. Er schaut sich das Ergebnis an. Und dann entscheidet er, wie es weitergeht.

MIRA: Überlegen, handeln, nachschauen. Und wieder von vorn.

JAN: So kann man es sich merken. Und das läuft so lange, bis der Agent meint, das Ziel ist erreicht, oder bis er an einer Stelle nicht weiterkommt und dich fragt.

MIRA: Mach das mal an einem Beispiel aus meinem Alltag fest.

JAN: Nehmen wir einen Produktdaten-Feed. Du hast den Verdacht, dass bei einem Shop viele Artikel falsche Preise oder fehlende Bilder haben. Im Chat sieht das so aus: Du lädst den Feed herunter, öffnest ihn, kopierst einen Ausschnitt in den Chat und fragst: Siehst du hier Probleme? Die KI sagt dir, was ihr in diesem Ausschnitt auffällt.

MIRA: Und den Rest der Datei hat sie nie gesehen.

JAN: Richtig. Beim Agenten schreibst du stattdessen einen Auftrag. Zum Beispiel: Hier ist die Feed-Datei. Prüfe alle Artikel auf fehlende Bilder, auf Preise von null und auf Titel, die länger als hundertfünfzig Zeichen sind. Erstelle mir eine Liste der betroffenen Artikel und eine kurze Zusammenfassung, wie viele es pro Fehlerart sind.

MIRA: Und was macht der Agent dann?

JAN: Er schaut sich zuerst an, wie die Datei aufgebaut ist. Welche Spalten gibt es, wie heißen sie. Dann schreibt er sich oft ein kleines Programm, das die Prüfung über alle Zeilen laufen lässt. Das führt er aus. Vielleicht gibt es einen Fehler, weil eine Spalte anders heißt als gedacht. Dann korrigiert er das und lässt es noch mal laufen. Am Ende hast du eine Datei mit den betroffenen Artikeln und drei Sätze Zusammenfassung.

MIRA: Und ich habe in der Zeit etwas anderes gemacht.

JAN: Das ist der Punkt. Du hast die Arbeit beschrieben, nicht die einzelnen Handgriffe.

MIRA: Jetzt mal ehrlich. Ist das nicht einfach ein schickes neues Wort für etwas, das die Assistenten schon länger können?

JAN: Teilweise, ja. Die Grenze ist fließend. Wenn Claude im Chat eine Websuche macht und dann antwortet, ist das schon ein kleiner Schritt in Richtung Agent. Es hat ein Werkzeug benutzt und das Ergebnis verarbeitet. Je mehr Schritte die KI selbstständig hintereinander macht, desto eher spricht man von einem Agenten.

MIRA: Also eher eine Skala als ein Schalter.

JAN: Genau so würde ich es sehen. Ganz links steht die reine Antwort aus dem Gedächtnis des Modells. Dann kommt die Antwort mit einer schnellen Websuche. Dann eine ausführliche Recherche, bei der die KI viele Seiten liest und einen Bericht schreibt. Das hatten wir in Folge acht. Und ganz rechts steht ein Agent, der eine halbe Stunde lang Dateien bearbeitet, Programme ausführt, in verschiedenen Diensten nachschaut und am Ende ein fertiges Ergebnis abliefert.

MIRA: Woran merke ich denn, dass gerade ein Agent arbeitet und nicht der normale Chat?

JAN: An drei Dingen. Erstens dauert es länger. Nicht Sekunden, sondern Minuten, manchmal deutlich mehr. Zweitens siehst du Zwischenschritte. Meist zeigt die Oberfläche an, welches Werkzeug gerade benutzt wird. Datei gelesen, Suche ausgeführt, Programm gestartet. Und drittens wirst du manchmal gefragt, ob der Agent etwas Bestimmtes tun darf.

MIRA: Die Freigaben.

JAN: Genau. Gute Agenten fragen vor Schritten, die man nicht rückgängig machen kann. Eine Mail verschicken zum Beispiel, oder eine Datei löschen. Dazu kommen wir in späteren Folgen noch genauer.

MIRA: Wo begegnen mir Agenten denn heute schon, ohne dass ich es so nenne?

JAN: Bei dir an mehreren Stellen. Wenn du Claude eine Tabelle gibst und es rechnet sie mit einem kleinen Programm durch, dann ist das Agentenarbeit im Kleinen. Wenn du eine geplante Aufgabe hast, die jeden Morgen etwas für dich zusammenstellt, läuft im Hintergrund ein Agent. Und ein schönes Beispiel ist dieser Podcast hier.

MIRA: Stimmt. Den schreibt und vertont ein Agent.

JAN: Jede Woche bekommt er denselben Auftrag. Lies den Lehrplan, nimm das nächste Thema, schreib das Skript nach den Regeln im Briefing, prüf die Länge, lass es vertonen und stell die Folge in den Feed. Das sind viele Schritte mit verschiedenen Werkzeugen. Und niemand sitzt daneben und kopiert etwas von einem Fenster ins nächste.

MIRA: Und wenn etwas schiefgeht?

JAN: Dann soll er Bescheid sagen. Das steht ausdrücklich im Auftrag. Genau solche Regeln machen einen guten Agentenauftrag aus. Wie man die formuliert, ist das Thema der nächsten Folge.

MIRA: Jetzt klingt das alles sehr verlockend. Wo ist der Haken?

JAN: Es gibt mehrere. Der wichtigste: Fehler pflanzen sich fort. Im Chat schaust du nach jeder Antwort drauf. Wenn etwas komisch ist, merkst du es sofort. Ein Agent macht vielleicht zwanzig Schritte hintereinander. Wenn er im dritten Schritt etwas falsch versteht, baut er die nächsten siebzehn Schritte auf diesem Fehler auf.

MIRA: Gib mir ein Beispiel.

JAN: Du sagst: Analysiere, warum der Umsatz im November gesunken ist. Der Agent findet in der Exportdatei eine Spalte, die er für den Umsatz hält. In Wahrheit ist es der Umsatz ohne Retouren, oder eine Spalte mit Netto statt Brutto. Alles, was danach kommt, ist sauber gerechnet, sieht überzeugend aus und beruht trotzdem auf der falschen Spalte.

MIRA: Und weil der Bericht so ordentlich aussieht, glaube ich ihn.

JAN: Das ist die Gefahr. Deshalb gilt, was wir in Folge neun über Halluzinationen gesagt haben, beim Agenten erst recht. Das Ergebnis prüfst du. Und am besten lässt du dir sagen, welche Annahmen der Agent unterwegs getroffen hat.

MIRA: Also zum Beispiel ans Ende des Auftrags schreiben: Nenne mir alle Annahmen, die du getroffen hast, und welche Spalten du verwendet hast.

JAN: Genau so. Das kostet dich einen Satz und spart dir unter Umständen eine peinliche Präsentation.

MIRA: Was gibt es noch für Haken?

JAN: Der zweite ist, dass ein Agent falsch abbiegen kann. Du gibst ein Ziel vor, und er findet einen Weg dorthin, den du nicht gemeint hast. Wenn du sagst: Sorg dafür, dass in der Liste keine Artikel ohne Bild mehr stehen, dann kann er die Bilder ergänzen. Er kann die Artikel aber auch einfach aus der Liste löschen. Ziel erreicht, nur eben nicht so, wie du es wolltest.

MIRA: Das erinnert mich an Praktikanten, die eine Aufgabe sehr wörtlich nehmen.

JAN: Der Vergleich passt gut. Ein Agent ist fleißig und schnell, aber er kennt deine unausgesprochenen Erwartungen nicht. Was du nicht sagst, weiß er nicht.

MIRA: Und der dritte Haken?

JAN: Zeit und Aufmerksamkeit. Ein Agent ist für eine kleine Frage zu schwerfällig. Wenn du wissen willst, wie man auf Englisch höflich eine Frist verlängert, brauchst du keinen Agenten. Da ist der normale Chat schneller. Und manche Agenten verbrauchen bei langen Aufträgen auch deutlich mehr von deinem Nutzungskontingent als ein kurzer Chat.

MIRA: Wann lohnt sich ein Agent also? Gib mir eine Faustregel.

JAN: Frag dich: Will ich eine Antwort oder ein Ergebnis? Wenn du eine Erklärung, eine Formulierung oder eine Idee willst, nimm den Chat. Wenn am Ende eine Datei, eine erledigte Aufgabe oder ein geprüfter Bericht stehen soll, und der Weg dahin aus mehreren Schritten besteht, dann ist das ein Fall für einen Agenten.

MIRA: Und eine zweite Frage könnte sein: Wie oft würde ich im Chat kopieren und einfügen?

JAN: Sehr gute Ergänzung. Wenn du merkst, dass du dauernd zwischen Fenstern hin und her springst, ist das ein Zeichen. Dann machst du gerade die Arbeit, die ein Agent machen könnte.

MIRA: Ich habe noch eine Frage, die bestimmt viele haben. Muss ich für Agenten etwas Besonderes installieren oder programmieren?

JAN: Für den Einstieg nicht. Die großen Assistenten haben heute Agentenfähigkeiten eingebaut. Bei Claude, ChatGPT und Gemini gibt es Wege, die KI längere Aufgaben mit Werkzeugen erledigen zu lassen. Wie das genau heißt und wo man es einschaltet, ändert sich ständig, deshalb nenne ich hier keine Menüs. Wichtiger ist die Haltung. Du hörst auf, Fragen zu stellen, und fängst an, Aufträge zu geben.

MIRA: Was ändert sich denn an meinem Prompt, wenn ich einen Auftrag gebe statt einer Frage?

JAN: Eine ganze Menge. Eine Frage ist oft ein Satz. Ein Auftrag braucht mehr. Ich mache es mal kurz, weil wir das nächste Woche ausführlich machen. Ein Auftrag sagt, was am Ende herauskommen soll. Er sagt, womit gearbeitet werden darf. Und er sagt, wo der Agent stoppen und dich fragen soll.

MIRA: Also Ziel, Material, Grenzen.

JAN: Ja. Für den Feed von eben hieße das: Das Ziel ist eine Liste fehlerhafter Artikel als Tabelle. Das Material ist die Feed-Datei, und nur die. Die Grenze ist: Verändere die Originaldatei nicht, sondern schreib das Ergebnis in eine neue Datei.

MIRA: Das ist ja fast wie eine Übergabe an einen Kollegen, der morgen deine Vertretung macht.

JAN: Genau so solltest du es denken. Stell dir vor, du schreibst die Aufgabe für jemanden auf, der klug ist, aber zum ersten Mal in deinem Projekt arbeitet und dich nicht anrufen kann. Was müsste auf dem Zettel stehen? Das gehört in den Auftrag.

MIRA: Ein privates Beispiel noch, bevor wir zusammenfassen. Wie sähe so ein Auftrag bei der Urlaubsplanung aus?

JAN: Im Chat würdest du fragen: Was kann man im Frühjahr in Portugal mit einem großen Wohnmobil machen? Du bekommst eine allgemeine Antwort. Als Auftrag sagst du: Such mir fünf Stellplätze an der Algarve, auf denen Fahrzeuge über sieben Meter erlaubt sind und Hunde willkommen sind. Prüfe für jeden Platz die Angaben auf mindestens einer aktuellen Seite. Gib mir eine Liste mit Ort, Besonderheiten und Link. Wenn du zu einem Platz nichts Aktuelles findest, schreib das dazu, statt zu raten.

MIRA: Und der letzte Satz ist der wichtigste.

JAN: Für mich ja. Er gibt dem Agenten die Erlaubnis zu sagen: Weiß ich nicht. Das senkt die Gefahr, dass er Lücken mit Erfundenem füllt.

MIRA: Okay. Dann fasse ich die Merksätze zusammen. Nummer eins: Im Chat bekommst du eine Antwort, vom Agenten ein Ergebnis.

JAN: Nummer zwei: Ein Agent ist dasselbe Modell, plus Werkzeuge, plus eine Schleife. Überlegen, handeln, nachschauen.

MIRA: Nummer drei: Je mehr Schritte allein laufen, desto wichtiger ist die Prüfung am Ende. Lass dir die Annahmen nennen.

JAN: Nummer vier: Ein Agent nimmt dich beim Wort. Was du nicht sagst, weiß er nicht.

MIRA: Und Nummer fünf: Wenn du ständig zwischen Fenstern kopierst, gib einen Auftrag statt einer Frage.

JAN: Gut. Dann die Übung für heute. Sie dauert etwa fünfzehn Minuten.

MIRA: Was mache ich?

JAN: Nimm eine kleine Rechercheaufgabe mit mehreren Schritten, die dich gerade wirklich interessiert. Zwischen den Jahren bietet sich etwas Privates an. Zum Beispiel drei Ausflugsziele in deiner Gegend, die an Neujahr geöffnet haben und für Hunde geeignet sind.

MIRA: Und die schreibe ich als Auftrag, nicht als Frage.

JAN: Genau. Schreib drei Dinge hinein. Was am Ende herauskommen soll, zum Beispiel eine kurze Liste mit Öffnungszeiten und Link. Woher die Angaben kommen sollen, nämlich von aktuellen Seiten im Netz. Und was der Assistent tun soll, wenn er etwas nicht findet. Dann gib den Auftrag an Claude mit eingeschalteter Websuche.

MIRA: Und während er arbeitet?

JAN: Schau zu. Achte auf die Zwischenschritte. Welche Suchen macht er? Welche Seiten öffnet er? Biegt er irgendwo ab, wo du nicht hinwolltest? Am Ende öffnest du einen der Links selbst und prüfst eine Angabe.

MIRA: Und zum Abschluss notierst du dir einen Satz: Was hätte im Auftrag stehen müssen, damit das Ergebnis noch besser geworden wäre?

JAN: Genau dieser Satz ist die Brücke zur nächsten Folge.

MIRA: Damit sind wir beim Ausblick. Heute ging es darum, was ein Agent ist. Nächsten Mittwoch, das ist schon der dreißigste Dezember, geht es darum, wie man ihn gut beauftragt. Ziel, Grenzen, Zwischenstände und Kontrolle.

JAN: Also wie man einen Auftrag schreibt, nach dem man den Agenten wirklich allein lassen kann. Und wie man merkt, wann man doch eingreifen sollte.

MIRA: Bring deinen Satz aus der Übung mit, dann kannst du direkt vergleichen. Schöne Feiertage und danke fürs Zuhören.

JAN: Bis nächsten Mittwoch beim Klöbels KI-Podcast.
