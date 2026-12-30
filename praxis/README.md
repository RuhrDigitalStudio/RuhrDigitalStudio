# Foto, Strom, Rechnung: drei Datenchecks für den Alltag

[**Druckfassung herunterladen (PDF, sechs Seiten)**](https://raw.githubusercontent.com/RuhrDigitalStudio/RuhrDigitalStudio/main/praxis/Drei-Datenchecks.pdf) · [PDF-Vorschau](Drei-Datenchecks.pdf)

Ein Foto hat keine GPS-Daten. Ein Strompreis ist besonders niedrig. Eine Rechnung enthält dreimal dasselbe Datenfeld. Was lässt sich daraus wirklich schließen? Die drei Übungen zeigen, wie sich eine Entscheidung verändert, wenn man den Kontext prüft.

**Ab Klasse 8 und für die berufliche Bildung.** Die Arbeitsblätter können einzeln eingesetzt werden. Sie brauchen nur Papier und Stift, bei Bedarf einen Taschenrechner. Keine Konten, eigenen Dateien oder Internetverbindung im Unterricht nötig. Alle Beispiele sind frei erfunden.

| Thema | Dauer | Arbeitsblatt | Hinweise und Lösung |
| --- | ---: | --- | --- |
| Medien & Privatsphäre | 15 Min. | Seite 1 | Seite 4 |
| Strom & Haushaltsbudget | 20 Min. | Seite 2 | Seite 5 |
| Rechnungen & Daten | 20 Min. | Seite 3 | Seite 6 |

Für eine einzelne Einheit nur die angegebene Aufgabenseite verteilen. Unten steht die Textfassung einschließlich einer Beschreibung der Zeichnung. Die Hinweise für Lehrkräfte folgen nach allen Aufgaben.

**Für Smartphone-Treffs und die Erwachsenenbildung:** [Ein Foto für die Tauschbörse](Foto-teilen.md) ist eine eigenständige 15-Minuten-Übung mit Großdruck, Bildbeschreibung und einer Checkliste zum Mitnehmen. Sie funktioniert auch ohne eigenes Gerät.

## 01 · Was verrät ein Foto ohne GPS?

**Medien & Privatsphäre · 15 Minuten**

Die Boots-AG möchte ihren Modellbau zeigen. Die Aufnahme soll auf die öffentliche Schulwebsite. Es sind keine Personen zu sehen. Prüft zu zweit, ob das Bild so veröffentlicht werden sollte.

### Skizze der Aufnahme

Im Vordergrund steht das Modellboot „Libelle“ neben einer kleinen Brücke. Links hängt das Schild „WERFT 7“, am Fenster die Notiz „Boots-AG · 8b · jeden Do 16 Uhr“. Dateidaten: Aufnahmezeit 16:12, GPS: kein Eintrag.

EXIF sind Zusatzangaben in der Bilddatei. „Kein Eintrag“ bezieht sich hier nur auf das GPS-Feld.

### Aufgaben

1. **Beobachtung oder Vermutung?** Notiert zwei Hinweise aus dem Bild und einen aus der Datei. Formuliert daraus eine Vermutung und nennt etwas, das sich nicht belegen lässt.
2. **Welcher Ausschnitt reicht?** Markiert in der Skizze, was ihr für die Schulwebsite zeigen würdet. Welche Information geht dabei verloren? Welche bleibt trotz fehlender GPS-Daten sichtbar?
3. **Drei Möglichkeiten** Vergleicht: Original veröffentlichen, einen neuen Ausschnitt zeigen oder nur einen Text schreiben. Entscheidet euch und begründet die Wahl mit einem Vorteil und einem Nachteil.

Ohne Skizze: Beschreibt in Aufgabe 2 in Worten, was innerhalb und außerhalb eures Bildausschnitts liegen soll.

**Weiterdenken:** Vergleicht eure Wahl mit einem anderen Team. Was ändert sich, wenn nur die AG das Bild im Klassenraum sieht?

---

## 02 · Wann ist der beste Start?

**Strom & Haushaltsbudget · 20 Minuten**

Eine Maschine braucht für einen Durchgang genau 1 kWh Strom. Sie läuft 30 Minuten ohne Pause und muss spätestens um 15 Uhr fertig sein. Der Arbeitspreis ändert sich alle 15 Minuten. Kann der Start im billigsten Abschnitt teurer sein?

### Vier erfundene Arbeitspreise

| 14:00 – 14:15 | 14:15 – 14:30 | 14:30 – 14:45 | 14:45 – 15:00 |
| --- | --- | --- | ---: |
| 12 ct/kWh | 36 ct/kWh | 16 ct/kWh | 24 ct/kWh |

ct/kWh = Cent je Kilowattstunde. Kosten in Cent = Verbrauch in kWh × Preis in ct/kWh. Die Preise sind keine aktuellen Markt- oder Tarifdaten.

### Aufgaben

1. **Gleichmäßiger Verbrauch** Die Maschine braucht pro Viertelstunde 0,50 kWh. Was kostet ein Durchgang mit Start um 14:00, 14:15 oder 14:30 Uhr? Kreist den günstigsten Start ein.
2. **Mehr Strom am Anfang** Jetzt benötigt die Maschine in der ersten Viertelstunde 0,75 kWh, danach 0,25 kWh. Berechnet alle drei Starts neu. Warum reicht der Mittelwert der beiden Preise nicht mehr?
3. **Lohnt sich der Wechsel?** Ein Festpreis beträgt 21 ct/kWh. Beim variablen Preis wären es 2 € mehr Grundpreis im Monat. Rechnet mit zwölf Durchgängen aus Aufgabe 1 zum besten Start. Alles andere kostet gleich. Welche Variante ist pro Monat günstiger?

**Weiterdenken:** Nennt zwei Gründe, warum ein Haushalt nicht immer den rechnerisch günstigsten Zeitpunkt wählen kann.

---

## 03 · Wie viel ist noch offen?

**Rechnungen & Daten · 20 Minuten**

Für die Projektwoche hat die AG Material bestellt. Eine Tabelle zeigt drei unterschiedliche Summen. Ihr sollt herausfinden, welcher Betrag laut Rechnung noch offen ist. Es handelt sich um einen fiktiven, vereinfachten Datenauszug.

### Rechnung · Auszug in Euro

| Ebene | Feldname | Grundlage | Euro |
| --- | --- | --- | ---: |
| Position 1 | LineExtensionAmount | 3 Sets zu 18 € | 54,00 |
| Position 2 | LineExtensionAmount | 1 Platte zu 26 € | 26,00 |
| Rechnung | LineExtensionAmount | Summe der Positionen | 80,00 |
| Steuer | TaxAmount | vorgegeben | 15,20 |
| Rechnung | TaxInclusiveAmount | inklusive Steuer | 95,20 |
| Rechnung | PrepaidAmount | schon bezahlt | 30,00 |
| Rechnung | PayableAmount | noch offen | ? |

In XML stehen Werte in benannten Feldern. Ein Feldname kann an mehreren Stellen vorkommen. Achtet darauf, ob der Wert zur Position oder zur ganzen Rechnung gehört. Die Reihenfolge der Felder dient nur der Leseübung. Es handelt sich nicht um ein vollständiges elektronisches Rechnungsformat.

### Aufgaben

1. **Zwei Positionen, drei Treffer** Rechnet beide Positionen nach. Eine Suche nach „LineExtensionAmount“ findet drei Zahlen. Welches falsche Ergebnis entsteht, wenn ihr alle drei addiert? Erklärt den Fehler.
2. **Was ist schon bezahlt?** Berechnet die Summe einschließlich der ausgewiesenen Steuer. Zieht dann den bereits gezahlten Betrag ab. Welcher Wert fehlt in der letzten Zeile?
3. **Ein anderer Fall** Angenommen, die Vorauszahlung beträgt 50 € statt 30 €. Welche zwei Tabellenwerte müssten sich ändern? Welche Summe bliebe gleich und warum?

**Weiterdenken:** Die Bestellliste nennt nur zwei Materialsets. Was könnt ihr rechnerisch beantworten, und was solltet ihr zuerst klären?

---

## Hinweise und Lösungen für Lehrkräfte

### 01 · Foto

**Ziel:** Die Lernenden unterscheiden sichtbare Hinweise, Dateiangaben und Vermutungen. Sie begründen eine Entscheidung über Sichtbarkeit und Publikum.

**Ablauf:** 2 Min. still lesen, 5 Min. in Paaren markieren, 5 Min. Entscheidungen vergleichen, 3 Min. Abschlussrunde.

**Hilfestellung:** Bei Bedarf die Bildbeschreibung vorlesen. Satzanfänge: „Ich sehe … / Ich vermute … / Ich weiß nicht …“. Keine eigenen Fotos verwenden.

1. **Was ist belegbar?** Auf der Skizze stehen „WERFT 7“, „Boots-AG“, „8b“ und ein regelmäßiger Termin. Die Datei enthält die Uhrzeit 16:12, aber keinen GPS-Eintrag. Plausibel ist ein Treffen der Gruppe am Donnerstagnachmittag. Weder der tatsächliche Aufnahmeort noch die Anwesenheit einer bestimmten Person sind damit bewiesen. Die Notiz könnte veraltet sein.
2. **Was muss ins Bild?** Ein Ausschnitt um das Modellboot zeigt das Arbeitsergebnis, ohne die Schilder zu zeigen. Dabei fehlen etwa der Werkraum und die Brücke. Auch eine Datei ohne GPS kann Schrift, Gebäudedetails oder Spiegelungen enthalten. Prüft den fertigen Ausschnitt, nicht nur den geplanten Rahmen.
3. **Mehr als eine Antwort ist möglich** Ein neuer Ausschnitt zeigt das Projekt und gibt weniger preis. Ein Text lässt sich leichter zugänglich machen, zeigt aber weniger Details. Für das Original spricht der Kontext, dagegen sprechen die zusammen lesbaren Orts- und Terminangaben. Auch bei einer Präsentation im Klassenraum kann das Bild abfotografiert werden.

**Auswertung:** Ein vollständiger Beitrag trennt Beobachtung und Schluss, benennt mindestens eine Unsicherheit und begründet eine passende Veröffentlichungsform.

Rollentausch: Wie lässt sich für die AG werben, ohne den Treffpunkt zu nennen? Entwerft je eine Bildunterschrift.

Fachlicher Hintergrund: [Österreichisches Portal für Onlinesicherheit: Geotags in Fotos](https://www.onlinesicherheit.gv.at/Services/News/Geotagging.html)

### 02 · Strom

**Ziel:** Die Lernenden vergleichen zusammenhängende Zeitfenster, gewichten Preise mit Mengen und trennen variable Kosten vom monatlichen Grundpreis.

**Ablauf:** 3 Min. schätzen, 8 Min. rechnen, 6 Min. Vergleich in Paaren, 3 Min. begründen.

**Hilfestellung:** Zwei benachbarte Spalten mit einem Papierfenster einrahmen. Für 0,50 kWh den halben Preis nehmen, für 0,25 kWh ein Viertel. Taschenrechner zulassen.

| Start | Preise in ct/kWh | 0,50 + 0,50 kWh | 0,75 + 0,25 kWh |
| --- | --- | --- | ---: |
| 14:00 | 12 und 36 | 6 + 18 = 24 ct | 9 + 9 = 18 ct |
| 14:15 | 36 und 16 | 18 + 8 = 26 ct | 27 + 4 = 31 ct |
| 14:30 | 16 und 24 | 8 + 12 = 20 ct | 12 + 6 = 18 ct |

1. **Die billigste Viertelstunde reicht nicht** Bei gleichmäßigem Verbrauch kostet der früheste Start 24 ct. Ein Start um 14:30 Uhr kostet nur 20 ct. Er vermeidet den teuren zweiten Abschnitt. 12 und 16 ct/kWh sind die billigsten Einzelwerte, aber sie liegen nicht direkt nebeneinander.
2. **Das Verbrauchsmuster kann die Wahl ändern** Mit höherem Anfangsverbrauch gibt es zwei gleich günstige Starts: 14:00 und 14:30 Uhr. Der erste Preis zählt jetzt dreimal so stark wie der zweite. Der einfache Mittelwert bildet diesen Unterschied nicht ab.
3. **Der Grundpreis verändert den Vergleich** Variabel: 12 × 20 ct + 200 ct = 440 ct. Fest: 12 × 21 ct = 252 ct. Im Beispiel ist der Festpreis um 188 ct, also 1,88 € pro Monat, günstiger. Ohne die 2 € Mehrkosten wäre die variable Variante um 12 ct günstiger. Andere Haushaltsverbräuche sind hier bewusst ausgeklammert.

**Auswertung:** Erwartet werden beide Kostenreihen und ein Monatsvergleich mit gleicher Einheit. Gegenbeispiele: Arbeitszeit, Lärm, ausstehende Hausarbeit oder ein Gerät ohne Startzeitwahl.

Fachlicher Hintergrund: [Bundesnetzagentur, SMARD: Viertelstundenpreise im Großhandel](https://www.smard.de/home/viertelstundenscharfe-grosshandelspreise-verfuegbar-218074)

### 03 · Rechnung

**Ziel:** Die Lernenden unterscheiden Positionssumme, Bruttobetrag und offenen Zahlbetrag. Sie erkennen, warum der Name eines Datenfeldes allein nicht genügt.

**Ablauf:** 4 Min. Positionen markieren, 6 Min. nachrechnen, 6 Min. Fall ändern, 4 Min. Ergebnisse erklären.

**Hilfestellung:** Erst nur die ersten drei Zeilen vorlesen. Die Begriffe mit „ein Teil“, „alle Teile“, „mit Steuer“ und „noch offen“ paraphrasieren. Beträge auch in Cent rechnen lassen.

1. **Eine Summe ist keine weitere Leistung** Die drei Sets kosten zusammen 3 × 18 € = 54 €. Die zweite Position kostet 1 × 26 € = 26 €. Zusammen sind das 80 €. Wer 54 € + 26 € + 80 € rechnet, kommt auf 160 € und zählt beide Positionen doppelt. Der Kontext des Feldes entscheidet: Position oder Rechnung.
2. **Vom Gesamtbetrag zum offenen Rest** Ohne weitere Zu- oder Abschläge sind 80 € die Nettosumme. Mit den angegebenen 15,20 € Steuer ergeben sich 95,20 € brutto. Davon sind 30 € bezahlt. Offen sind 65,20 €. Das Beispiel enthält keine Rundungskorrektur.
3. **Eine andere Vorauszahlung** PrepaidAmount steigt auf 50 €, PayableAmount sinkt auf 45,20 €. Der Bruttobetrag bleibt 95,20 €, denn Preis und Menge der Lieferung ändern sich nicht. Bei einer Abweichung zur Bestellung braucht die Gruppe zuerst die Unterlagen zum Auftrag und zur Lieferung. Eine stimmige Rechnung beweist noch keine richtige Lieferung.

**Auswertung:** Ein vollständiger Rechenweg nennt 80 €, 95,20 € und 65,20 € und begründet den Unterschied. Die Aufgabe ist eine Leseübung, keine technische Prüfung einer E-Rechnung.

Im Auszug sind die englischen Feldnamen vereinfacht dargestellt. Für den Vergleich mit UBL: Das erste Zahlenpaar steht in je einer InvoiceLine, die Summe der beiden Positionen im Abschnitt LegalMonetaryTotal. In dieser Übung sind die Beträge mit deutschem Dezimalkomma gesetzt.

Fachlicher Hintergrund: [OpenPeppol: Rechnungsposition in UBL](https://docs.peppol.eu/poacc/billing/3.0/syntax/ubl-invoice/cac-InvoiceLine/) · [OpenPeppol: Rechnungssummen in UBL](https://docs.peppol.eu/poacc/billing/3.0/syntax/ubl-invoice/cac-LegalMonetaryTotal/)

---

**Herausgeber:** Ruhrdigital Studio · Stand: 30.12.2026. Die Blätter können kostenlos für den Unterricht ausgedruckt und ausgegeben werden. Ruhrdigital Studio entwickelt auch Webwerkzeuge zu diesen Themen. Die Aufgaben sind ohne diese Werkzeuge lösbar und enthalten keine Produktwerbung.
