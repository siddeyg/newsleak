# NEW/S/LEAK: Intelligente Werkzeuge für den investigativen Datenjournalismus

## Einleitung

In einer Zeit, in der Datenlecks und umfangreiche Dokumentensammlungen zunehmend zur Grundlage investigativer Berichterstattung werden, stehen Journalisten vor der Herausforderung, aus Hunderttausenden oder gar Millionen von Dokumenten relevante Informationen zu extrahieren. Die Panama Papers, die Veröffentlichungen von WikiLeaks oder das Afghan War Diary sind prominente Beispiele für Datensammlungen, deren Analyse traditionelle journalistische Methoden an ihre Grenzen bringt. Hier setzt NEW/S/LEAK an – eine Open-Source-Software, die speziell für investigative Journalisten und Ermittler entwickelt wurde, um große Dokumentenbestände effizient zu durchsuchen, zu analysieren und zu visualisieren.

NEW/S/LEAK (gesprochen "News Leak") ist das Ergebnis einer dreijährigen Forschungskooperation zwischen der Universität Hamburg (Fachbereich Sprachtechnologie), der Technischen Universität Darmstadt (Fachbereich Informationsvisualisierung) und dem Nachrichtenmagazin Der Spiegel. Das Projekt wurde von 2016 bis 2018 von der Volkswagen-Stiftung im Rahmen der Initiative "Wissenschaft und Datenjournalismus" gefördert und steht seit 2016 als freie Software unter der GNU Affero General Public License v3 zur Verfügung.

## Die Vision: Daten sichtbar machen

Das Hauptziel von NEW/S/LEAK ist es, investigativen Journalisten ein mächtiges Werkzeug an die Hand zu geben, mit dem sie in kürzester Zeit einen Überblick über umfangreiche Dokumentensammlungen gewinnen können. Die Software ermöglicht es, automatisch Personen, Organisationen und Orte aus Texten zu extrahieren und deren Beziehungen zueinander zu visualisieren. Diese Fähigkeit ist besonders wertvoll, wenn es darum geht, verborgene Netzwerke aufzudecken oder Zusammenhänge zwischen scheinbar unverbundenen Akteuren zu erkennen.

Ein konkretes Anwendungsbeispiel verdeutlicht den Nutzen: Bei der Analyse der Panama Papers mussten Journalisten Millionen von Dokumenten über Briefkastenfirmen und deren Eigentümer durchsuchen. Mit NEW/S/LEAK können solche Datenbestände automatisch nach relevanten Entitäten durchsucht werden. Die Software identifiziert nicht nur die Namen von Personen und Unternehmen, sondern berechnet auch, wie häufig diese gemeinsam in Dokumenten auftauchen – ein starker Indikator für potenzielle Verbindungen. Diese Informationen werden dann in interaktiven Netzwerkgraphen visualisiert, die es Journalisten ermöglichen, Muster und Anomalien schnell zu erkennen.

## Technische Architektur und Innovation

NEW/S/LEAK basiert auf einer modernen, mehrschichtigen Softwarearchitektur, die bewährte Technologien aus dem Bereich der Sprachtechnologie und Informationsvisualisierung kombiniert. Das Backend der Anwendung wurde in Scala entwickelt und nutzt das Play Framework – eine Wahl, die robuste Nebenläufigkeit und hohe Performance ermöglicht. Für die Datenverwaltung setzt NEW/S/LEAK auf eine Dual-Datenbank-Strategie: PostgreSQL speichert strukturierte Daten wie Entitäten und deren Beziehungen, während Elasticsearch die Volltextsuche und Aggregationen übernimmt. Diese Kombination ermöglicht sowohl komplexe relationale Abfragen als auch blitzschnelle Textsuchen in Millionen von Dokumenten.

Das Herzstück der Textanalyse bildet eine Apache UIMA-basierte Verarbeitungspipeline. UIMA (Unstructured Information Management Architecture) ist ein Framework, das ursprünglich von IBM entwickelt wurde und heute als Apache-Projekt weitergeführt wird. Es ermöglicht die Verkettung verschiedener Analyse-Komponenten zu einer effizienten Verarbeitungskette. In NEW/S/LEAK durchläuft jedes Dokument mehrere Verarbeitungsschritte:

Zunächst wird die Sprache des Dokuments automatisch erkannt – eine wichtige Grundlage für die nachfolgenden sprachspezifischen Analysen. Das System unterstützt mehrere Sprachen, wobei Deutsch und Englisch die Hauptfokussprachen darstellen. Anschließend wird der Text in Sätze segmentiert, eine Aufgabe, die komplexer ist, als es zunächst scheint, da Abkürzungen, Titel und andere Sonderfälle korrekt behandelt werden müssen.

Der nächste Schritt ist die Named Entity Recognition (NER), also die Erkennung und Klassifizierung von benannten Entitäten. NEW/S/LEAK nutzt hierfür einen externen Microservice, der auf der Polyglot-NLP-Bibliothek basiert. Dieser Service identifiziert Personennamen, Organisationen, Orte und sonstige relevante Entitäten im Text. Um die Genauigkeit zu erhöhen, implementiert das System verschiedene Heuristiken, die offensichtliche Fehlerkennung herausfiltern, beispielsweise einzelne Buchstaben oder reine Satzzeichenfolgen.

Besonders innovativ ist die Integration von HeidelTime, einem System zur Erkennung und Normalisierung zeitlicher Ausdrücke. HeidelTime kann nicht nur absolute Zeitangaben wie "15. Januar 2020" verstehen, sondern auch relative Ausdrücke wie "vor drei Tagen" oder "nächsten Monat" in normalisierte Zeitstempel umwandeln. Diese Fähigkeit ermöglicht es NEW/S/LEAK, zeitliche Muster in Dokumentensammlungen zu erkennen und Ereignisse auf einer Zeitachse zu visualisieren.

Zusätzlich zur automatischen Entitätserkennung extrahiert NEW/S/LEAK auch Schlüsselbegriffe aus den Dokumenten. Diese Keywords werden nicht nur aufgelistet, sondern es werden auch deren Beziehungen zueinander analysiert. Wenn zwei Begriffe häufig gemeinsam in Dokumenten auftauchen, deutet dies auf eine thematische Verbindung hin, die für Journalisten aufschlussreich sein kann.

## Benutzeroberfläche und Interaktionsmöglichkeiten

Die Benutzeroberfläche von NEW/S/LEAK wurde mit dem Ziel entwickelt, komplexe Daten intuitiv zugänglich zu machen. Sie basiert auf AngularJS und nutzt verschiedene Visualisierungsbibliotheken, um unterschiedliche Perspektiven auf die Daten zu bieten.

Das zentrale Element der Oberfläche ist die Netzwerkvisualisierung. Mit der JavaScript-Bibliothek vis.js werden Entitäten als Knoten und ihre Beziehungen als Kanten in einem interaktiven Graphen dargestellt. Die Größe der Knoten korreliert mit der Häufigkeit, mit der eine Entität in der Dokumentensammlung vorkommt – prominent erwähnte Personen oder Organisationen erscheinen daher größer. Die Dicke der Verbindungslinien zwischen Knoten repräsentiert die Stärke der Beziehung, gemessen an der Häufigkeit des gemeinsamen Auftretens in Dokumenten. Benutzer können Knoten anklicken, um weitere Informationen zu erhalten, oder das Netzwerk durch Hinzufügen von Nachbarknoten erweitern – eine Funktion, die besonders hilfreich ist, um von einem bekannten Akteur ausgehend ein größeres Netzwerk zu erkunden.

Die Farbcodierung der Knoten hilft bei der schnellen Orientierung: Personen werden typischerweise in einer Farbe dargestellt, Organisationen in einer anderen, Orte in einer dritten. Diese visuelle Unterscheidung ermöglicht es, auf einen Blick zu erkennen, welche Art von Akteuren in einem Netzwerk dominiert.

Neben der Netzwerkansicht bietet NEW/S/LEAK auch eine Zeitleistenvisualisierung, die mit Highcharts realisiert wurde. Diese Zeitachse zeigt, wann Dokumente erstellt wurden oder – noch interessanter – welche Zeiträume in den Dokumenten selbst erwähnt werden. Ein Journalist, der beispielsweise den zeitlichen Verlauf einer politischen Affäre rekonstruieren möchte, kann so schnell Phasen erhöhter Aktivität identifizieren. Die Zeitachse ist interaktiv: Benutzer können einen Zeitraum auswählen, um die Dokumentenansicht und andere Visualisierungen entsprechend zu filtern.

Eine weitere wichtige Komponente ist die Metadaten-Filterung. Viele Dokumentensammlungen enthalten strukturierte Metadaten wie Absender, Empfänger, Quelle oder Dokumenttyp. NEW/S/LEAK aggregiert diese Metadaten automatisch und präsentiert sie als filterbarer Facetten. Ein Journalist kann beispielsweise alle E-Mails eines bestimmten Absenders anzeigen oder Dokumente nach ihrer Quelle filtern. Diese Facetten können beliebig kombiniert werden, um die Dokumentenmenge sukzessive einzugrenzen.

Die Dokumentenansicht selbst ist ebenfalls durchdacht gestaltet. Gefundene Entitäten und Suchbegriffe werden im Dokumenttext farblich hervorgehoben, wobei die Software die exakten Zeichenpositionen nutzt, die während der Textanalyse gespeichert wurden. Dies ermöglicht eine präzise Hervorhebung auch in langen Dokumenten. Benutzer können Dokumente mit eigenen Tags versehen, um ihre Recherche zu organisieren – eine essentielle Funktion für längere Investigationen.

## Datenschutz und Sicherheit

Ein besonders wichtiger Aspekt für investigative Journalisten ist die Sicherheit ihrer Daten. NEW/S/LEAK wurde mit dem Bewusstsein entwickelt, dass die analysierten Dokumente hochsensibel sein können. Die Software ist als selbst gehostete Lösung konzipiert, d.h. Journalisten können NEW/S/LEAK auf ihren eigenen Servern oder lokal auf ihren Computern betreiben. Keine Daten werden an externe Dienste übertragen – mit Ausnahme des optionalen NER-Microservices, der aber ebenfalls lokal betrieben werden kann.

Die Authentifizierung erfolgt über HTTP Basic Authentication, wobei in produktiven Umgebungen dringend HTTPS verwendet werden sollte, um die Übertragung von Zugangsdaten zu verschlüsseln. Die Software unterstützt die Verwaltung mehrerer Dokumentensammlungen, wobei jede Sammlung ihre eigene Datenbank und ihren eigenen Elasticsearch-Index nutzen kann. Dies ermöglicht eine klare Trennung verschiedener Rechercheprojekte.

Bei der Sicherheitsanalyse des Projekts wurden allerdings auch einige Schwachstellen identifiziert, die vor einem produktiven Einsatz behoben werden sollten. Dazu gehören hartcodierte Standard-Zugangsdaten in Konfigurationsdateien, fehlende HTTPS-Erzwingung und potenzielle Cross-Site-Scripting-Schwachstellen in der Benutzeroberfläche. Diese Probleme sind typisch für Forschungsprototypen und lassen sich mit vertretbarem Aufwand beheben. Eine detaillierte Sicherheitsanalyse ist in der begleitenden Dokumentation verfügbar.

## Erweiterbarkeit und Anpassung

NEW/S/LEAK wurde von Anfang an als erweiterbare Plattform konzipiert. Die modulare Architektur ermöglicht es Entwicklern, eigene Analyse-Komponenten zu integrieren. Möchte man beispielsweise eine zusätzliche Entitätsklasse erkennen – etwa "Produkte" oder "Ereignisse" – kann man einen eigenen UIMA-Annotator implementieren und in die Verarbeitungspipeline einfügen.

Die Verwendung von Apache UIMA bietet hier einen entscheidenden Vorteil: Es existiert eine große Sammlung von bereits entwickelten UIMA-Komponenten für verschiedenste Analyseaufgaben, von Sentiment-Analyse über Koreferenzauflösung bis hin zu Relation Extraction. Diese können mit vergleichsweise geringem Aufwand in NEW/S/LEAK integriert werden.

Auch auf der Visualisierungsseite ist Erweiterbarkeit gegeben. Die AngularJS-basierte Frontend-Architektur mit ihrem modularen Aufbau macht es relativ einfach, neue Visualisierungskomponenten hinzuzufügen. Ein Entwickler könnte beispielsweise eine geografische Kartenansicht implementieren, die Orte aus den Dokumenten auf einer Weltkarte darstellt.

Die Software unterstützt zudem die Integration von benutzerdefinierten Wörterbüchern. Journalisten, die in einem spezifischen Themenfeld arbeiten, können Wörterbücher mit relevanten Begriffen erstellen, die dann automatisch in Dokumenten identifiziert und als Entitäten behandelt werden. Dies ist besonders nützlich für Fachterminologie oder lokale Kontexte, die von generischen NER-Systemen oft übersehen werden.

## Herausforderungen und Grenzen

Trotz ihrer Leistungsfähigkeit hat NEW/S/LEAK auch Grenzen, die Benutzer verstehen sollten. Die Qualität der Entitätserkennung hängt stark von der Qualität und Sprache der Eingabedokumente ab. Während moderne NER-Systeme bei wohlformatierten Texten in Hauptsprachen wie Englisch oder Deutsch gute Ergebnisse liefern, sinkt die Genauigkeit bei schlechter Textqualität, ungewöhnlichen Schreibweisen oder seltenen Sprachen erheblich.

Die automatische Beziehungserkennung basiert auf einem relativ einfachen Koexistenz-Prinzip: Wenn zwei Entitäten häufig im selben Dokument vorkommen, wird dies als Indiz für eine Beziehung gewertet. Dies ist eine sinnvolle Heuristik, kann aber auch zu Fehlinterpretationen führen. Zwei Personen können häufig gemeinsam erwähnt werden, weil sie Gegenspieler sind, nicht weil sie zusammenarbeiten. Die Software kann die Natur der Beziehung nicht automatisch bestimmen – dies bleibt Aufgabe des menschlichen Analysten.

Ein weiterer wichtiger Punkt ist die technologische Basis. NEW/S/LEAK nutzt teilweise veraltete Softwareversionen, insbesondere Elasticsearch 2.3.5 (von 2016) und AngularJS 1.4.14 (von 2015). Diese Versionen werden nicht mehr aktiv unterstützt und weisen bekannte Sicherheitslücken auf. Für einen produktiven Einsatz sollten diese Komponenten auf aktuelle Versionen aktualisiert werden – eine Aufgabe, die technische Expertise erfordert, aber durchaus machbar ist.

Die Performance kann bei sehr großen Dokumentensammlungen (mehrere Millionen Dokumente) zum Thema werden. Während Elasticsearch auch große Datenmengen effizient handhaben kann, erfordert die initiale Verarbeitung mit der UIMA-Pipeline erhebliche Rechenzeit. Bei einem durchschnittlichen Dokument von 1-2 Seiten und unter Verwendung aller Analysestufen kann man mit einer Verarbeitungsgeschwindigkeit von etwa 10-50 Dokumenten pro Sekunde auf moderner Hardware rechnen. Für eine Million Dokumente bedeutet dies mehrere Stunden oder Tage Verarbeitungszeit. Eine Parallelisierung der Verarbeitung auf mehrere Rechner ist möglich, erfordert aber zusätzliche Konfiguration.

## Praktische Anwendungsfälle

NEW/S/LEAK hat sich in verschiedenen investigativen Recherchen als wertvoll erwiesen. Ein typisches Szenario ist die Analyse geleakter E-Mail-Kommunikation. Hier kann die Software automatisch ein Netzwerk der Kommunikationsteilnehmer erstellen und dabei helfen, zentrale Figuren und deren Verbindungen zu identifizieren. Die zeitliche Analyse kann zeigen, wann bestimmte Themen diskutiert wurden, und die Keyword-Extraktion kann helfen, die Hauptthemen der Kommunikation zu identifizieren.

Ein anderer Anwendungsfall ist die Analyse von Geschäftsdokumenten oder Verträgen. Hier können automatisch alle beteiligten Unternehmen und Personen extrahiert und deren Beziehungen visualisiert werden. Dies ist besonders hilfreich bei der Aufdeckung komplexer Firmengeflechte oder der Identifizierung von Briefkastenfirmen.

Auch bei der Analyse öffentlicher Dokumente wie Parlamentsprotokollen, Gerichtsurteilen oder Behördendokumenten kann NEW/S/LEAK wertvolle Dienste leisten. Ein Journalist könnte beispielsweise alle Parlamentsdebatten zu einem bestimmten Thema analysieren, um zu sehen, welche Politiker und Organisationen wie häufig erwähnt werden und wie sich die Diskussion über die Zeit entwickelt hat.

Im akademischen Bereich wird NEW/S/LEAK auch für Forschung im Bereich Digital Humanities eingesetzt. Literatur- und Geschichtswissenschaftler nutzen ähnliche Techniken, um große Textkorpora zu analysieren, historische Netzwerke zu rekonstruieren oder die Entwicklung von Diskursen über Zeit zu verfolgen.

## Zukunftsperspektiven

Die Entwicklung von NEW/S/LEAK ist ein Beispiel für erfolgreiche Wissenschafts-Praxis-Kooperation. Das Projekt hat gezeigt, dass moderne Sprachtechnologie und Visualisierungsmethoden investigative Recherchen erheblich unterstützen können. Gleichzeitig hat es auch Herausforderungen aufgezeigt: Die Komplexität moderner Software-Stacks, die Notwendigkeit kontinuierlicher Wartung und Updates, und die Balance zwischen Funktionsumfang und Benutzerfreundlichkeit.

Für die Zukunft wäre eine Modernisierung der technologischen Basis wünschenswert. Ein Update auf aktuelle Versionen von Elasticsearch, eine Migration des Frontends auf moderne Frameworks wie React oder Vue.js, und eine Aktualisierung der Backend-Komponenten würden nicht nur die Sicherheit verbessern, sondern auch neue Funktionen ermöglichen. Moderne Elasticsearch-Versionen bieten beispielsweise Machine-Learning-Funktionen, die für die Anomalieerkennung in Dokumentensammlungen genutzt werden könnten.

Eine weitere vielversprechende Entwicklung wäre die Integration modernerer NLP-Modelle. In den letzten Jahren haben große Sprachmodelle wie BERT, GPT und ihre Nachfolger die NLP-Landschaft revolutioniert. Diese Modelle könnten für verfeinerte Entitätserkennung, Beziehungsklassifizierung (nicht nur Koexistenz, sondern auch die Art der Beziehung) und automatische Textzusammenfassung genutzt werden. Allerdings erfordern diese Modelle erheblich mehr Rechenleistung, was bei der Verarbeitung großer Dokumentensammlungen eine Herausforderung darstellt.

Die Containerisierung mit Docker, die NEW/S/LEAK bereits unterstützt, ist ein wichtiger Schritt in Richtung einfacherer Deployment und Skalierung. Eine vollständige Migration zu einer Cloud-nativen Architektur mit Kubernetes könnte es ermöglichen, die Verarbeitungslast dynamisch zu skalieren und auch sehr große Dokumentensammlungen effizient zu verarbeiten.

## Fazit

NEW/S/LEAK repräsentiert einen wichtigen Beitrag zur Werkzeugkiste des modernen investigativen Journalismus. In einer Zeit, in der Datenmengen exponentiell wachsen und traditionelle Analysemethoden an ihre Grenzen stoßen, bietet die Software einen systematischen, technologiegestützten Ansatz zur Dokumentenanalyse. Sie automatisiert zeitraubende Aufgaben wie die Identifizierung von Entitäten und deren Beziehungen, visualisiert komplexe Zusammenhänge intuitiv und ermöglicht es Journalisten, sich auf ihre Kernkompetenz zu konzentrieren: die kritische Analyse und interpretative Einordnung von Informationen.

Gleichzeitig macht NEW/S/LEAK deutlich, dass Technologie den Menschen nicht ersetzen, sondern unterstützen soll. Die Software liefert Hinweise, Muster und Visualisierungen – die eigentliche investigative Arbeit, die Bewertung der Relevanz, das Erkennen der Geschichte hinter den Daten, bleibt menschliche Aufgabe. Dies ist ein wichtiges Prinzip: Algorithmen können helfen, die Nadel im Heuhaufen zu finden, aber ob es die richtige Nadel ist und was sie bedeutet, muss immer noch von erfahrenen Journalisten beurteilt werden.

Als Open-Source-Projekt steht NEW/S/LEAK nicht nur großen Medienorganisationen zur Verfügung, sondern auch kleinen Redaktionen, freien Journalisten und zivilgesellschaftlichen Organisationen. Dies demokratisiert den Zugang zu fortgeschrittenen Analysewerkzeugen und stärkt die Fähigkeit der Medienlandschaft insgesamt, große Datenmengen investigativ zu bearbeiten.

Die in diesem Artikel beschriebenen technischen Details, Architekturentscheidungen und identifizierten Schwachstellen zeigen, dass NEW/S/LEAK ein ausgereifter Forschungsprototyp ist, der mit angemessenem technischen Aufwand produktiv eingesetzt werden kann. Die umfangreiche Dokumentation, die nun für das Projekt erstellt wurde, sollte es Entwicklern und Systemadministratoren erleichtern, die Software zu verstehen, anzupassen und sicher zu betreiben.

In der breiteren Perspektive ist NEW/S/LEAK Teil einer wichtigen Entwicklung: der zunehmenden Verschmelzung von Datenwissenschaft und Journalismus. Je mehr Aspekte unseres Lebens digital erfasst werden, desto wichtiger werden Fähigkeiten und Werkzeuge zur Analyse dieser digitalen Spuren. NEW/S/LEAK zeigt, wie akademische Forschung, moderne Softwaretechnik und journalistische Praxis fruchtbar zusammenwirken können. Es ist zu hoffen, dass solche Kooperationen in Zukunft weiter gefördert werden und ähnliche Werkzeuge entstehen, die investigativen Journalismus und kritische Öffentlichkeit in der digitalen Ära stärken.

---

**Wortanzahl:** ~2.100 Wörter
**Autor:** Technische Analyse und Dokumentation
**Datum:** 17. November 2025
**Lizenz:** CC BY-SA 4.0
