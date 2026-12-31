# Klöbels KI-News – Ausgabe 16 vom 31.12.2026

LENA: Hundertdreiundfünfzig Systemabfragen. So viele hat ein versteckter Baustein in der Claude-App für den Desktop auf manchen Rechnern abgesetzt. Ohne dass die Nutzer davon wussten.

TOM: Anthropic nennt es einen Test gegen Betrug. Viele Nutzer nennen es Spähsoftware. Und der Test ist inzwischen abgeschaltet.

LENA: Außerdem: Bei Google wurde über Weihnachten Code von zwei Gemini-Modellen gestohlen. SpaceX soll Claude heimlich zum Training von Grok genutzt haben. Und ChatGPT zeigt iPhone-Apps jetzt direkt im Browser.

TOM: Das ist Klöbels KI-News vom Donnerstag, einunddreißigster Dezember.

LENA: Die letzte Ausgabe des Jahres. Zwischen den Feiertagen gab es wieder keine großen Modellstarts. Dafür viel zum Thema Vertrauen und Sicherheit. Tom, fangen wir mit Claude an. Was ist da genau passiert?

TOM: Anthropic hat vom fünfzehnten bis zum siebenundzwanzigsten Dezember einen Test in der Desktop-App von Claude laufen lassen. Betroffen waren weniger als zehn Prozent der Konten mit den Tarifen Free, Pro, Max und Ultra. Team, Enterprise und die API waren laut Anthropic nicht betroffen, Claude Code im Terminal auch nicht. Ein Sicherheitsforscher hat den Baustein im Programmcode gefunden. Intern heißt er Umber Finch. Laut seiner Analyse hat er hundertdreiundfünfzig Abfragen gemacht und einen Bericht mit hundertsechsunddreißig Feldern erzeugt. Berichtet haben unter anderem Neowin und Let's Data Science, beide am achtundzwanzigsten Dezember.

LENA: Was wurde da gesammelt?

TOM: Laut dem Hilfeartikel, den Anthropic veröffentlicht hat, ging es um Gerätedaten. Verschlüsselte Kennungen des Rechners, also Maschinennummer und Seriennummer. Dazu Prozessor, Arbeitsspeicher, Grafikkarte und Festplatte. Betriebssystem, ob die Festplatte verschlüsselt ist und welcher Virenschutz läuft. Die Art der Verbindung, auch ob ein VPN aktiv ist. Zeitzone, Sprache und Land. Und ob der Rechner von einem Arbeitgeber oder einer Schule verwaltet wird. Anthropic betont: Chats, Dokumente und Eingaben wurden nicht gelesen.

LENA: Und warum das Ganze?

TOM: Anthropic sagt, es habe einen starken Anstieg von massenhaft angelegten Konten gegeben. Die würden weiterverkauft, an gesperrte Nutzer oder an Leute in Regionen, in denen Claude nicht angeboten wird. Addy Osmani von Anthropic hat auf X geschrieben, der Test sollte helfen, solche Kontenfarmen und Wiederverkäufer zu erwischen. Er hat sich später entschuldigt und mehr Transparenz versprochen. Anthropic räumt selbst ein, dass der Code breiter angelegt war, als der Test es erfordert hätte. Ähnlicher Code steckte auch in den Apps für iPhone und Android, auch der ist abgeschaltet.

LENA: Andre nutzt die Desktop-App jeden Tag. Und was heißt das für die Praxis?

TOM: Erstens: Prüf deine Version. Laut Let's Data Science entfernt die aktuelle Version im stabilen Kanal den inaktiven Code, ihre Nummer beginnt mit zwanzig Punkt drei eins fünf fünf. Wenn du eine ältere Version hast, aktualisieren. Zweitens: Laut Anthropic werden die gesammelten Daten gelöscht. Ein Datum, bis wann, gibt es nicht. Drittens, und das ist der wichtigere Punkt: Die Claude-App läuft auf deinem Rechner mit weitreichenden Rechten. Sie liest Dateien, steuert den Browser, verbindet sich mit deinen Werkzeugen. Wenn du Kunden erklärst, welche Software auf deinen Arbeitsrechnern Daten sammelt, gehört Claude jetzt auf diese Liste. Ein Satz in deiner Datenschutzdokumentation reicht. Und wenn ein Kunde fragt, kannst du sagen: Der Test lief bei Privat- und Einzeltarifen, und er ist beendet.

LENA: Gizmodo schreibt übrigens, Anthropic beende das Jahr in einem Albtraum für die Öffentlichkeitsarbeit.

TOM: Ja, und der Artikel erinnert daran, dass es schon im Juli einen ähnlichen Fall mit verdeckter Erfassung gab. Das ist kein Grund, Claude wegzulegen. Aber ein Grund, bei Updates genauer hinzuschauen, was sich ändert.

LENA: Dann zu Google. Da geht es um einen echten Einbruch.

TOM: Richtig. Alphabet hat am neunundzwanzigsten Dezember eine Pflichtmitteilung bei der amerikanischen Börsenaufsicht eingereicht. Darin steht: Am vierundzwanzigsten und fünfundzwanzigsten Dezember ist ein Angreifer in eine abgeschottete Testumgebung in der Cloud eingedrungen, in der Gemini-Modelle liefen. Er hat eine Schwachstelle rund um die Zugangsdaten eines Mitarbeiters ausgenutzt. Dabei hat er Kopien von Code aus zwei Modellen erbeutet, Gemini vier Hydrogen und Gemini vier Carbon. Beide sind laut Google allgemein verfügbar.

LENA: Sind Nutzerdaten betroffen?

TOM: Laut Google nicht. Wörtlich steht in der Mitteilung, es gebe keine Anzeichen für Manipulation der Modelle, für Beteiligung von Innentätern oder für Zugriff auf Kunden-, Nutzer- oder Trainingsdaten. Die Sicherheitsteams haben den Zugang gesperrt. Google arbeitet mit den Strafverfolgungsbehörden zusammen. Was offen bleibt: Wie viel Code genau, welche Versionen, und ob auch die Gewichte der Modelle dabei waren, also das eigentliche Herzstück. Dazu sagt Google nichts. Auffällig ist, dass Alphabet den Vorfall als wesentlich eingestuft hat. Warum, hat das Unternehmen nicht erklärt.

LENA: Und was heißt das für die Praxis?

TOM: Für deine tägliche Arbeit mit Gemini musst du nichts ändern. Laut Notebookcheck fordert Google die Nutzer zu keiner Maßnahme auf. Interessant ist der Einfallsweg. Das war kein ausgefeilter Angriff auf ein KI-Modell, sondern ein Zugang über die Anmeldedaten eines Mitarbeiters. Das ist genau die Ebene, die du selbst steuern kannst. Wenn du für Kunden Zugänge zu Google Cloud, Merchant Center oder Analytics verwaltest: Zwei-Faktor-Anmeldung überall, alte Zugänge von Agenturen und Freelancern entfernen, und Testumgebungen genauso schützen wie die echten Systeme. Gerade Testumgebungen werden oft lockerer behandelt.

LENA: Jetzt die Geschichte mit SpaceX. Die klingt fast nach Krimi.

TOM: Die New York Times hat am dreißigsten Dezember berichtet, Reuters hat es aufgegriffen. Demnach haben Ingenieure bei SpaceX die Modelle von Anthropic heimlich genutzt, um den Chatbot Grok zu trainieren. Das Verfahren heißt Destillation. Man lässt ein starkes Modell viele Antworten erzeugen und trainiert damit ein anderes. Die Nutzungsbedingungen von Anthropic und den meisten anderen Anbietern verbieten das.

LENA: Und wie ist das aufgeflogen?

TOM: Laut Bericht hat Anthropic sich im vergangenen Monat beschwert. Danach wurde der Zugang für Beschäftigte von SpaceX und Tesla sofort abgeschaltet. Projekte mit Hunderten Beteiligten wurden gestoppt. Ein Vorhaben sollte eine Million Beispiele für Programmcode von Claude sammeln, es endete bei hunderttausend. Tesla hat den Zugang laut Bericht nach einigen Tagen zurückbekommen, die Leute, die am Training von Grok gearbeitet haben, aber nicht. Anthropic und SpaceX haben auf Anfragen von Reuters zunächst nicht geantwortet. Laut Gizmodo hat Elon Musk die New York Times danach heftig beschimpft.

LENA: Das ist ein Streit zwischen Konzernen. Was hat Andre damit zu tun?

TOM: Direkt nichts. Für normale Nutzer von Claude ändert sich laut keiner Quelle etwas. Aber zwei Dinge sind lehrreich. Erstens zeigt der Fall, dass die Anbieter sehr genau sehen, wie ihre Modelle genutzt werden, auch in großen Mengen über die API. Wenn du Automatisierungen baust, die Tausende Anfragen schicken, bleib im Rahmen der Nutzungsbedingungen. Zweitens gibt es einen Zusammenhang mit dem ersten Thema. Anthropic geht gerade deutlich härter gegen Missbrauch vor, bei Kontenfarmen genauso wie bei Konzernen. Das erklärt einiges, auch wenn es den Gerätetest nicht entschuldigt.

LENA: Und Grok selbst?

TOM: Grok vier Punkt acht ist laut Musk seit dem achtundzwanzigsten Dezember im Test, aber nur bei SpaceX, Tesla und ausgewählten Partnern. Öffentlich verfügbar ist weiterhin Grok vier Punkt sieben. Einen Starttermin hat xAI nicht genannt.

LENA: Dann etwas Handfesteres. OpenAI hat Codex erweitert.

TOM: Ja, am achtundzwanzigsten Dezember, berichtet 9to5Mac. In Codex Cloud, also dem Programmierassistenten in ChatGPT, gibt es jetzt eine Live-Vorschau für iPhone- und iPad-Apps. Du beschreibst im Chat eine Änderung, Codex schreibt den Code, und daneben siehst du die App im Browser, wie sie auf dem iPhone aussehen würde. Verfügbar für ChatGPT Plus, Pro und Business, wenn Codex Cloud freigeschaltet ist.

LENA: Gibt es Haken?

TOM: Ein paar. Die Vorschau unterstützt nur einen Teil von SwiftUI, also Apples Baukasten für Oberflächen. Über den Vorschau-Link wird nichts auf dem iPhone installiert. Wer eine echte App bauen, signieren und installieren will, braucht weiterhin einen Mac mit Xcode.

LENA: Andre baut keine iPhone-Apps. Und was heißt das für die Praxis?

TOM: Für dich ist das ein Werkzeug für schnelle Entwürfe. Stell dir vor, ein Kunde will eine kleine App für den Außendienst oder eine Übersicht für Bestellungen. Statt Skizzen zu malen, beschreibst du die Idee und zeigst nach zehn Minuten einen klickbaren Entwurf. Das ersetzt keine Entwicklung, aber es macht Gespräche konkreter. Wenn du ChatGPT Plus hast, probier es mit einem einfachen Beispiel aus, bevor du es einem Kunden zeigst.

LENA: Ein Thema noch, das erst jetzt richtig hochkocht, obwohl es schon älter ist.

TOM: Genau, das gehört nicht zum Berichtszeitraum, sorgt aber gerade für Ärger. Mit dem Start von Claude Opus fünf Punkt sechs am einundzwanzigsten Dezember hat Anthropic die Datenaufbewahrung geändert. Anfragen an Opus fünf Punkt sechs und die Antworten werden dreißig Tage gespeichert. Das gilt auch für Firmenkunden, die bisher vereinbart hatten, dass gar nichts gespeichert wird. Anthropic begründet das mit Sicherheit. Manche Angriffe würden erst sichtbar, wenn man viele Anfragen über längere Zeit zusammen betrachtet. Laut The Decoder und The Information sind Geschäftskunden darüber verärgert.

LENA: Betrifft das Andre?

TOM: Laut Hilfeartikel von Anthropic nicht die Tarife Free, Pro, Max und Ultra, und auch nicht die normalen Chats in Team und Enterprise. Betroffen sind Organisationen mit dieser Null-Speicherung, vor allem über die API und über Cloud-Anbieter wie Amazon, Google und Microsoft. Für alle anderen Modelle bleibt alles wie bisher. Wer die Null-Speicherung braucht, kann weiter Opus fünf Punkt fünf nutzen. Wenn du für einen Kunden eine Anwendung über die API gebaut hast und dem Kunden zugesichert hast, dass nichts gespeichert wird, prüf, welches Modell sie nutzt. Ein stiller Wechsel auf das neueste Modell kann diese Zusage brechen.

LENA: Gibt es Termine, auf die man achten sollte?

TOM: Einen. Laut CNBC hat der zuständige Ausschuss im amerikanischen Repräsentantenhaus für den neunten Februar eine Anhörung zur KI-Sicherheit angesetzt. Eingeladen sind die Chefs von OpenAI, Anthropic, Google, xAI und Meta. Ob alle kommen, ist offen. Und bei Grok vier Punkt acht lohnt ein Blick in den nächsten Tagen, ob der öffentliche Start kommt.

LENA: Dann bleibt mir nur noch, dir einen guten Rutsch zu wünschen. Und vielleicht nach den Feiertagen kurz die Version deiner Claude-App zu prüfen.

TOM: Und die alten Zugänge in den Kundenkonten aufzuräumen. Ein guter Vorsatz für Januar.

LENA: Das waren Klöbels KI-News. Bis Montag.
